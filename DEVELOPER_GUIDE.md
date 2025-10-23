# AuditKit Developer Guide

## Getting Started

### Prerequisites
- Go 1.19 or later
- AWS CLI configured (for AWS scanning)
- Azure CLI configured (for Azure scanning)
- Git

### Building from Source
```bash
git clone https://github.com/guardian-nexus/auditkit
cd auditkit/scanner
go mod tidy
go build ./cmd/auditkit
```

### Running Tests
```bash
go test ./...
go test -v ./pkg/aws/checks
go test -v ./pkg/azure/checks
```

## Code Organization

### Directory Structure
```
scanner/
├── cmd/auditkit/           # Main application entry point
├── pkg/
│   ├── aws/               # AWS-specific scanning logic
│   │   ├── checks/        # Individual compliance checks
│   │   └── scanner.go     # AWS scanner implementation
│   ├── azure/             # Azure-specific scanning logic
│   │   ├── checks/        # Individual compliance checks
│   │   └── scanner.go     # Azure scanner implementation
│   ├── mappings/          # Framework crosswalk mappings
│   ├── report/            # HTML and PDF report generation
│   ├── integrations/      # External tool integrations
│   ├── tracker/           # Evidence collection tracking
│   └── remediation/       # Auto-remediation scripts
└── go.mod                 # Go module dependencies
```

## Adding New Compliance Checks

### 1. Create Check Module

Create a new file in `pkg/aws/checks/` or `pkg/azure/checks/`:

```go
package checks

import (
    "context"
    "fmt"
    "time"
    "github.com/aws/aws-sdk-go-v2/service/s3"
)

type MyNewChecks struct {
    client *s3.Client
}

func NewMyNewChecks(client *s3.Client) *MyNewChecks {
    return &MyNewChecks{client: client}
}

func (c *MyNewChecks) Name() string {
    return "My New Security Checks"
}

func (c *MyNewChecks) Run(ctx context.Context) ([]CheckResult, error) {
    results := []CheckResult{}
    
    // Your check logic here
    result := CheckResult{
        Control:           "CC6.2",
        Name:              "S3 Bucket Encryption",
        Status:            "FAIL",
        Severity:          "HIGH",
        Evidence:          "Bucket 'my-bucket' lacks encryption",
        Remediation:       "Enable S3 bucket encryption",
        RemediationDetail: "aws s3api put-bucket-encryption --bucket my-bucket --server-side-encryption-configuration '{\"Rules\": [{\"ApplyServerSideEncryptionByDefault\": {\"SSEAlgorithm\": \"AES256\"}}]}'",
        ScreenshotGuide:   "1. Go to S3 Console\n2. Click on bucket\n3. Go to Properties tab\n4. Screenshot Default encryption section",
        ConsoleURL:        "https://s3.console.aws.amazon.com/s3/buckets/my-bucket",
        Priority:          PriorityHigh,
        Timestamp:         time.Now(),
        Frameworks:        GetFrameworkMappings("ENCRYPTION_AT_REST"),
    }
    
    results = append(results, result)
    return results, nil
}
```

### 2. Add Framework Mappings

Update `pkg/aws/checks/types.go` to include your control type:

```go
var FrameworkMappings = map[string]map[string]string{
    "MY_NEW_CONTROL": {
        FrameworkSOC2:  "CC6.2",
        FrameworkPCI:   "3.4",
        FrameworkHIPAA: "164.312(a)(2)(iv)",
        FrameworkISO:   "A.10.1.1",
    },
    // ... existing mappings
}
```

### 3. Register Check in Scanner

Update the scanner to include your new check:

```go
// In pkg/aws/scanner.go
func (s *AWSScanner) runSOC2Checks(ctx context.Context, verbose bool) []ScanResult {
    var results []ScanResult
    
    soc2Checks := []checks.Check{
        // ... existing checks
        checks.NewMyNewChecks(s.s3Client),
    }
    
    // ... rest of implementation
}
```

## Adding New Cloud Providers

### 1. Create Provider Package

Create `pkg/gcp/scanner.go`:

```go
package gcp

import (
    "context"
    "fmt"
    "github.com/guardian-nexus/auditkit/scanner/pkg/gcp/checks"
)

type GCPScanner struct {
    projectID string
    // Add GCP clients here
}

func NewScanner(projectID string) (*GCPScanner, error) {
    // Initialize GCP clients
    return &GCPScanner{
        projectID: projectID,
    }, nil
}

func (s *GCPScanner) GetAccountID(ctx context.Context) string {
    return s.projectID
}

func (s *GCPScanner) ScanServices(ctx context.Context, services []string, verbose bool, framework string) ([]ScanResult, error) {
    // Implement GCP scanning logic
    return results, nil
}
```

### 2. Add Provider Routing

Update `cmd/auditkit/main.go`:

