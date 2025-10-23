# AuditKit Architecture Documentation

## Overview

AuditKit is a multi-cloud compliance scanner that automates technical controls for major compliance frameworks including SOC2, PCI-DSS, CMMC, HIPAA, and NIST 800-53. It provides audit-ready reports and evidence collection guidance for AWS, Azure, and M365 environments.

## Core Architecture

### 1. Main Application (`cmd/auditkit/main.go`)

The main entry point that orchestrates the entire scanning process:

- **Command Structure**: Supports multiple commands (scan, integrate, report, evidence, fix, progress, compare, update, version)
- **Provider Support**: AWS, Azure, and M365 (via ScubaGear integration)
- **Framework Support**: SOC2, PCI-DSS, CMMC Level 1, NIST 800-53, HIPAA
- **Output Formats**: Text, JSON, HTML, PDF

**Key Functions:**
- `runScan()`: Main scanning orchestration
- `runIntegration()`: M365 integration via ScubaGear
- `performScan()`: Provider-specific scanning logic
- `generatePrioritizedRecommendations()`: Smart prioritization of fixes

### 2. Scanner Architecture

#### AWS Scanner (`pkg/aws/scanner.go`)
- **Client Management**: Initializes AWS SDK v2 clients for all services
- **Service Coverage**: S3, IAM, EC2, CloudTrail, RDS, VPC, Config, GuardDuty, SecurityHub, etc.
- **Framework Execution**: Routes to appropriate check modules based on framework

#### Azure Scanner (`pkg/azure/scanner.go`)
- **Authentication**: Uses DefaultAzureCredential for multiple auth methods
- **Service Coverage**: Storage, Network, Compute, KeyVault, Monitor, SQL, AAD
- **Microsoft Graph**: Integration for Azure AD operations

### 3. Compliance Check System

#### Check Interface (`pkg/aws/checks/types.go`)
```go
type Check interface {
    Run(ctx context.Context) ([]CheckResult, error)
    Name() string
}
```

#### Check Result Structure
```go
type CheckResult struct {
    Control           string            // Control ID (e.g., "CC6.6")
    Name              string            // Human-readable name
    Status            string            // PASS, FAIL, NOT_APPLICABLE, ERROR
    Evidence          string            // What was found
    Remediation       string            // How to fix
    RemediationDetail string            // Detailed fix commands
    Severity          string            // CRITICAL, HIGH, MEDIUM, LOW
    Priority          Priority          // Impact and timing info
    ScreenshotGuide   string            // Evidence collection steps
    ConsoleURL        string            // Direct link to AWS/Azure console
    Timestamp         time.Time         // When checked
    Frameworks        map[string]string // Framework mappings
}
```

#### Framework Mappings
The system uses a sophisticated mapping system to associate technical controls with multiple compliance frameworks:

- **SOC2**: Common Criteria (CC1-CC9), Availability (A1), Privacy (PI1), Confidentiality (C1)
- **PCI-DSS**: Requirements 1-12 with specific control IDs
- **CMMC**: Level 1 (17 practices) and Level 2 (110 practices)
- **NIST 800-53**: 19 control families (AC, AU, IA, SC, SI, etc.)

### 4. Check Implementation Examples

#### IAM Security Checks (`pkg/aws/checks/iam.go`)
- Root account MFA verification
- Password policy compliance
- Access key rotation (90-day requirement)
- Unused credentials detection

#### S3 Security Checks (`pkg/aws/checks/s3.go`)
- Public access block configuration
- Encryption at rest verification
- Versioning for backup/recovery
- Access logging configuration

#### SOC2 Common Criteria (`pkg/aws/checks/soc2_cc1_cc2.go`)
- **CC1**: Control Environment (governance, ethics, organizational structure)
- **CC2**: Communication and Information (internal/external communication)

### 5. Framework Crosswalk System

#### NIST 800-53 Mapping (`pkg/mappings/crosswalk.go`)
- Maps existing SOC2/PCI/CMMC controls to NIST 800-53 control families
- Provides ~150 automated technical controls
- Uses YAML configuration for flexible mappings
- Supports both direct control ID lookup and framework-based mapping

### 6. Report Generation

#### HTML Reports (`pkg/report/html.go`)
- Interactive web-based reports with tabs
- Automated vs manual control breakdown
- Evidence collection guides with step-by-step instructions
- Console links for direct access to AWS/Azure services
- Responsive design with modern UI

#### PDF Reports (`pkg/report/pdf.go`)
- Professional audit-ready reports
- Compliance disclaimers and framework-specific guidance
- Complete evidence collection guides
- Framework-specific checklists (PCI-DSS, CMMC, NIST 800-53)
- Cover page with compliance score visualization

### 7. Integration System

#### ScubaGear M365 Integration (`pkg/integrations/scubagear/parser.go`)
- Parses CISA ScubaGear JSON output
- Maps M365 findings to compliance frameworks
- Supports Entra ID, Exchange Online, SharePoint, Teams, Power Platform
- Uses contributor-provided mapping files for framework alignment

