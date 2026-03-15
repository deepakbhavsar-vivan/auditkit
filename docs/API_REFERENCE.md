# AuditKit API Reference

## Table of Contents
1. [Command Line Interface](#command-line-interface)
2. [Core Types](#core-types)
3. [Provider Interfaces](#provider-interfaces)
4. [Check System](#check-system)
5. [Report Generation](#report-generation)
6. [Integration System](#integration-system)

## Command Line Interface

### Main Commands

#### `auditkit scan`
Performs compliance scanning against cloud infrastructure.

```bash
auditkit scan [options]
```

**Options:**
- `-provider string`: Cloud provider: `aws`, `azure` (default: "aws")
- `-profile string`: AWS profile or Azure subscription (default: "default")
- `-framework string`: Compliance framework: `soc2`, `pci`, `cmmc`, `hipaa`, `800-53`, `all` (default: "all")
- `-format string`: Output format: `text`, `json`, `html`, `pdf` (default: "text")
- `-output string`: Output file path (default: stdout)
- `-services string`: Comma-separated services to scan (default: "all")
- `-verbose`: Enable verbose output
- `-full`: Show all controls in text output (no truncation)

**Examples:**
```bash
# Basic SOC2 scan
auditkit scan -provider aws -framework soc2

# PCI-DSS scan with PDF report
auditkit scan -provider azure -framework pci -format pdf -output report.pdf

# Verbose scan of specific services
auditkit scan -services s3,iam -verbose

# Show all controls without truncation
auditkit scan -framework cmmc --full
```

#### `auditkit integrate`
Imports results from external security tools.

```bash
auditkit integrate [options]
```

**Options:**
- `-source string`: Integration source: `scubagear`, `prowler`
- `-file string`: Path to integration file
- `-format string`: Output format (same as scan)
- `-output string`: Output file path
- `-verbose`: Enable verbose output

**Examples:**
```bash
# Import ScubaGear M365 results
auditkit integrate -source scubagear -file ScubaResults.json

# Generate PDF from ScubaGear
auditkit integrate -source scubagear -file results.json -format pdf
```

#### `auditkit progress`
Shows compliance improvement over time.

```bash
auditkit progress [options]
```

**Options:**
- `-provider string`: Cloud provider
- `-profile string`: AWS profile or Azure subscription

**Output:**
- Account information
- First scan date
- Total scans performed
- Issues fixed count
- Score trend visualization

#### `auditkit compare`
Compares last two scans to show changes.

```bash
auditkit compare [options]
```

**Options:**
- `-provider string`: Cloud provider
- `-profile string`: AWS profile or Azure subscription

#### `auditkit evidence`
Generates evidence collection tracker.

```bash
auditkit evidence [options]
```

**Options:**
- `-provider string`: Cloud provider
- `-profile string`: AWS profile or Azure subscription
- `-output string`: Output file (default: "evidence-tracker.html")

#### `auditkit fix`
Generates remediation script for failed controls.

```bash
auditkit fix [options]
```

**Options:**
- `-provider string`: Cloud provider
- `-profile string`: AWS profile or Azure subscription
- `-output string`: Output script file

#### `auditkit version`
Shows AuditKit version information.

```bash
auditkit version
```

## Core Types

### CheckResult
Primary type for compliance check results.

```go
type CheckResult struct {
    Control           string            `json:"control"`
    Name              string            `json:"name"`
    Status            string            `json:"status"`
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

**Fields:**
- `Control`: Framework-specific control ID (e.g., "CC6.6", "PCI-8.3.1")
- `Name`: Human-readable control name
- `Status`: Check result - "PASS", "FAIL", "INFO", "ERROR"
- `Evidence`: What was found during the check
- `Remediation`: CLI command to fix the issue
- `RemediationDetail`: Additional context for remediation
- `Severity`: "CRITICAL", "HIGH", "MEDIUM", "LOW", "INFO"
- `Priority`: Structured priority information
- `ScreenshotGuide`: Step-by-step evidence collection guide
- `ConsoleURL`: Direct link to cloud console
- `Timestamp`: When check was performed
- `Frameworks`: Multi-framework control mappings

### Priority
Structured priority information for remediation.

```go
type Priority struct {
    Level     string `json:"level"`
    Impact    string `json:"impact"`
    TimeToFix string `json:"time_to_fix"`
    WillFail  bool   `json:"will_fail_audit"`
}
```

**Predefined Priorities:**
```go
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
```

### ComplianceResult
Aggregated scan results.

```go
type ComplianceResult struct {
    Timestamp       time.Time       `json:"timestamp"`
    Provider        string          `json:"provider"`
    Framework       string          `json:"framework"`
    AccountID       string          `json:"account_id"`
    Score           float64         `json:"score"`
    TotalControls   int             `json:"total_controls"`
    PassedControls  int             `json:"passed_controls"`
    FailedControls  int             `json:"failed_controls"`
    Controls        []ControlResult `json:"controls"`
    Recommendations []string        `json:"recommendations"`
}
```

## Provider Interfaces

### Scanner Interface
All cloud providers implement this interface.

```go
type Scanner interface {
    // Returns the account/subscription identifier
    GetAccountID(ctx context.Context) string
    
    // Performs compliance scanning
    ScanServices(
        ctx context.Context, 
        services []string, 
        verbose bool, 
        framework string,
    ) ([]ScanResult, error)
}
```

### Check Interface
All compliance checks implement this interface.

```go
type Check interface {
    // Execute the compliance check
    Run(ctx context.Context) ([]CheckResult, error)
    
    // Return human-readable name
    Name() string
}
```

## Check System

### Framework Mappings
Maps control types to multiple frameworks.

```go
var FrameworkMappings = map[string]map[string]string{
    "PUBLIC_ACCESS_BLOCK": {
        FrameworkSOC2:  "CC6.2",
        FrameworkPCI:   "1.2.1, 1.3.4",
        FrameworkHIPAA: "164.312(a)(1)",
        FrameworkISO:   "A.13.1.1",
    },
    // ... more mappings
}
```

### Helper Functions

#### GetFrameworkMappings
Returns framework mappings for a control type.

```go
func GetFrameworkMappings(controlType string) map[string]string
```

#### FormatFrameworkRequirements
Formats framework requirements for evidence display.

```go
func FormatFrameworkRequirements(frameworks map[string]string) string
```

## Report Generation

### PDF Report Structure

```go
func GeneratePDF(result ComplianceResult, outputPath string) error
```

**Report Sections:**
1. Cover Page - Score visualization and summary
2. Compliance Disclaimer - Automated vs manual controls
3. Executive Summary - High-level findings
4. Critical Issues - Detailed failed controls
5. Evidence Guide - Screenshot instructions
6. Evidence Checklist - Audit preparation

### HTML Report Structure

```go
func GenerateHTML(result ComplianceResult) string
```

**Features:**
- Interactive tabbed interface
- Real-time filtering
- Responsive design
- Print optimization
- Direct console links

### Report Types

#### ControlResult (Report Package)
Used for PDF/HTML generation.

```go
type ControlResult struct {
    ID              string
    Name            string
    Category        string
    Severity        string
    Status          string
    Evidence        string
    Remediation     string
    ScreenshotGuide string
    ConsoleURL      string
    Frameworks      map[string]string
}
```

## Integration System

### Integration Interface
External tool integrations implement this interface.

```go
type Integration interface {
    // Parse external tool output
    ParseFile(ctx context.Context, filepath string) ([]IntegrationResult, error)
    
    // Load framework mappings
    LoadMappings() error
}
```

### IntegrationResult
Standardized format for external tool results.

```go
type IntegrationResult struct {
    RuleID          string            `json:"rule_id"`
    Product         string            `json:"product"`
    Title           string            `json:"title"`
    Status          string            `json:"status"`
    Evidence        string            `json:"evidence"`
    Remediation     string            `json:"remediation"`
    ScreenshotGuide string            `json:"screenshot_guide"`
    ConsoleURL      string            `json:"console_url"`
    Frameworks      map[string]string `json:"frameworks"`
}
```

### ScubaGear Integration

#### Parser Initialization
```go
func NewScubaGearIntegration(mappingsDir string) *ScubaGearIntegration
```

#### Parsing ScubaGear Results
```go
func (s *ScubaGearIntegration) ParseFile(
    ctx context.Context, 
    filepath string,
) ([]integrations.IntegrationResult, error)
```

## Usage Examples

### Basic Scanning Flow

```go
// 1. Initialize scanner
scanner, err := aws.NewScanner("default")

// 2. Run scan
results, err := scanner.ScanServices(
    context.Background(),
    []string{"s3", "iam"},
    true,  // verbose
    "soc2",
)

// 3. Convert to compliance result
complianceResult := ComplianceResult{
    Provider:       "aws",
    Framework:      "soc2",
    Controls:       convertResults(results),
    Score:          calculateScore(results),
}

// 4. Generate report
err = report.GeneratePDF(complianceResult, "report.pdf")
```

### Custom Check Implementation

```go
type CustomCheck struct {
    client *aws.Client
}

func (c *CustomCheck) Name() string {
    return "Custom Security Check"
}

func (c *CustomCheck) Run(ctx context.Context) ([]CheckResult, error) {
    // Perform check
    result := c.client.DescribeSomething(ctx)
    
    // Evaluate compliance
    if !result.IsCompliant {
        return []CheckResult{{
            Control:     "CUSTOM-1",
            Name:        "Custom Control",
            Status:      "FAIL",
            Evidence:    "Non-compliant configuration found",
            Remediation: "aws configure set something",
            Severity:    "HIGH",
            Priority:    PriorityHigh,
            Frameworks: map[string]string{
                "SOC2": "CC7.X",
            },
        }}, nil
    }
    
    return []CheckResult{{
        Control:  "CUSTOM-1",
        Status:   "PASS",
        Evidence: "Configuration is compliant",
    }}, nil
}
```

### Integration Usage

```go
// Parse external tool results
integration := scubagear.NewScubaGearIntegration("./mappings")
results, err := integration.ParseFile(ctx, "ScubaResults.json")

// Convert to standard format
for _, result := range results {
    controlResult := ControlResult{
        ID:         result.RuleID,
        Status:     result.Status,
        Evidence:   result.Evidence,
        Frameworks: result.Frameworks,
    }
    // Process result
}
```