```go
func performScan(provider, profile, framework string, verbose bool, services string) ComplianceResult {
    // ... existing code
    
    switch provider {
    case "aws":
        // ... existing AWS logic
    case "azure":
        // ... existing Azure logic
    case "gcp":
        scanner, err := gcpScanner.NewScanner(profile)
        if err != nil {
            // Handle error
        }
        // ... GCP scanning logic
    }
}
```

## Adding New Compliance Frameworks

### 1. Define Framework Constants

Update `pkg/aws/checks/types.go`:

```go
const (
    FrameworkSOC2  = "SOC2"
    FrameworkPCI   = "PCI-DSS"
    FrameworkHIPAA = "HIPAA"
    FrameworkISO   = "ISO-27001"
    FrameworkGDPR  = "GDPR"  // New framework
)
```

### 2. Add Framework Mappings

```go
var FrameworkMappings = map[string]map[string]string{
    "DATA_ENCRYPTION": {
        FrameworkSOC2:  "CC6.3",
        FrameworkPCI:   "3.4",
        FrameworkHIPAA: "164.312(a)(2)(iv)",
        FrameworkISO:   "A.10.1.1",
        FrameworkGDPR:  "Art. 32",  // New mapping
    },
}
```

### 3. Update Scanner Logic

Add framework handling in scanner:

```go
func (s *AWSScanner) ScanServices(ctx context.Context, services []string, verbose bool, framework string) ([]ScanResult, error) {
    // ... existing code
    
    switch framework {
    case "soc2":
        results = append(results, s.runSOC2Checks(ctx, verbose)...)
    case "pci", "pci-dss":
        results = append(results, s.runPCIChecks(ctx, verbose)...)
    case "gdpr":  // New framework
        results = append(results, s.runGDPRChecks(ctx, verbose)...)
    }
    
    return results, nil
}
```

## Integration Development

### 1. Create Integration Package

Create `pkg/integrations/mytool/parser.go`:

```go
package mytool

import (
    "context"
    "encoding/json"
    "github.com/guardian-nexus/auditkit/scanner/pkg/integrations"
)

type MyToolIntegration struct {
    // Integration-specific fields
}

func NewMyToolIntegration() *MyToolIntegration {
    return &MyToolIntegration{}
}

func (i *MyToolIntegration) ParseFile(ctx context.Context, filePath string) ([]integrations.IntegrationResult, error) {
    // Parse your tool's output format
    data, err := os.ReadFile(filePath)
    if err != nil {
        return nil, err
    }
    
    // Convert to AuditKit format
    var results []integrations.IntegrationResult
    // ... conversion logic
    
    return results, nil
}
```

### 2. Register Integration

Update `cmd/auditkit/main.go`:

```go
func runIntegration(source, file, format, output string, verbose bool) {
    switch strings.ToLower(source) {
    case "scubagear":
        // ... existing ScubaGear logic
    case "mytool":
        integration := mytool.NewMyToolIntegration()
        results, err := integration.ParseFile(ctx, file)
        // ... handle results
    }
}
```

## Testing Guidelines

### 1. Unit Tests

Create test files alongside your implementation:

```go
// pkg/aws/checks/my_checks_test.go
package checks

import (
    "context"
    "testing"
    "github.com/aws/aws-sdk-go-v2/service/s3"
)

func TestMyNewChecks(t *testing.T) {
    // Mock S3 client
    client := &s3.Client{} // Use appropriate mocking
    
    checks := NewMyNewChecks(client)
    results, err := checks.Run(context.Background())
    
    if err != nil {
        t.Fatalf("Expected no error, got %v", err)
    }
    
    if len(results) == 0 {
        t.Error("Expected at least one result")
    }
    
    // Validate specific results
    for _, result := range results {
        if result.Control == "" {
            t.Error("Control ID should not be empty")
        }
        if result.Status == "" {
            t.Error("Status should not be empty")
        }
    }
}
```

### 2. Integration Tests

Test with real cloud resources (use test accounts):

```go
func TestAWSScannerIntegration(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping integration test")
    }
    
    scanner, err := awsScanner.NewScanner("test-profile")
    if err != nil {
        t.Fatalf("Failed to create scanner: %v", err)
    }
    
    results, err := scanner.ScanServices(context.Background(), []string{"s3"}, true, "soc2")
    if err != nil {
        t.Fatalf("Scan failed: %v", err)
    }
    
    // Validate results
    if len(results) == 0 {
        t.Error("Expected scan results")
    }
}
```

## Performance Optimization

### 1. Concurrent Execution

Use goroutines for parallel checks:

