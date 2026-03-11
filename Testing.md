# Testing Guide

This guide covers testing standards and practices for aimgr.

---

## Overview

aimgr uses three types of tests:

1. **Unit Tests** - Test individual components in isolation
2. **Integration Tests** - Test component interactions
3. **End-to-End Tests** - Test complete workflows

---

## Running Tests

### Run All Tests

```bash
go test ./...
```

### Run Specific Package Tests

```bash
go test ./pkg/discovery
go test ./pkg/installation
```

### Run with Verbose Output

```bash
go test -v ./...
```

### Run Tests with Coverage

```bash
go test -cover ./...
go test -coverprofile=coverage.out ./...
go coverage coverage.out
```

### Run Tests in Isolation

Tests are designed to run independently without side effects:

```bash
# Run tests in random order
go test -shuffle=on ./...

# Run tests multiple times
go test -count=5 ./...
```

---

## Unit Tests

Unit tests verify individual functions and methods.

### Test Structure

Follow the Arrange-Act-Assert pattern:

```go
func TestDiscovererFindSkills(t *testing.T) {
    // Arrange - Set up test data and preconditions
    discoverer := NewDiscoverer(testDataPath)
    
    // Act - Execute the function being tested
    skills, err := discoverer.FindSkills()
    
    // Assert - Verify the results
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if len(skills) != expectedCount {
        t.Errorf("expected %d skills, got %d", expectedCount, len(skills))
    }
}
```

### Test Naming

Descriptive test names that explain what is being tested:

```go
// Good
func TestInstallWithValidResource(t *testing.T)
func TestInstallWithMissingResource(t *testing.T)
func TestInstallWithMultipleTools(t *testing.T)
func TestInstallSkippingExisting(t *testing.T)

// Avoid
func TestInstall(t *testing.T)
func TestInstall2(t *testing.T)
func TestInstall_Error(t *testing.T)
```

### Test Helpers

Create helper functions for common setup:

```go
func createTestRepository(t *testing.T) *Repository {
    tempDir := t.TempDir()  // Automatically cleaned up
    repo, err := NewRepository(tempDir)
    if err != nil {
        t.Fatalf("failed to create test repo: %v", err)
    }
    return repo
}

func createTestResource(name string, resType ResourceType) *Resource {
    return &Resource{
        Name:        name,
        Type:        resType,
        Description: "Test resource",
    }
}

// Usage
func TestRepositoryAdd(t *testing.T) {
    repo := createTestRepository(t)
    res := createTestResource("test-skill", ResourceTypeSkill)
    
    err := repo.Add(res)
    if err != nil {
        t.Errorf("failed to add resource: %v", err)
    }
}
```

### Table-Driven Tests

Use table-driven tests for multiple scenarios:

```go
func TestPatternMatching(t *testing.T) {
    tests := []struct {
        name       string
        pattern    string
        input      string
        shouldMatch bool
    }{
        {
            name:        "exact match",
            pattern:     "skill/pdf-processing",
            input:       "skill/pdf-processing",
            shouldMatch: true,
        },
        {
            name:        "wildcard match",
            pattern:     "skill/pdf*",
            input:       "skill/pdf-processing",
            shouldMatch: true,
        },
        {
            name:        "no match",
            pattern:     "command/*",
            input:       "skill/pdf-processing",
            shouldMatch: false,
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            matcher := CompilePattern(tt.pattern)
            got := matcher.Match(tt.input)
            if got != tt.shouldMatch {
                t.Errorf("pattern %q match %q: got %v, want %v",
                    tt.pattern, tt.input, got, tt.shouldMatch)
            }
        })
    }
}
```

---

## Integration Tests

Integration tests verify that components work together correctly.

### Location

Place integration tests in `test/integration/`:

```
test/integration/
├── repository_integration_test.go
├── installation_integration_test.go
└── fixtures/
    └── resources/
        ├── skills/
        └── commands/
```

### Example Integration Test

