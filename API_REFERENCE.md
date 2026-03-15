# AuditKit API Reference

## Command Line Interface

### Main Commands

#### `auditkit scan`
Performs compliance scanning on cloud infrastructure.

**Syntax:**
```bash
auditkit scan [options]
```

**Options:**
- `-provider string`: Cloud provider (aws, azure) (default "aws")
- `-profile string`: AWS profile or Azure subscription (default "default")
- `-framework string`: Compliance framework (soc2, pci, cmmc, hipaa, 800-53, all) (default "all")
- `-format string`: Output format (text, json, html, pdf) (default "text")
- `-output string`: Output file path (default: stdout)
- `-verbose`: Enable verbose output
- `-full`: Show all controls without truncation
- `-services string`: Comma-separated services to scan (default "all")

**Examples:**
```bash
# Basic AWS SOC2 scan
auditkit scan -provider aws -framework soc2

# Azure PCI-DSS scan with PDF output
auditkit scan -provider azure -framework pci -format pdf -output pci-report.pdf

# NIST 800-53 scan with verbose output
auditkit scan -provider aws -framework 800-53 -verbose

# Scan specific services only
auditkit scan -provider aws -services s3,iam,ec2
```

#### `auditkit integrate`
Imports external tool results (ScubaGear, Prowler).

**Syntax:**
```bash
auditkit integrate [options]
```

**Options:**
- `-source string`: Integration source (scubagear, prowler)
- `-file string`: File to parse for integration
- `-format string`: Output format (text, json, html, pdf) (default "text")
- `-output string`: Output file path (default: stdout)
- `-verbose`: Enable verbose output

**Examples:**
```bash
# Import ScubaGear M365 results
auditkit integrate -source scubagear -file ScubaResults.json

# Generate PDF report from M365 findings
auditkit integrate -source scubagear -file ScubaResults.json -format pdf
```

#### `auditkit evidence`
Generates evidence collection tracker.

**Syntax:**
```bash
auditkit evidence [options]
```

**Options:**
- `-provider string`: Cloud provider (aws, azure) (default "aws")
- `-profile string`: AWS profile or Azure subscription (default "default")
- `-output string`: Output file path (default: evidence-tracker.html)

**Examples:**
```bash
# Generate evidence tracker for AWS
auditkit evidence -provider aws

# Generate evidence tracker for Azure
auditkit evidence -provider azure -output azure-evidence.html
```

#### `auditkit fix`
Generates remediation script.

**Syntax:**
```bash
auditkit fix [options]
```

**Options:**
- `-provider string`: Cloud provider (aws, azure) (default "aws")
- `-profile string`: AWS profile or Azure subscription (default "default")
- `-output string`: Output script file path (default: auditkit-{provider}-fixes.sh)

**Examples:**
```bash
# Generate fix script for AWS
auditkit fix -provider aws

# Generate fix script for Azure
auditkit fix -provider azure -output azure-fixes.sh
```

#### `auditkit progress`
Shows compliance improvement over time.

**Syntax:**
```bash
auditkit progress [options]
```

**Options:**
- `-provider string`: Cloud provider (aws, azure) (default "aws")
- `-profile string`: AWS profile or Azure subscription (default "default")

**Examples:**
```bash
# Show AWS compliance progress
auditkit progress -provider aws

# Show Azure compliance progress
auditkit progress -provider azure
```

#### `auditkit compare`
Compares last two scans.

**Syntax:**
```bash
auditkit compare [options]
```

**Options:**
- `-provider string`: Cloud provider (aws, azure) (default "aws")
- `-profile string`: AWS profile or Azure subscription (default "default")

#### `auditkit update`
Checks for updates.

**Syntax:**
```bash
auditkit update
```

#### `auditkit version`
Shows version information.

**Syntax:**
```bash
auditkit version
```

## Go API Reference

### Core Types

#### `ComplianceResult`
Main result structure containing scan results.

