# AuditKit Documentation

Welcome to the comprehensive documentation for AuditKit - the open-source multi-cloud compliance scanner.

## Overview

AuditKit automates technical compliance checks for SOC2, PCI-DSS, HIPAA, CMMC, and NIST 800-53 across AWS, Azure, and Microsoft 365 environments. It provides immediate pass/fail results, remediation commands, and audit-ready reports.

## Documentation Structure

### Core Documentation

1. **[Architecture](ARCHITECTURE.md)** - System design and component overview
   - Architecture diagrams
   - Core components
   - Data flow
   - Extension points

2. **[How It Works](HOW_IT_WORKS.md)** - Detailed explanation of AuditKit's operation
   - Scanning process
   - Check implementation
   - Framework mapping
   - Report generation

3. **[Development Guide](DEVELOPMENT_GUIDE.md)** - For contributors and developers
   - Setup instructions
   - Adding new checks
   - Adding cloud providers
   - Testing guidelines

4. **[Compliance Frameworks](COMPLIANCE_FRAMEWORKS.md)** - Framework-specific information
   - SOC2 Type II
   - PCI-DSS v4.0
   - CMMC Levels 1 & 2
   - HIPAA Security Rule
   - NIST 800-53 Rev 5

5. **[API Reference](API_REFERENCE.md)** - Complete API documentation
   - CLI commands
   - Core types
   - Interfaces
   - Usage examples

6. **[Troubleshooting](TROUBLESHOOTING.md)** - Common issues and solutions
   - Authentication problems
   - Scanning errors
   - Performance optimization
   - Debugging tips

## Quick Start

### Installation

```bash
# Clone repository
git clone https://github.com/guardian-nexus/auditkit
cd auditkit/scanner

# Build
go build ./cmd/auditkit

# Or install directly
go install github.com/guardian-nexus/auditkit/scanner/cmd/auditkit@latest
```

### Basic Usage

```bash
# AWS SOC2 scan
auditkit scan -provider aws -framework soc2

# Azure PCI-DSS scan with PDF report
auditkit scan -provider azure -framework pci -format pdf -output report.pdf

# All frameworks scan
auditkit scan -framework all
```

## Key Concepts

### Automated vs Manual Controls

AuditKit focuses on **technical controls** that can be programmatically verified:
- ✅ Infrastructure configuration
- ✅ Access controls
- ✅ Encryption settings
- ✅ Logging configuration
- ❌ Organizational policies
- ❌ Training records
- ❌ Physical security

### Multi-Framework Support

Single technical check can satisfy multiple framework requirements:
- MFA enabled → SOC2 CC6.6, PCI-DSS 8.3.1, HIPAA 164.312(a)(2)(i)
- Encryption → SOC2 CC6.3, PCI-DSS 3.4, HIPAA 164.312(a)(2)(iv)

### Evidence-Oriented Design

Each check provides:
1. **Status** - PASS/FAIL/INFO
2. **Evidence** - What was found
3. **Remediation** - How to fix it
4. **Screenshot Guide** - How to collect evidence
5. **Console URL** - Direct link to fix

## Architecture Highlights

### Modular Design
```
Core Engine → Cloud Providers → Framework Checks → Service Checks → Reports
```

### Provider Abstraction
All cloud providers implement common interfaces, allowing uniform handling across AWS, Azure, and future providers.

### Framework Crosswalk
Maps existing checks to multiple frameworks without code duplication. For example, NIST 800-53 scanning uses the crosswalk to map SOC2/PCI checks to 800-53 controls.

## Common Use Cases

### 1. Pre-Audit Assessment
```bash
# Run comprehensive scan before audit
auditkit scan -framework soc2 -format pdf -output pre-audit.pdf
```

### 2. Continuous Compliance
```bash
# Regular scans to track progress
auditkit scan -framework all
auditkit progress  # View improvement over time
```

### 3. Multi-Cloud Compliance
```bash
# Scan AWS
auditkit scan -provider aws -framework pci

# Scan Azure  
auditkit scan -provider azure -framework pci

# Import M365 from ScubaGear
auditkit integrate -source scubagear -file results.json
```

### 4. Remediation Workflow
```bash
# Generate fix script
auditkit fix -output remediation.sh

# Review and execute
chmod +x remediation.sh
./remediation.sh
```

## Framework Coverage

| Framework | Technical Controls | Manual Controls | Notes |
|-----------|-------------------|-----------------|-------|
| SOC2 | 64 | ~100 | Full Common Criteria |
| PCI-DSS | 30+ | ~200 | Stricter than SOC2 |
| CMMC L1 | 17 | ~20 | Basic practices |
| CMMC L2 | 110 | ~50 | Pro version |
| HIPAA | ~10 | ~50 | Technical safeguards |
| NIST 800-53 | ~150 | ~850 | Via crosswalk |

## Best Practices

### 1. Start with SOC2
Most comprehensive baseline that maps well to other frameworks.

### 2. Fix Critical Issues First
Focus on CRITICAL severity items - these will fail any audit.

### 3. Use Evidence Tracker
```bash
auditkit evidence -output tracker.html
```
Track screenshot collection for audit preparation.

### 4. Regular Scanning
Weekly scans help maintain compliance and catch drift early.

### 5. Multi-Framework Efficiency
```bash
auditkit scan -framework all
```
Fix controls once to satisfy multiple frameworks.

## Integration Ecosystem

### Current Integrations
- **ScubaGear** - Microsoft 365 compliance
- **AWS/Azure CLIs** - Authentication and API access

### Planned Integrations
- **Prowler** - Extended AWS/Azure security scanning
- **Cloud Custodian** - Policy as code
- **SIEM Tools** - Log analysis integration

## Support

- **GitHub Issues**: Bug reports and feature requests
- **Documentation**: This comprehensive guide
- **Examples**: `/docs/examples/` directory
- **Community**: Discussions and Q&A

## Contributing

See [CONTRIBUTING.md](../CONTRIBUTING.md) for:
- Code of conduct
- Development setup
- Pull request process
- Coding standards

## License

Apache 2.0 - See [LICENSE](../LICENSE) for details.

---

**Built by engineers who've survived too many compliance audits.**