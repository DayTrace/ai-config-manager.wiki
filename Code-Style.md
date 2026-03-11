# Code Style Guide

This guide documents coding standards and conventions for aimgr.

---

## General Principles

1. **Readability first** - Code should be self-documenting
2. **Consistency** - Follow existing patterns in the codebase
3. **Simplicity** - Prefer simple solutions over clever ones
4. **Testing** - All public functions should be tested
5. **Comments** - Comment the "why", not the "what"

---

## Go Conventions

### Formatting

Use standard Go formatting:

```bash
# Format code
go fmt ./...

# Lint code
golangci-lint run
```

### Naming

#### Packages

Use short, descriptive names:

```go
// Good
package discovery
package config
package installation

// Avoid
package resource_discovery
package config_management
```

#### Functions

Use descriptive verb-noun combinations:

```go
// Good
func (r *Repository) AddSource(source Source) error
func (d *Discoverer) FindResources() ([]Resource, error)

// Avoid
func (r *Repository) add_source()
func (d *Discoverer) find()
```

#### Variables

Use clear, meaningful names:

```go
// Good
var installedResources []Resource
var repositoryPath string

// Avoid
var ir []Resource
var rp string
```

#### Interfaces

Name interfaces with `-er` suffix when they describe behavior:

```go
// Good
type Discoverer interface { ... }
type Installer interface { ... }
type Validator interface { ... }

// Also acceptable - descriptive names
type Repository interface { ... }
type Source interface { ... }
```

### Error Handling

Wrap errors with context:

```go
// Good
if err != nil {
    return fmt.Errorf("failed to load config: %w", err)
}

// Avoid
if err != nil {
    return err  // Context is lost
}
```

Use structured error types for specific errors:

```go
type ValidationError struct {
    Resource string
    Field    string
    Message  string
}

func (e ValidationError) Error() string {
    return fmt.Sprintf("validation error in %s.%s: %s", 
        e.Resource, e.Field, e.Message)
}
```

### Concurrency

Use channels for communication:

```go
// Good - clear intent
done := make(chan error)
go func() {
    done <- processResource(r)
}()
err := <-done

// Avoid - unclear synchronization
var wg sync.WaitGroup
```

### Comments

Comment public functions with their purpose:

```go
// Good
// AddSource adds a new source to the repository and imports its resources.
// Returns an error if the source is invalid or already exists.
func (r *Repository) AddSource(source Source) error { ... }

// Avoid
// This function adds a source
func (r *Repository) AddSource(source Source) error { ... }

// Avoid - obvious from code
// Increment counter
counter++
```

---

## Project Structure

### File Organization

```
pkg/discovery/
├── discoverer.go          # Main discoverer interface and impl
├── discoverer_test.go     # Tests
├── patterns.go            # Pattern definitions
├── types.go               # Type definitions
└── README.md              # Package documentation
```

### Test Organization

```
// discoverer_test.go
func TestDiscovererFindSkills(t *testing.T) { ... }
func TestDiscovererFindCommands(t *testing.T) { ... }
func TestDiscovererWithValidPath(t *testing.T) { ... }
func TestDiscovererWithInvalidPath(t *testing.T) { ... }
```

---

## Testing Standards

### Test Function Names

Descriptive names that explain what is being tested:

```go
// Good
func TestInstallWithValidResource(t *testing.T)
func TestInstallWithMissingResource(t *testing.T)
func TestInstallMultipleTools(t *testing.T)

// Avoid
func TestInstall(t *testing.T)
func TestInstall2(t *testing.T)
```

### Test Structure

Follow Arrange-Act-Assert pattern:

```go
func TestDiscovererFindSkills(t *testing.T) {
    // Arrange
    discoverer := NewDiscoverer(testDataPath)
    
    // Act
    skills, err := discoverer.FindSkills()
    
    // Assert
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if len(skills) != 2 {
        t.Errorf("expected 2 skills, got %d", len(skills))
    }
}
```

### Test Helpers

Create helper functions for common test setup:

```go
func createTestRepository(t *testing.T, resources []Resource) *Repository {
    tempDir := t.TempDir()
    repo, err := NewRepository(tempDir)
    if err != nil {
        t.Fatalf("failed to create test repo: %v", err)
    }
    return repo
}

// Usage
func TestRepositorySync(t *testing.T) {
    repo := createTestRepository(t, testResources)
    // ... test code ...
}
```

---

## Documentation

### Package Documentation

Each package should have a clear comment:

```go
// Package discovery provides resource discovery across local and remote sources.
//
// The discoverer scans directory structures to find skills, commands, agents,
// and packages based on standard patterns. It supports both local filesystem
// paths and cached remote Git repositories.
//
// Example:
//     discoverer := NewDiscoverer(repoPath)
//     skills, err := discoverer.FindSkills()
package discovery
```

### Type Documentation

Document exported types and their purpose:

```go
// Resource represents an AI resource that can be installed into projects.
//
// A resource consists of metadata (frontmatter) and content. The type
// determines where it's installed and how it's used by tools.
type Resource struct {
    Name        string
    Type        ResourceType
    Description string
}
```

### Function Documentation

Document exported functions with their purpose and parameters:

```go
// FindResources searches for all resources matching the given pattern.
//
// The pattern can include type prefixes (e.g., "skill/") and wildcards.
// Returns a slice of matching resources, or an error if the search fails.
func (d *Discoverer) FindResources(pattern string) ([]Resource, error) {
    // ...
}
```

---

## Interface Design

### Keep Interfaces Small

```go
// Good - focused interface
type Discoverer interface {
    FindSkills(pattern string) ([]Skill, error)
    FindCommands(pattern string) ([]Command, error)
}

// Avoid - too many methods
type ResourceManager interface {
    FindSkills() ([]Skill, error)
    FindCommands() ([]Command, error)
    FindAgents() ([]Agent, error)
    Install(r Resource) error
    Uninstall(r Resource) error
    Sync() error
    Validate(r Resource) error
    // ... many more methods
}
```

### Use Composition

```go
// Good - compose interfaces
type Installer interface {
    Install(resource Resource) error
}

type Validator interface {
    Validate(resource Resource) error
}

type ResourceManager struct {
    Installer
    Validator
    // ... other composed types
}
```

---

## Constants and Enums

### Define Constants Clearly

```go
// Good
const (
    DefaultRepoPath     = "~/.local/share/ai-config/repo"
    DefaultCacheDir     = "~/.cache/aimgr"
    WorkspaceCacheKey   = "workspace"
    MaxDiscoveryDepth   = 5
)

// Avoid
const (
    A = "~/.local/share/ai-config/repo"
    B = "~/.cache/aimgr"
)
```

### Use Typed Enums

```go
// Good - type-safe enum
type ResourceType string

const (
    ResourceTypeSkill   ResourceType = "skill"
    ResourceTypeCommand ResourceType = "command"
    ResourceTypeAgent   ResourceType = "agent"
)

// Avoid - stringly typed
func Install(resourceType string) error {
    if resourceType == "skill" { // Magic strings
        // ...
    }
}
```

---

## Error Types

### Define Custom Error Types

```go
// ValidationError represents a validation failure
type ValidationError struct {
    ResourcePath string
    Field        string
    Message      string
}

func (e ValidationError) Error() string {
    return fmt.Sprintf("validation error in %s (%s): %s",
        e.ResourcePath, e.Field, e.Message)
}

// Usage
return ValidationError{
    ResourcePath: path,
    Field:        "name",
    Message:      "name is required",
}
```

### Sentinel Errors

Use sentinel errors for specific conditions:

```go
var (
    ErrResourceNotFound = errors.New("resource not found")
    ErrSourceExists     = errors.New("source already exists")
    ErrInvalidPattern   = errors.New("invalid pattern syntax")
)
```

---

## Configuration and Flags

### CLI Flag Design

```go
// Good - clear and descriptive
cmd.Flags().StringVar(&name, "name", "", "Name for the source")
cmd.Flags().BoolVar(&force, "force", false, "Skip confirmation prompts")
cmd.Flags().StringSliceVar(&filters, "filter", []string{}, "Pattern to filter resources")

// Avoid - unclear abbreviations
cmd.Flags().StringVar(&n, "n", "", "n")
cmd.Flags().BoolVar(&f, "f", false, "f")
```

---

## Performance Considerations

### Avoid Unnecessary Allocations

```go
// Good - pre-allocate when size is known
resources := make([]Resource, 0, expectedCount)

// Avoid - multiple reallocations
var resources []Resource
for _, r := range found {
    resources = append(resources, r)  // May reallocate multiple times
}
```

### Use Buffered Channels

```go
// Good - buffer size matches expected work
results := make(chan result, len(sources))

// Avoid - unbuffered channel
results := make(chan result)
```

---

## Useful Resources

- [Effective Go](https://golang.org/doc/effective_go) - Official Go guide
- [Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments) - Common feedback
- [Go Code Review](https://golang.org/doc/effective_go#code_review)

---

## See Also

- [[Architecture]] - System design
- [[Testing]] - Test guidelines
- [[Development Environment]] - Development setup