```go
type ComplianceResult struct {
    Timestamp       time.Time       `json:"timestamp"`
    Provider        string          `json:"provider"`
    Framework       string          `json:"framework"`
    AccountID       string          `json:"account_id,omitempty"`
    Score           float64         `json:"score"`
    TotalControls   int             `json:"total_controls"`
    PassedControls  int             `json:"passed_controls"`
    FailedControls  int             `json:"failed_controls"`
    Controls        []ControlResult `json:"controls"`
    Recommendations []string        `json:"recommendations"`
}
```

#### `ControlResult`
Individual compliance check result.

```go
type ControlResult struct {
    ID                string            `json:"id"`
    Name              string            `json:"name"`
    Category          string            `json:"category"`
    Severity          string            `json:"severity,omitempty"`
    Status            string            `json:"status"`
    Evidence          string            `json:"evidence"`
    Remediation       string            `json:"remediation,omitempty"`
    RemediationDetail string            `json:"remediation_detail,omitempty"`
    Priority          string            `json:"priority,omitempty"`
    Impact            string            `json:"impact,omitempty"`
    ScreenshotGuide   string            `json:"screenshot_guide,omitempty"`
    ConsoleURL        string            `json:"console_url,omitempty"`
    Frameworks        map[string]string `json:"frameworks,omitempty"`
}
```

#### `CheckResult`
Internal check result structure.

```go
type CheckResult struct {
    Control           string            `json:"control"`
    Name              string            `json:"name"`
    Status            string            `json:"status"` // PASS, FAIL, NOT_APPLICABLE, ERROR
    Evidence          string            `json:"evidence"`
    Remediation       string            `json:"remediation,omitempty"`
    RemediationDetail string            `json:"remediation_detail,omitempty"`
    Severity          string            `json:"severity,omitempty"`
    Priority          Priority          `json:"priority"`
    ScreenshotGuide   string            `json:"screenshot_guide,omitempty"`
    ConsoleURL        string            `json:"console_url,omitempty"`
    Timestamp         time.Time         `json:"timestamp"`
    Frameworks        map[string]string `json:"frameworks,omitempty"`
}
```

#### `Priority`
Priority and impact information.

```go
type Priority struct {
    Level     string `json:"level"`
    Impact    string `json:"impact"`
    TimeToFix string `json:"time_to_fix"`
    WillFail  bool   `json:"will_fail_audit"`
}
```

### Scanner Interfaces

#### `Check`
Interface for compliance checks.

```go
type Check interface {
    Run(ctx context.Context) ([]CheckResult, error)
    Name() string
}
```

#### `Scanner`
Interface for cloud provider scanners.

```go
type Scanner interface {
    GetAccountID(ctx context.Context) string
    ScanServices(ctx context.Context, services []string, verbose bool, framework string) ([]ScanResult, error)
}
```

### AWS Scanner

#### `NewScanner`
Creates a new AWS scanner.

```go
func NewScanner(profile string) (*AWSScanner, error)
```

**Parameters:**
- `profile string`: AWS profile name (default: "default")

**Returns:**
- `*AWSScanner`: Configured AWS scanner
- `error`: Initialization error

**Example:**
```go
scanner, err := awsScanner.NewScanner("production")
if err != nil {
    log.Fatal(err)
}
```

#### `GetAccountID`
Gets the AWS account ID.

```go
func (s *AWSScanner) GetAccountID(ctx context.Context) string
```

**Parameters:**
- `ctx context.Context`: Context for cancellation

**Returns:**
- `string`: AWS account ID

#### `ScanServices`
Scans AWS services for compliance.

```go
func (s *AWSScanner) ScanServices(ctx context.Context, services []string, verbose bool, framework string) ([]ScanResult, error)
```

**Parameters:**
- `ctx context.Context`: Context for cancellation
- `services []string`: List of services to scan (e.g., ["s3", "iam", "ec2"])
- `verbose bool`: Enable verbose output
- `framework string`: Compliance framework ("soc2", "pci", "cmmc", "all")