```go
func TestRepositorySync(t *testing.T) {
    // Create test repository
    repo := createTestRepository(t)
    
    // Add a local source
    source := LocalSource{
        Path: testResourcesPath,
    }
    err := repo.AddSource("test-source", source)
    if err != nil {
        t.Fatalf("failed to add source: %v", err)
    }
    
    // Sync
    err = repo.Sync()
    if err != nil {
        t.Fatalf("sync failed: %v", err)
    }
    
    // Verify resources were imported
    resources, err := repo.List("skill/*")
    if err != nil {
        t.Fatalf("failed to list resources: %v", err)
    }
    
    if len(resources) == 0 {
        t.Error("expected resources to be imported after sync")
    }
}
```

---

## End-to-End Tests

E2E tests verify complete workflows.

### Location

Place E2E tests in `test/e2e/`:

```
test/e2e/
├── main_test.go
├── installation_e2e_test.go
└── scenarios_e2e_test.go
```

### Example E2E Test

```go
func TestCompleteWorkflow(t *testing.T) {
    // Setup temporary directories
    repoDir := t.TempDir()
    projectDir := t.TempDir()
    
    // 1. Initialize repository
    repo := NewRepository(repoDir)
    err := repo.Init()
    if err != nil {
        t.Fatalf("failed to init repository: %v", err)
    }
    
    // 2. Add a local source
    err = repo.AddSource("test", LocalSource{
        Path: testResourcesPath,
    })
    if err != nil {
        t.Fatalf("failed to add source: %v", err)
    }
    
    // 3. Sync
    err = repo.Sync()
    if err != nil {
        t.Fatalf("failed to sync: %v", err)
    }
    
    // 4. Install into project
    installer := NewInstaller(projectDir)
    err = installer.Install("skill/pdf-processing")
    if err != nil {
        t.Fatalf("failed to install: %v", err)
    }
    
    // 5. Verify installation
    if !fileExists(filepath.Join(projectDir, ".claude/skills/pdf-processing/SKILL.md")) {
        t.Error("resource not installed correctly")
    }
}
```

---

## Test Data and Fixtures

### Organizing Test Data

```
test/fixtures/
├── resources/
│   ├── skills/
│   │   └── pdf-processing/
│   │       └── SKILL.md
│   ├── commands/
│   │   └── test-runner/
│   │       └── test-runner.md
│   └── agents/
│       └── reviewer.md
└── config/
    ├── valid.yaml
    └── invalid.yaml
```

### Using Temporary Directories

```go
func TestWithTemporaryFiles(t *testing.T) {
    // TempDir is automatically cleaned up after test
    tempDir := t.TempDir()
    
    // Create test files
    filePath := filepath.Join(tempDir, "test.txt")
    err := os.WriteFile(filePath, []byte("test"), 0644)
    if err != nil {
        t.Fatalf("failed to write test file: %v", err)
    }
    
    // Use tempDir in tests
    // Files are automatically cleaned up
}
```

---

## Mocking and Interfaces

### Mock Using Interfaces

Define interfaces for dependencies:

```go
type Discoverer interface {
    FindResources(pattern string) ([]Resource, error)
}

type mockDiscoverer struct {
    resources []Resource
    err       error
}

func (m *mockDiscoverer) FindResources(pattern string) ([]Resource, error) {
    return m.resources, m.err
}

// Usage in tests
func TestInstallerWithMockDiscoverer(t *testing.T) {
    mock := &mockDiscoverer{
        resources: []Resource{testResource},
    }
    
    installer := NewInstaller(mock)
    // Test with mocked discoverer
}
```

---

## Common Testing Patterns

### Testing Errors

```go
func TestConfigLoadMissingFile(t *testing.T) {
    cfg, err := LoadConfig("/nonexistent/path")
    if err == nil {
        t.Error("expected error, got nil")
    }
    
    // Check error type if using custom errors
    var validationErr ValidationError
    if !errors.As(err, &validationErr) {
        t.Errorf("expected ValidationError, got %T", err)
    }
}
```

