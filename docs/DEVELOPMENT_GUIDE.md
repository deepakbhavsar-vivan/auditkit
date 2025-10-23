# AuditKit Development Guide

## Table of Contents
1. [Development Setup](#development-setup)
2. [Project Structure](#project-structure)
3. [Adding New Checks](#adding-new-checks)
4. [Adding Cloud Providers](#adding-cloud-providers)
5. [Adding Frameworks](#adding-frameworks)
6. [Testing](#testing)
7. [Best Practices](#best-practices)
8. [Contributing](#contributing)

## Development Setup

### Prerequisites
- Go 1.19 or higher
- AWS CLI configured (for AWS testing)
- Azure CLI configured (for Azure testing)
- Git

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/guardian-nexus/auditkit
cd auditkit/scanner

# Install dependencies
go mod download

# Build the project
go build ./cmd/auditkit

# Run tests
go test ./...

# Setup pre-commit hooks
./scripts/setup-hooks.sh
```

### Development Environment

```bash
# Set up environment variables for testing
export AWS_PROFILE=dev-account
export AZURE_SUBSCRIPTION_ID=your-sub-id

# Enable verbose output for debugging
./auditkit scan -provider aws -framework soc2 -verbose

# Use specific services for faster iteration
./auditkit scan -provider aws -services s3,iam -verbose
```

## Project Structure

```
scanner/
├── cmd/
│   └── auditkit/
│       └── main.go              # CLI entry point
├── pkg/
│   ├── aws/                     # AWS provider
│   │   ├── scanner.go           # AWS scanner implementation
│   │   ├── priority.go          # Priority calculations
│   │   └── checks/              # AWS-specific checks
│   │       ├── types.go         # Common types and interfaces
│   │       ├── s3.go            # S3 checks
│   │       ├── iam.go           # IAM checks
│   │       ├── soc2_*.go        # SOC2 control families
│   │       ├── pci_dss.go       # PCI-DSS checks
│   │       └── cmmc_level1.go   # CMMC checks
│   ├── azure/                   # Azure provider
│   │   ├── scanner.go           # Azure scanner implementation
│   │   └── checks/              # Azure-specific checks
│   ├── integrations/            # External tool integrations
│   │   ├── scubagear/           # M365 integration
│   │   └── types.go             # Integration interfaces
│   ├── mappings/                # Framework mappings
│   │   ├── crosswalk.go         # Crosswalk implementation
│   │   └── framework-crosswalk.yaml
│   ├── report/                  # Report generation
│   │   ├── pdf.go               # PDF reports
│   │   └── html.go              # HTML reports
│   └── cache/                   # Results caching
│       └── results.go
└── mappings/
    └── scubagear/               # ScubaGear rule mappings
        ├── entra.json
        └── exo.json
```

## Adding New Checks

### 1. Define the Check Structure

Create a new check file in the appropriate provider's checks directory:

```go
// pkg/aws/checks/new_service.go
package checks

import (
    "context"
    "github.com/aws/aws-sdk-go-v2/service/newservice"
)

type NewServiceChecks struct {
    client *newservice.Client
}

func NewNewServiceChecks(client *newservice.Client) *NewServiceChecks {
    return &NewServiceChecks{client: client}
}

func (c *NewServiceChecks) Name() string {
    return "New Service Security"
}
```

### 2. Implement the Check Interface

```go
func (c *NewServiceChecks) Run(ctx context.Context) ([]CheckResult, error) {
    results := []CheckResult{}
    
    // Run individual checks
    if result, err := c.CheckSomething(ctx); err == nil {
        results = append(results, result)
    }
    
    return results, nil
}
```

### 3. Implement Specific Checks

```go
func (c *NewServiceChecks) CheckSomething(ctx context.Context) (CheckResult, error) {
    // 1. Call AWS API
    resp, err := c.client.DescribeSomething(ctx, &newservice.DescribeSomethingInput{})
    if err != nil {
        return CheckResult{
            Control:   "CC7.X",
            Name:      "New Service Configuration",
            Status:    "ERROR",
            Evidence:  fmt.Sprintf("Unable to check: %v", err),
            Severity:  "HIGH",
            Priority:  PriorityHigh,
            Timestamp: time.Now(),
        }, err
    }
    
    // 2. Evaluate compliance
    if !resp.Something.IsCompliant {
        return CheckResult{
            Control:   "CC7.X",
            Name:      "New Service Configuration",
            Status:    "FAIL",
            Evidence:  "Service is not configured securely",
            Remediation: "aws newservice update-config --enable-security",
            RemediationDetail: "Run this command to enable security features",
            Severity:  "HIGH",
            Priority:  PriorityHigh,
            ScreenshotGuide: `1. Navigate to New Service console
2. Click on Configuration
3. Screenshot the security settings`,
            ConsoleURL: "https://console.aws.amazon.com/newservice",
            Timestamp:  time.Now(),
            Frameworks: map[string]string{
                "SOC2": "CC7.X",
                "PCI-DSS": "X.Y.Z",
            },
        }, nil
    }
    
    // 3. Return PASS
    return CheckResult{
        Control:   "CC7.X",
        Name:      "New Service Configuration",
        Status:    "PASS",
        Evidence:  "Service is configured securely",
        Severity:  "INFO",
        Priority:  PriorityInfo,
        Timestamp: time.Now(),
        Frameworks: map[string]string{
            "SOC2": "CC7.X",
            "PCI-DSS": "X.Y.Z",
        },
    }, nil
}
```

### 4. Add to Scanner

Update the scanner to include your new check:

```go
// pkg/aws/scanner.go

// Add client
type AWSScanner struct {
    // ... existing clients ...
    newServiceClient *newservice.Client
}

// Initialize in NewScanner
newServiceClient: newservice.NewFromConfig(cfg),

// Add to appropriate framework checks
func (s *AWSScanner) runSOC2Checks(ctx context.Context, verbose bool) []ScanResult {
    soc2Checks := []checks.Check{
        // ... existing checks ...
        checks.NewNewServiceChecks(s.newServiceClient),
    }
    // ...
}
```

### 5. Add Framework Mappings

Update `types.go` with new control mappings if needed:

```go
// pkg/aws/checks/types.go
var FrameworkMappings = map[string]map[string]string{
    "NEW_SERVICE_SECURITY": {
        FrameworkSOC2:  "CC7.X",
        FrameworkPCI:   "X.Y.Z",
        FrameworkHIPAA: "164.312(x)(y)",
    },
}
```

## Adding Cloud Providers

### 1. Create Provider Package

```
pkg/
└── gcp/
    ├── scanner.go
    └── checks/
        ├── types.go
        ├── storage.go
        ├── iam.go
        └── compute.go
```

### 2. Implement Scanner Interface

```go
// pkg/gcp/scanner.go
package gcp

type GCPScanner struct {
    projectID string
    // GCP clients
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
    // Implement scanning logic
}
```

### 3. Update Main

Add the new provider to the main command handler:

```go
// cmd/auditkit/main.go
case "gcp":
    scanner, err := gcpScanner.NewScanner(profile)
    // ... rest of implementation
```

## Adding Frameworks

### 1. Define Framework Controls

Create a new framework check file:

```go
// pkg/aws/checks/iso27001.go
package checks

type ISO27001Checks struct {
    // Required clients
}

func (c *ISO27001Checks) Run(ctx context.Context) ([]CheckResult, error) {
    // Implement ISO 27001 specific checks
}
```

### 2. Update Framework Mappings

Add to the crosswalk if mapping to NIST 800-53:

```yaml
# pkg/mappings/framework-crosswalk.yaml
iso27001_to_800_53:
  A.9.1.2: [AC-2, AC-3]  # User access provisioning
  A.9.2.1: [IA-2]        # User registration
```

### 3. Update Scanner

Add framework recognition:

```go
// pkg/aws/scanner.go
case "iso27001":
    results = append(results, s.runISO27001Checks(ctx, verbose)...)
```

### 4. Update Documentation

- Add to README.md supported frameworks list
- Update command examples
- Add framework-specific evidence requirements

## Testing

### 1. Unit Tests

```go
// pkg/aws/checks/s3_test.go
package checks

import (
    "context"
    "testing"
)

func TestS3PublicAccessCheck(t *testing.T) {
    // Mock S3 client
    mockClient := &mockS3Client{
        publicBuckets: []string{"test-bucket"},
    }
    
    checks := NewS3Checks(mockClient)
    result, err := checks.CheckPublicAccess(context.Background())
    
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    
    if result.Status != "FAIL" {
        t.Errorf("expected FAIL, got %s", result.Status)
    }
}
```

### 2. Integration Tests

```go
// test/integration/aws_test.go
// +build integration

func TestAWSFullScan(t *testing.T) {
    if testing.Short() {
        t.Skip("skipping integration test")
    }
    
    scanner, err := aws.NewScanner("test-profile")
    if err != nil {
        t.Fatal(err)
    }
    
    results, err := scanner.ScanServices(context.Background(), []string{"s3"}, false, "soc2")
    // ... validate results
}
```

### 3. Testing Commands

```bash
# Run unit tests
go test ./pkg/...

# Run integration tests
go test -tags=integration ./test/...

# Run with coverage
go test -cover ./...

# Run specific test
go test -run TestS3PublicAccess ./pkg/aws/checks
```

## Best Practices

### 1. Error Handling
- Always return partial results even if some checks fail
- Use ERROR status for API failures, not FAIL
- Include error details in Evidence field

### 2. Performance
- Use context for cancellation
- Implement timeouts for API calls
- Batch API requests where possible
- Cache results when appropriate

### 3. Security
- Never log sensitive data
- Use read-only permissions
- Validate all inputs
- Handle rate limiting gracefully

### 4. Code Style
- Follow Go conventions
- Keep functions focused and small
- Document exported functions
- Use meaningful variable names

### 5. Check Guidelines
- One check = one specific configuration
- Always provide remediation commands
- Include console URLs when possible
- Make evidence actionable

## Contributing

### 1. Fork and Clone
```bash
git clone https://github.com/yourusername/auditkit
cd auditkit
git remote add upstream https://github.com/guardian-nexus/auditkit
```

### 2. Create Feature Branch
```bash
git checkout -b feature/add-new-check
```

### 3. Make Changes
- Follow the patterns in existing code
- Add tests for new functionality
- Update documentation

### 4. Test Thoroughly
```bash
# Run all tests
go test ./...

# Build and test manually
go build ./cmd/auditkit
./auditkit scan -provider aws -framework soc2
```

### 5. Submit Pull Request
- Clear description of changes
- Reference any related issues
- Include test results
- Update CHANGELOG.md

### Code Review Checklist
- [ ] Follows existing patterns
- [ ] Includes tests
- [ ] Documentation updated
- [ ] No sensitive data logged
- [ ] Error handling complete
- [ ] Performance considered