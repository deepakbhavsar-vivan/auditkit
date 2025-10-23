# AuditKit Architecture Documentation

## Table of Contents
1. [Overview](#overview)
2. [Architecture Diagram](#architecture-diagram)
3. [Core Components](#core-components)
4. [Data Flow](#data-flow)
5. [Framework Support](#framework-support)
6. [Extension Points](#extension-points)

## Overview

AuditKit is a multi-cloud compliance scanning tool that automates the assessment of technical controls for various compliance frameworks including SOC2, PCI-DSS, HIPAA, CMMC, and NIST 800-53.

### Key Design Principles
- **Modular Architecture**: Each cloud provider, framework, and check type is modular and extensible
- **Framework Agnostic**: Core engine supports multiple compliance frameworks through mappings
- **Cloud Agnostic**: Unified interface for AWS, Azure, and future cloud providers
- **Evidence-Oriented**: Built around generating audit-ready evidence and remediation guidance
- **Zero Dependencies**: Minimal external dependencies for security and simplicity

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                           User Interface                             │
│                    (CLI: auditkit scan/report/etc)                  │
└─────────────────────────────────┬───────────────────────────────────┘
                                  │
┌─────────────────────────────────┴───────────────────────────────────┐
│                         Main Entry Point                             │
│                    (cmd/auditkit/main.go)                           │
│  • Command parsing     • Framework selection    • Output formatting  │
└─────────────────────────────────┬───────────────────────────────────┘
                                  │
        ┌─────────────────────────┴─────────────────────────┐
        │                                                   │
┌───────┴──────────┐                           ┌───────────┴──────────┐
│  Cloud Scanners  │                           │   Report Generators  │
├──────────────────┤                           ├──────────────────────┤
│ • AWS Scanner    │                           │ • PDF Generator      │
│ • Azure Scanner  │                           │ • HTML Generator     │
│ • M365 (via      │                           │ • JSON Output        │
│   ScubaGear)     │                           │ • Evidence Tracker   │
└───────┬──────────┘                           └──────────────────────┘
        │
┌───────┴──────────────────────────────────────┐
│           Framework-Specific Checks           │
├───────────────────────────────────────────────┤
│ AWS Checks:          │ Azure Checks:          │
│ • SOC2 (CC1-CC9)    │ • SOC2 (CC1-CC9)      │
│ • PCI-DSS           │ • PCI-DSS             │
│ • CMMC Level 1      │ • CMMC Level 1        │
│ • HIPAA (basic)     │ • HIPAA (basic)       │
└───────────────────────────────────────────────┘
        │
┌───────┴──────────────────────────────────────┐
│         Service-Level Check Modules           │
├───────────────────────────────────────────────┤
│ AWS:                 │ Azure:                 │
│ • S3                 │ • Storage              │
│ • IAM                │ • AAD/Entra            │
│ • EC2                │ • Compute              │
│ • CloudTrail         │ • Monitor              │
│ • RDS                │ • SQL                  │
│ • VPC                │ • Network              │
│ • Config             │ • KeyVault             │
│ • GuardDuty          │                        │
└───────────────────────────────────────────────┘
        │
┌───────┴──────────────────────────────────────┐
│           Framework Mappings                  │
├───────────────────────────────────────────────┤
│ • framework-crosswalk.yaml (800-53 mapping)  │
│ • types.go (control definitions)              │
│ • Framework-specific control IDs              │
└───────────────────────────────────────────────┘
```

## Core Components

### 1. Main Entry Point (`cmd/auditkit/main.go`)
The command-line interface that handles:
- Command parsing (scan, report, evidence, fix, progress, etc.)
- Provider selection (AWS, Azure)
- Framework selection (SOC2, PCI-DSS, CMMC, HIPAA, 800-53, all)
- Output format selection (text, json, html, pdf)
- Integration with external tools (ScubaGear, Prowler)

### 2. Cloud Scanners

#### AWS Scanner (`pkg/aws/scanner.go`)
- Initializes AWS SDK v2 clients for all required services
- Manages authentication via profiles, environment variables, or IAM roles
- Orchestrates framework-specific check execution
- Handles service-level error recovery

#### Azure Scanner (`pkg/azure/scanner.go`)
- Initializes Azure SDK clients including Microsoft Graph for Entra ID
- Supports multiple authentication methods (CLI, Service Principal, Managed Identity)
- Provides unified interface matching AWS scanner structure

### 3. Check System

#### Check Interface (`pkg/aws/checks/types.go`)
```go
type Check interface {
    Run(ctx context.Context) ([]CheckResult, error)
    Name() string
}

type CheckResult struct {
    Control           string            // Framework control ID
    Name              string            // Human-readable name
    Status            string            // PASS, FAIL, INFO, ERROR
    Evidence          string            // What was found
    Remediation       string            // CLI command to fix
    RemediationDetail string            // Additional fix details
    Severity          string            // CRITICAL, HIGH, MEDIUM, LOW
    Priority          Priority          // Structured priority info
    ScreenshotGuide   string            // Evidence collection steps
    ConsoleURL        string            // Direct console link
    Frameworks        map[string]string // Multi-framework mappings
}
```

#### Check Categories
1. **SOC2 Checks** (CC1-CC9)
   - Control Environment (CC1)
   - Communication (CC2)
   - Risk Assessment (CC3)
   - Monitoring (CC4)
   - Control Activities (CC5)
   - Logical Access (CC6)
   - System Operations (CC7)
   - Change Management (CC8)
   - Risk Mitigation (CC9)

2. **PCI-DSS Checks**
   - Network segmentation
   - Encryption requirements
   - Access control
   - Logging and monitoring
   - Vulnerability management

3. **CMMC Checks**
   - Level 1: 17 practices for FCI
   - Level 2: 110 practices for CUI (Pro version)

### 4. Report Generation

#### PDF Reports (`pkg/report/pdf.go`)
- Cover page with compliance score visualization
- Compliance disclaimer (automated vs manual controls)
- Executive summary
- Critical findings with remediation commands
- Complete evidence collection guide
- Framework-specific checklists

#### HTML Reports (`pkg/report/html.go`)
- Interactive web-based reports
- Tabbed interface for control categories
- Real-time filtering
- Direct console links
- Print-optimized CSS

### 5. Framework Mappings

#### Crosswalk System (`pkg/mappings/`)
- `framework-crosswalk.yaml`: Maps existing controls to NIST 800-53
- Enables framework translation without code duplication
- Example: SOC2 CC6.6 → NIST 800-53 IA-2, IA-2(1), IA-5

## Data Flow

### 1. Scan Flow
```
User Command → Main.go → Provider Scanner → Framework Checks → 
Service Checks → Cloud APIs → CheckResults → Aggregation → 
Output Formatting → User
```

### 2. Integration Flow (ScubaGear Example)
```
ScubaGear JSON → Parser → Integration Results → 
Control Mapping → Unified Format → Report Generation
```

### 3. Progress Tracking
```
Scan Results → Progress Data → ~/.auditkit/{account}.json → 
Historical Analysis → Trend Visualization
```

## Framework Support

### How Frameworks Work
1. **Control Definition**: Each control has a unique ID and maps to specific technical checks
2. **Multi-Framework Support**: Single check can satisfy multiple framework requirements
3. **Severity Mapping**: Framework-specific severity levels (e.g., PCI-DSS is stricter)
4. **Evidence Requirements**: Framework-specific screenshot guides and evidence needs

### Adding New Frameworks
1. Define control mappings in `types.go`
2. Create framework-specific check files (e.g., `pci_dss.go`)
3. Update scanner to recognize new framework
4. Add framework-specific report templates
5. Update documentation

## Extension Points

### 1. Adding Cloud Providers
- Implement scanner interface matching AWS/Azure pattern
- Create provider-specific check modules
- Map to existing framework controls
- Add authentication handling

### 2. Adding Checks
- Implement Check interface
- Define control mappings
- Add remediation commands
- Include screenshot guides
- Update framework mappings

### 3. Adding Integrations
- Create parser for external tool output
- Map to internal CheckResult format
- Handle framework translations
- Preserve evidence chains

### 4. Adding Output Formats
- Implement formatter for ComplianceResult
- Handle all control states
- Include evidence requirements
- Support framework-specific needs