### Testing Concurrent Code

```go
func TestConcurrentInstalls(t *testing.T) {
    var wg sync.WaitGroup
    results := make(chan error, 10)
    
    for i := 0; i < 10; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            err := installer.Install(fmt.Sprintf("skill/test-%d", id))
            results <- err
        }(i)
    }
    
    wg.Wait()
    close(results)
    
    for err := range results {
        if err != nil {
            t.Errorf("install failed: %v", err)
        }
    }
}
```

### Testing File Operations

```go
func TestInstallCreatesDirectory(t *testing.T) {
    tempDir := t.TempDir()
    
    installer := NewInstaller(tempDir)
    err := installer.Install("skill/test")
    if err != nil {
        t.Fatalf("install failed: %v", err)
    }
    
    // Verify directory was created
    info, err := os.Stat(filepath.Join(tempDir, ".claude/skills/test"))
    if err != nil {
        t.Errorf("directory not created: %v", err)
    }
    if !info.IsDir() {
        t.Error("expected directory, got file")
    }
}
```

---

## Benchmarking

### Running Benchmarks

```bash
# Run benchmarks
go test -bench=. ./pkg/discovery

# With specific duration
go test -bench=. -benchtime=10s ./pkg/discovery

# Save results
go test -bench=. -benchmem ./pkg/discovery > before.txt
```

### Writing Benchmarks

```go
func BenchmarkDiscovererFindSkills(b *testing.B) {
    discoverer := NewDiscoverer(testDataPath)
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        discoverer.FindSkills()
    }
}

func BenchmarkPatternMatching(b *testing.B) {
    pattern := CompilePattern("skill/pdf*")
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        pattern.Match("skill/pdf-processing")
    }
}
```

---

## Continuous Integration

### GitHub Actions

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        go-version: [1.25, 1.26]
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-go@v4
        with:
          go-version: ${{ matrix.go-version }}
      - run: go test -v ./...
      - run: go test -cover ./...
```

---

## Test Isolation

### Key Principles

1. **No Shared State** - Each test is independent
2. **Clean Filesystem** - Use `t.TempDir()` for temporary files
3. **No Network** - Mock external dependencies
4. **Fast Execution** - Unit tests should complete quickly

### Bad Practices to Avoid

```go
// ❌ Avoid - Tests depend on global state
var globalRepo *Repository

func TestA(t *testing.T) {
    globalRepo.Add(resource)
}

func TestB(t *testing.T) {
    // Depends on TestA running first
    resources := globalRepo.List()
}

// ✅ Good - Each test is independent
func TestA(t *testing.T) {
    repo := createTestRepository(t)
    repo.Add(resource)
}

func TestB(t *testing.T) {
    repo := createTestRepository(t)
    resources := repo.List()
}
```

---

## Troubleshooting Tests

### Test Fails Intermittently

**Possible Causes:**
- Race condition
- Timing issue
- Shared state

**Solutions:**
```bash
# Run with race detector
go test -race ./...

# Run multiple times
go test -count=10 ./...

# Check for global state
grep -r "var " pkg/*/
```

### Test Hangs

**Possible Causes:**
- Deadlock
- Waiting on channel without timeout
- Infinite loop

**Solutions:**
```bash
# Run with timeout
go test -timeout=10s ./...

# Profile hanging tests
go test -timeout=10s -cpuprofile=cpu.out ./...
```

---

## Best Practices

1. **Test One Thing** - Each test should verify one behavior
2. **Clear Names** - Test names should describe what is tested
3. **Use Helpers** - Create reusable test setup functions
4. **Minimize Fixtures** - Use only necessary test data
5. **Fast Execution** - Avoid slow operations like network calls
6. **Deterministic** - Tests should always pass or fail consistently

---

## See Also

- [[Code Style]] - Coding standards
- [[Architecture]] - System design
- [[Development Environment]] - Setup