**Returns:**
- `[]ScanResult`: List of scan results
- `error`: Scan error

**Example:**
```go
results, err := scanner.ScanServices(ctx, []string{"s3", "iam"}, true, "soc2")
if err != nil {
    log.Fatal(err)
}
```

### Azure Scanner

#### `NewScanner`
Creates a new Azure scanner.

```go
func NewScanner(profile string) (*AzureScanner, error)
```

**Parameters:**
- `profile string`: Azure subscription ID (from environment)

**Returns:**
- `*AzureScanner`: Configured Azure scanner
- `error`: Initialization error

**Environment Variables:**
- `AZURE_SUBSCRIPTION_ID`: Required Azure subscription ID
- `AZURE_TENANT_ID`: Optional tenant ID (default: "common")
- `AZURE_CLIENT_ID`: Optional client ID for service principal
- `AZURE_CLIENT_SECRET`: Optional client secret for service principal

**Example:**
```go
os.Setenv("AZURE_SUBSCRIPTION_ID", "your-subscription-id")
scanner, err := azureScanner.NewScanner("")
if err != nil {
    log.Fatal(err)
}
```

### Report Generation

#### `GenerateHTML`
Generates HTML compliance report.

```go
func GenerateHTML(result ComplianceResult) string
```

**Parameters:**
- `result ComplianceResult`: Scan results

**Returns:**
- `string`: HTML report content

**Example:**
```go
html := report.GenerateHTML(complianceResult)
err := os.WriteFile("report.html", []byte(html), 0644)
```

#### `GeneratePDF`
Generates PDF compliance report.

```go
func GeneratePDF(result ComplianceResult, outputPath string) error
```

**Parameters:**
- `result ComplianceResult`: Scan results
- `outputPath string`: Output file path

**Returns:**
- `error`: Generation error

**Example:**
```go
err := report.GeneratePDF(complianceResult, "audit-report.pdf")
if err != nil {
    log.Fatal(err)
}
```

### Integration System

#### `ScubaGearIntegration`
M365 integration via ScubaGear.

```go
type ScubaGearIntegration struct {
    mappingsDir string
    mappings    map[string]map[string]*EntraRule
}
```

#### `NewScubaGearIntegration`
Creates ScubaGear integration.

```go
func NewScubaGearIntegration(mappingsDir string) *ScubaGearIntegration
```

**Parameters:**
- `mappingsDir string`: Path to mapping files directory

#### `ParseFile`
Parses ScubaGear JSON output.

```go
func (s *ScubaGearIntegration) ParseFile(ctx context.Context, filePath string) ([]IntegrationResult, error)
```

**Parameters:**
- `ctx context.Context`: Context for cancellation
- `filePath string`: Path to ScubaGear JSON file

**Returns:**
- `[]IntegrationResult`: Converted results
- `error`: Parsing error

### Evidence Tracking

#### `EvidenceTracker`
Tracks evidence collection progress.

```go
type EvidenceTracker struct {
    AccountID     string                  `json:"account_id"`
    LastScan      time.Time               `json:"last_scan"`
    LastUpdate    time.Time               `json:"last_update"`
    Controls      map[string]EvidenceItem `json:"controls"`
    TotalControls int                     `json:"total_controls"`
    Collected     int                     `json:"collected"`
}
```

#### `NewTracker`
Creates evidence tracker.

```go
func NewTracker(accountID string) (*EvidenceTracker, error)
```

**Parameters:**
- `accountID string`: Cloud account identifier

**Returns:**
- `*EvidenceTracker`: Evidence tracker instance
- `error`: Creation error

#### `MarkEvidenceCollected`
Marks control as having evidence collected.

```go
func (t *EvidenceTracker) MarkEvidenceCollected(controlID string, notes string) error
```

**Parameters:**
- `controlID string`: Control identifier
- `notes string`: Evidence collection notes

**Returns:**
- `error`: Update error

### Framework Mappings