### 8. Evidence Collection

#### Evidence Tracker (`pkg/tracker/evidence.go`)
- Interactive HTML checklist for evidence collection
- Progress tracking with local storage
- Screenshot guidance and console links
- Export functionality for audit documentation

#### Remediation Scripts (`pkg/remediation/scripts.go`)
- Generates bash scripts for automated fixes
- Prioritizes critical and high-severity issues
- Includes safety warnings and review requirements

### 9. Progress Tracking

#### Progress Data Structure
```go
type ProgressData struct {
    AccountID    string          // Cloud account identifier
    LastScan     time.Time       // Most recent scan
    FirstScan    time.Time       // Initial scan
    ScanCount    int             // Total scans performed
    ScoreHistory []ScorePoint    // Historical compliance scores
    FixedIssues  map[string]bool // Tracked remediation progress
}
```

## Data Flow

1. **Authentication**: User configures cloud credentials (AWS CLI, Azure CLI, or service principal)
2. **Scanner Initialization**: Creates appropriate scanner with service clients
3. **Framework Selection**: Determines which compliance checks to run
4. **Check Execution**: Runs individual check modules for each service
5. **Result Aggregation**: Collects and categorizes all check results
6. **Framework Mapping**: Maps technical findings to compliance requirements
7. **Report Generation**: Creates HTML/PDF reports with evidence guides
8. **Progress Tracking**: Saves results for historical comparison

## Key Design Principles

### 1. Provider Agnostic
- Common check interface across AWS and Azure
- Unified result structure for consistent reporting
- Framework mappings work across all providers

### 2. Evidence-First Approach
- Every check includes screenshot guidance
- Console links for direct access to configurations
- Step-by-step evidence collection instructions

### 3. Auditor-Friendly
- Clear compliance disclaimers
- Framework-specific terminology and requirements
- Professional report formatting for audit submission

### 4. Extensible Architecture
- Easy to add new cloud providers
- Modular check system for new compliance frameworks
- Integration system for external tools

## Security Considerations

### 1. Read-Only Operations
- All scans use read-only permissions
- No modifications to cloud resources
- Safe for production environments

### 2. Credential Management
- Uses standard cloud credential chains
- No credential storage in the application
- Supports IAM roles and managed identities

### 3. Data Privacy
- No data transmission to external services
- All processing happens locally
- Results stored locally in user's home directory

## Performance Characteristics

### 1. Parallel Execution
- Multiple service checks run concurrently
- Efficient use of cloud API rate limits
- Configurable service selection

### 2. Caching
- Progress data cached locally
- Avoids redundant API calls
- Historical comparison capabilities

### 3. Resource Usage
- Minimal memory footprint
- Efficient API usage patterns
- Configurable verbosity levels

## Extension Points

### 1. Adding New Providers
1. Implement scanner interface in `pkg/{provider}/scanner.go`
2. Create check modules in `pkg/{provider}/checks/`
3. Add provider routing in main.go

### 2. Adding New Frameworks
1. Define framework constants in `types.go`
2. Add mappings to `FrameworkMappings` map
3. Create framework-specific check modules
4. Update crosswalk YAML configuration

### 3. Adding New Checks
1. Implement Check interface
2. Add to appropriate scanner's check list
3. Include framework mappings
4. Add evidence collection guidance

## Compliance Framework Coverage

### SOC2 Type II
- **64 controls** across Common Criteria (CC1-CC9)
- Maps to Trust Services Criteria
- Includes availability, confidentiality, and privacy controls

### PCI-DSS v4.0
- **30+ technical controls** across Requirements 1-12
- Stricter requirements than SOC2 (90-day key rotation vs 180)
- MFA required for ALL users, not just privileged

### CMMC Level 1
- **17 foundational practices** for Federal Contract Information (FCI)
- Required for DoD contractors
- Based on NIST SP 800-171 Rev 2

### NIST 800-53 Rev 5
- **~150 automated technical controls** via framework crosswalk
- Maps SOC2, PCI-DSS, and CMMC controls to 800-53 families
- Covers 19 control families: AC, AU, CA, CM, IA, IR, MA, MP, PE, PL, PM, PS, RA, SA, SC, SI, SR

### HIPAA Security Rule
- **Experimental** - Basic technical safeguards only
- Does not cover administrative or physical safeguards
- Use for initial assessment, not certification

## Future Enhancements

### Planned Features
- GCP support (Q4 2025)
- Prowler integration for complete 800-53 coverage
- FedRAMP baseline analysis (Q1 2026)
- Kubernetes compliance (Q1 2026)
- Automated evidence collection (Q2 2026)

### Integration Opportunities
- Terraform compliance scanning
- CI/CD pipeline integration
- SIEM integration for continuous monitoring
- Third-party audit tool integration

This architecture provides a solid foundation for multi-cloud compliance scanning while maintaining flexibility for future enhancements and framework additions.