```go
func (c *MyChecks) Run(ctx context.Context) ([]CheckResult, error) {
    var wg sync.WaitGroup
    results := make(chan CheckResult, 10)
    
    // Run checks concurrently
    wg.Add(2)
    go func() {
        defer wg.Done()
        result := c.checkOne(ctx)
        results <- result
    }()
    
    go func() {
        defer wg.Done()
        result := c.checkTwo(ctx)
        results <- result
    }()
    
    // Wait for completion
    go func() {
        wg.Wait()
        close(results)
    }()
    
    // Collect results
    var allResults []CheckResult
    for result := range results {
        allResults = append(allResults, result)
    }
    
    return allResults, nil
}
```

### 2. API Rate Limiting

Implement rate limiting for cloud APIs:

```go
import "golang.org/x/time/rate"

type RateLimitedClient struct {
    client  *s3.Client
    limiter *rate.Limiter
}

func (c *RateLimitedClient) ListBuckets(ctx context.Context, input *s3.ListBucketsInput) (*s3.ListBucketsOutput, error) {
    c.limiter.Wait(ctx)
    return c.client.ListBuckets(ctx, input)
}
```

## Error Handling

### 1. Graceful Degradation

Handle API errors gracefully:

```go
func (c *MyChecks) checkSomething(ctx context.Context) CheckResult {
    result, err := c.client.SomeOperation(ctx, input)
    if err != nil {
        // Log error but don't fail the entire scan
        log.Printf("Warning: failed to check something: %v", err)
        return CheckResult{
            Control: "CC6.2",
            Status:  "ERROR",
            Evidence: fmt.Sprintf("Unable to verify: %v", err),
            // ... other fields
        }
    }
    
    // Process successful result
    return CheckResult{
        Control: "CC6.2",
        Status:  "PASS",
        Evidence: "Configuration verified",
        // ... other fields
    }
}
```

### 2. Context Cancellation

Respect context cancellation:

```go
func (c *MyChecks) Run(ctx context.Context) ([]CheckResult, error) {
    select {
    case <-ctx.Done():
        return nil, ctx.Err()
    default:
        // Continue with checks
    }
    
    // Check for cancellation during long operations
    for _, item := range items {
        select {
        case <-ctx.Done():
            return results, ctx.Err()
        default:
            // Process item
        }
    }
    
    return results, nil
}
```

## Documentation Standards

### 1. Code Comments

Follow Go documentation conventions:

```go
// MyNewChecks implements compliance checks for a specific service.
// It verifies security configurations against multiple frameworks
// including SOC2, PCI-DSS, and HIPAA requirements.
type MyNewChecks struct {
    client *s3.Client
}

// NewMyNewChecks creates a new instance of MyNewChecks with the provided client.
// The client should be properly configured with appropriate credentials.
func NewMyNewChecks(client *s3.Client) *MyNewChecks {
    return &MyNewChecks{client: client}
}

// Run executes all compliance checks and returns the results.
// It performs API calls to verify security configurations and
// returns a list of CheckResult objects indicating pass/fail status.
func (c *MyNewChecks) Run(ctx context.Context) ([]CheckResult, error) {
    // Implementation
}
```

### 2. README Updates

Update relevant README files when adding features:

- `README.md` - Main project documentation
- `pkg/{provider}/README.md` - Provider-specific documentation
- `docs/` - Additional documentation

## Contributing Guidelines

### 1. Code Style

- Follow Go standard formatting (`gofmt`)
- Use `golint` for style checking
- Write clear, self-documenting code
- Use meaningful variable and function names

### 2. Commit Messages

Use conventional commit format:

```
feat(aws): add S3 bucket encryption check for SOC2 CC6.3

- Implement encryption verification for S3 buckets
- Add framework mappings for PCI-DSS and HIPAA
- Include evidence collection guidance
- Add unit tests for new functionality

Fixes #123
```

### 3. Pull Request Process

1. Create feature branch from main
2. Implement changes with tests
3. Update documentation
4. Run full test suite
5. Submit pull request with clear description

### 4. Review Checklist

- [ ] Code follows Go conventions
- [ ] Tests are included and passing
- [ ] Documentation is updated
- [ ] No breaking changes (or clearly documented)
- [ ] Performance impact considered
- [ ] Security implications reviewed

## Debugging

### 1. Enable Verbose Logging

Use the `-verbose` flag for detailed output:

```bash
./auditkit scan -provider aws -framework soc2 -verbose
```

### 2. Debug Specific Checks

Add debug logging to individual checks:

```go
func (c *MyChecks) Run(ctx context.Context) ([]CheckResult, error) {
    if verbose {
        log.Printf("Running %s checks...", c.Name())
    }
    
    // Check implementation
    if verbose {
        log.Printf("Found %d results", len(results))
    }
    
    return results, nil
}
```

### 3. Test Individual Components

Test specific check modules:

```bash
go test -v ./pkg/aws/checks -run TestS3Checks
go test -v ./pkg/azure/checks -run TestStorageChecks
```

This developer guide provides the foundation for extending AuditKit with new features, providers, and compliance frameworks while maintaining code quality and consistency.