#### `GetFrameworkMappings`
Gets framework mappings for a control type.

```go
func GetFrameworkMappings(controlType string) map[string]string
```

**Parameters:**
- `controlType string`: Control type (e.g., "ROOT_MFA", "ENCRYPTION_AT_REST")

**Returns:**
- `map[string]string`: Framework mappings

**Example:**
```go
mappings := GetFrameworkMappings("ROOT_MFA")
// Returns: {"SOC2": "CC6.6", "PCI-DSS": "8.3.1", "HIPAA": "164.312(a)(2)(i)"}
```

### Priority Constants

#### Predefined Priority Levels

```go
var (
    PriorityCritical = Priority{
        Level:     "CRITICAL",
        Impact:    "AUDIT BLOCKER - Fix immediately or fail audit",
        TimeToFix: "Fix RIGHT NOW",
        WillFail:  true,
    }

    PriorityHigh = Priority{
        Level:     "HIGH",
        Impact:    "Major finding - Auditor will flag this",
        TimeToFix: "Fix this week",
        WillFail:  false,
    }

    PriorityMedium = Priority{
        Level:     "MEDIUM",
        Impact:    "Should fix - Makes audit smoother",
        TimeToFix: "Fix before audit",
        WillFail:  false,
    }

    PriorityLow = Priority{
        Level:     "LOW",
        Impact:    "Nice to have - Strengthens posture",
        TimeToFix: "When convenient",
        WillFail:  false,
    }

    PriorityInfo = Priority{
        Level:     "INFO",
        Impact:    "Good job, this passes",
        TimeToFix: "Already done",
        WillFail:  false,
    }
)
```

### Error Handling

#### Common Error Types

```go
// Scanner initialization errors
var ErrInvalidProvider = errors.New("invalid cloud provider")
var ErrMissingCredentials = errors.New("missing cloud credentials")
var ErrInvalidProfile = errors.New("invalid profile configuration")

// Scan execution errors
var ErrScanTimeout = errors.New("scan operation timed out")
var ErrAPIError = errors.New("cloud API error")
var ErrPermissionDenied = errors.New("insufficient permissions")

// Report generation errors
var ErrInvalidFormat = errors.New("invalid output format")
var ErrFileWrite = errors.New("failed to write output file")
```

### Configuration

#### Environment Variables

**AWS:**
- `AWS_ACCESS_KEY_ID`: AWS access key
- `AWS_SECRET_ACCESS_KEY`: AWS secret key
- `AWS_DEFAULT_REGION`: AWS region
- `AWS_PROFILE`: AWS profile name

**Azure:**
- `AZURE_SUBSCRIPTION_ID`: Azure subscription ID
- `AZURE_TENANT_ID`: Azure tenant ID
- `AZURE_CLIENT_ID`: Service principal client ID
- `AZURE_CLIENT_SECRET`: Service principal secret

**General:**
- `AUDITKIT_VERBOSE`: Enable verbose logging
- `AUDITKIT_OUTPUT_DIR`: Default output directory

### Data Storage

#### Progress Data Location

Progress data is stored in:
- Linux/macOS: `~/.auditkit/{account-id}.json`
- Windows: `%USERPROFILE%\.auditkit\{account-id}.json`

#### Evidence Tracker Location

Evidence trackers are stored in:
- Linux/macOS: `~/.auditkit/evidence_{account-id}.json`
- Windows: `%USERPROFILE%\.auditkit\evidence_{account-id}.json`

### Rate Limiting

The API respects cloud provider rate limits:
- AWS: Uses exponential backoff for throttled requests
- Azure: Implements retry logic with jitter
- Default timeout: 30 seconds per operation
- Maximum retries: 3 attempts

### Security Considerations

- All operations use read-only permissions
- No credentials are stored by the application
- Results are stored locally only
- No data transmission to external services
- Supports IAM roles and managed identities

This API reference provides comprehensive documentation for integrating with AuditKit programmatically and extending its functionality.