# How AuditKit Works

## Table of Contents
1. [Core Concept](#core-concept)
2. [Technical Architecture](#technical-architecture)
3. [Scanning Process](#scanning-process)
4. [Check Implementation](#check-implementation)
5. [Framework Mapping](#framework-mapping)
6. [Report Generation](#report-generation)
7. [Evidence Collection](#evidence-collection)
8. [Integration System](#integration-system)

## Core Concept

AuditKit automates the technical compliance checks that auditors manually verify during compliance assessments. Instead of clicking through cloud consoles and taking screenshots, AuditKit programmatically checks your infrastructure configuration and provides:

1. **Pass/Fail Status** - Clear indication of control compliance
2. **Evidence** - What was found during the check
3. **Remediation** - Exact commands to fix issues
4. **Documentation Guide** - Steps to collect audit evidence

### What Makes AuditKit Different

- **Multi-Framework**: One scan checks multiple compliance frameworks simultaneously
- **Cloud-Agnostic**: Unified approach across AWS, Azure, and M365
- **Remediation-Focused**: Provides exact fix commands, not just problems
- **Audit-Ready**: Generates reports in formats auditors expect

## Technical Architecture

### 1. Modular Design

```
AuditKit
├── Core Engine (main.go)
│   ├── Command Parser
│   ├── Provider Router
│   └── Output Manager
├── Cloud Providers
│   ├── AWS Scanner
│   └── Azure Scanner
├── Compliance Checks
│   ├── Framework Modules
│   └── Service Checks
└── Report System
    ├── PDF Generator
    └── HTML Generator
```

### 2. Provider Abstraction

Each cloud provider implements a common interface:

```go
type Scanner interface {
    GetAccountID(ctx context.Context) string
    ScanServices(ctx context.Context, services []string, verbose bool, framework string) ([]ScanResult, error)
}
```

This allows the core engine to work with any cloud provider uniformly.

### 3. Check System

Checks are organized hierarchically:

```
Framework (SOC2, PCI-DSS, etc.)
└── Control Family (CC6 - Logical Access)
    └── Specific Control (CC6.6 - MFA)
        └── Technical Checks (Root MFA, User MFA, etc.)
```

## Scanning Process

### 1. Initialization Phase

```go
// User runs: auditkit scan -provider aws -framework soc2

1. Parse command flags
2. Initialize cloud provider scanner
3. Authenticate with cloud APIs
4. Verify connectivity
```

### 2. Check Selection

```go
// Based on framework, select appropriate checks
switch framework {
case "soc2":
    checks = append(checks, NewCC1Checks(), NewCC2Checks(), ...)
case "pci":
    checks = append(checks, NewPCIChecks())
case "all":
    checks = append(checks, all_framework_checks...)
}
```

### 3. Execution Phase

```go
for _, check := range checks {
    results = check.Run(ctx)
    aggregate(results)
}
```

Each check:
1. Calls cloud APIs to get current state
2. Evaluates against compliance requirements
3. Generates evidence and remediation
4. Returns structured results

### 4. Result Aggregation

```go
type ComplianceResult struct {
    Score          float64  // Percentage of passed checks
    TotalControls  int      // Total checks performed
    PassedControls int      // Checks that passed
    FailedControls int      // Checks that failed
    Controls       []ControlResult
}
```

## Check Implementation

### Example: S3 Public Access Check

```go
func (c *S3Checks) CheckPublicAccess(ctx context.Context) (CheckResult, error) {
    // 1. List all S3 buckets
    buckets := s3Client.ListBuckets()
    
    // 2. Check each bucket's public access block
    for _, bucket := range buckets {
        pab := s3Client.GetPublicAccessBlock(bucket)
        
        // 3. Evaluate compliance
        if !pab.BlockPublicAcls || !pab.BlockPublicPolicy {
            // FAIL - Bucket allows public access
            return CheckResult{
                Status: "FAIL",
                Evidence: fmt.Sprintf("Bucket %s allows public access", bucket),
                Remediation: fmt.Sprintf("aws s3api put-public-access-block --bucket %s ...", bucket),
            }
        }
    }
    
    // 4. PASS - All buckets block public access
    return CheckResult{Status: "PASS"}
}
```

### Check Components

1. **Control Mapping**
   ```go
   Control: "CC6.2"  // SOC2 control ID
   Frameworks: {
       "SOC2": "CC6.2",
       "PCI-DSS": "1.2.1",
       "HIPAA": "164.312(a)(1)"
   }
   ```

2. **Evidence Collection**
   ```go
   Evidence: "5 buckets checked, 2 allow public access: prod-data, customer-uploads"
   ```

3. **Remediation Guidance**
   ```go
   Remediation: "aws s3api put-public-access-block --bucket prod-data --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
   ```

4. **Screenshot Guide**
   ```go
   ScreenshotGuide: "1. Go to S3 Console\n2. Click on bucket\n3. Navigate to Permissions tab\n4. Screenshot Block Public Access settings"
   ```

## Framework Mapping

### 1. Direct Mapping
Some checks directly implement framework-specific requirements:

```go
// PCI-DSS specific check for 90-day key rotation
func CheckPCIKeyRotation() {
    if keyAge > 90 {
        return FAIL // PCI requires 90 days
    }
}
```

### 2. Framework Crosswalk
The crosswalk system maps existing checks to multiple frameworks:

```yaml
# framework-crosswalk.yaml
soc2_to_800_53:
  CC6.6: [IA-2, IA-2(1), IA-5]  # MFA maps to NIST 800-53 authentication controls
```

This enables:
```bash
# These commands run the same MFA check but report different control IDs
auditkit scan -framework soc2    # Reports: CC6.6 FAIL
auditkit scan -framework 800-53  # Reports: IA-2, IA-2(1), IA-5 FAIL
```

### 3. Dynamic Mapping
At runtime, the scanner:
1. Runs the technical check (e.g., "Is MFA enabled?")
2. Maps result to requested framework
3. Adjusts severity based on framework requirements

## Report Generation

### 1. PDF Generation Process

```go
func GeneratePDF(result ComplianceResult) {
    pdf := NewPDF()
    
    // 1. Cover Page
    pdf.AddCoverPage(result.Score, result.Framework)
    
    // 2. Compliance Disclaimer
    pdf.AddDisclaimer(automatedChecks, manualChecks)
    
    // 3. Executive Summary
    pdf.AddSummary(result)
    
    // 4. Detailed Findings
    for _, control := range result.Controls {
        if control.Status == "FAIL" {
            pdf.AddFinding(control)
        }
    }
    
    // 5. Evidence Guide
    pdf.AddEvidenceChecklist(result.Controls)
}
```

### 2. Report Components

**Automated vs Manual Disclaimer**
- Clearly distinguishes automated technical checks from manual policy requirements
- Shows true compliance requires both

**Evidence Collection Guide**
- Step-by-step screenshot instructions
- Direct console URLs
- Organized by control status

**Remediation Commands**
- Copy-paste ready CLI commands
- Formatted for clarity
- Includes all parameters

## Evidence Collection

### 1. Screenshot Guides
Each control includes specific evidence requirements:

```go
ScreenshotGuide: `
1. Navigate to IAM Dashboard
2. Click on "Credential Report"
3. Download and screenshot the report
4. Highlight MFA status column
5. Include timestamp in screenshot
`
```

### 2. Console URLs
Direct links to the exact console location:

```go
ConsoleURL: "https://console.aws.amazon.com/iam/home#/security_credentials"
```

### 3. Evidence Tracker
HTML-based checklist for tracking evidence collection:
- Checkbox for each control
- Organized by status (Failed, Passed, Manual)
- Printable format for audit workpapers

## Integration System

### 1. ScubaGear Integration
For M365 compliance:

```go
// 1. ScubaGear runs PowerShell assessment
Invoke-SCuBA -ProductNames aad,exo,sharepoint,teams

// 2. AuditKit parses results
results := scubagear.ParseFile("ScubaResults.json")

// 3. Maps to compliance frameworks
for _, finding := range results {
    control := MapScubaToFramework(finding, "SOC2")
}

// 4. Generates unified report
auditkit integrate -source scubagear -file results.json -format pdf
```

### 2. Future Integrations
The integration system is designed to support:
- Prowler (AWS/Azure security scanner)
- Cloud Custodian policies
- Custom security tools
- SIEM exports

### 3. Integration Interface

```go
type Integration interface {
    ParseFile(ctx context.Context, filepath string) ([]IntegrationResult, error)
    LoadMappings() error
}

type IntegrationResult struct {
    RuleID     string
    Status     string
    Evidence   string
    Frameworks map[string]string
}
```

## Performance Optimizations

### 1. Parallel Execution
- Checks run concurrently where possible
- API rate limiting handled gracefully
- Results aggregated asynchronously

### 2. Caching
- Progress tracking stored locally
- Previous results cached for comparison
- Credentials cached per session

### 3. Selective Scanning
- Service-level filtering reduces API calls
- Framework filtering skips irrelevant checks
- Fail-fast on critical authentication errors