# AuditKit Compliance Frameworks Guide

## Table of Contents
1. [Overview](#overview)
2. [SOC2 Type II](#soc2-type-ii)
3. [PCI-DSS v4.0](#pci-dss-v40)
4. [CMMC](#cmmc)
5. [HIPAA Security Rule](#hipaa-security-rule)
6. [NIST 800-53 Rev 5](#nist-800-53-rev-5)
7. [Framework Comparison](#framework-comparison)
8. [Multi-Framework Strategy](#multi-framework-strategy)

## Overview

AuditKit supports multiple compliance frameworks, each with specific requirements and control objectives. This guide explains how each framework is implemented and what to expect from scans.

### Key Concepts

- **Automated vs Manual Controls**: AuditKit checks technical configurations that can be automated. Policy and procedural controls require manual documentation.
- **Framework Mapping**: Many technical controls satisfy multiple frameworks. AuditKit maps these relationships automatically.
- **Severity Levels**: Different frameworks have different criticality levels for the same control.

## SOC2 Type II

### Overview
SOC2 (Service Organization Control 2) Type II is the most common framework for SaaS companies. It focuses on five Trust Service Criteria:

1. **Security** (Common Criteria)
2. **Availability** 
3. **Processing Integrity**
4. **Confidentiality**
5. **Privacy**

### Implementation in AuditKit

AuditKit checks are organized by Common Criteria (CC) families:

```
CC1 - Control Environment (Organizational)
CC2 - Communication and Information
CC3 - Risk Assessment
CC4 - Monitoring Activities
CC5 - Control Activities
CC6 - Logical and Physical Access Controls ← Most technical checks
CC7 - System Operations ← Security monitoring
CC8 - Change Management
CC9 - Risk Mitigation
```

### Key Technical Controls

#### CC6 - Logical Access (Most Critical)
```go
CC6.1 - Network segmentation and access restrictions
CC6.2 - Prevent unauthorized access (S3 public blocks, etc.)
CC6.3 - Encryption at rest
CC6.6 - Multi-factor authentication
CC6.7 - Password policies
CC6.8 - Access key rotation
```

#### CC7 - System Operations
```go
CC7.1 - Logging and monitoring enabled
CC7.2 - Security event detection
CC7.3 - Anomaly detection
CC7.4 - Performance monitoring
CC7.5 - Vulnerability scanning
```

### Example Checks

**MFA Check (CC6.6)**
```go
Control: "CC6.6"
Check: Root account has MFA enabled
Severity: CRITICAL
Evidence: "Root account does NOT have MFA enabled"
Remediation: "aws iam enable-mfa-device --user-name root --serial-number arn:aws:iam::123456789012:mfa/root"
```

**S3 Public Access (CC6.2)**
```go
Control: "CC6.2"
Check: S3 buckets block public access
Severity: CRITICAL
Evidence: "2 buckets allow public access: prod-data, customer-uploads"
Remediation: "aws s3api put-public-access-block --bucket prod-data ..."
```

## PCI-DSS v4.0

### Overview
Payment Card Industry Data Security Standard is required for any organization that handles credit card data. Version 4.0 introduced customized approaches and more flexibility.

### Key Requirements

1. **Network Security** (Requirements 1-2)
2. **Data Protection** (Requirements 3-4)
3. **Vulnerability Management** (Requirements 5-6)
4. **Access Control** (Requirements 7-9)
5. **Monitoring** (Requirements 10-11)
6. **Security Policies** (Requirement 12)

### Implementation in AuditKit

PCI-DSS has stricter requirements than SOC2:
- MFA required for ALL users (not just privileged)
- 90-day key rotation (vs 180 days)
- Quarterly vulnerability scans required
- 12-month minimum log retention

### Key Technical Controls

```go
// Network Segmentation
PCI-1.2.1: CDE (Cardholder Data Environment) isolated
PCI-1.3.1: No direct internet access to CDE

// Encryption
PCI-3.4: Data at rest encryption
PCI-4.1: Data in transit encryption

// Access Control
PCI-7.1: Least privilege access
PCI-8.3.1: MFA for all access

// Logging
PCI-10.1: Audit trails enabled
PCI-10.5.3: Logs retained for 12 months
```

### Example PCI-Specific Check

```go
func CheckPCIKeyRotation(ctx context.Context) CheckResult {
    // PCI requires 90-day rotation
    if keyAge > 90 {
        return CheckResult{
            Control: "PCI-8.2.4",
            Status: "FAIL",
            Evidence: fmt.Sprintf("Access key is %d days old (PCI max: 90)", keyAge),
            Severity: "CRITICAL",
            Remediation: "aws iam create-access-key && aws iam delete-access-key",
        }
    }
}
```

## CMMC

### Overview
Cybersecurity Maturity Model Certification is required for DoD contractors. Two levels:
- **Level 1**: 17 practices for FCI (Federal Contract Information)
- **Level 2**: 110 practices for CUI (Controlled Unclassified Information)

### CMMC Level 1 (Free)

The 17 foundational practices:

```
Access Control (AC)
- AC.L1-3.1.1: Authorized access to systems
- AC.L1-3.1.2: Control information flow

Identification & Authentication (IA)
- IA.L1-3.5.1: User identification
- IA.L1-3.5.2: Authentication

Media Protection (MP)
- MP.L1-3.8.3: Sanitize media

Physical Protection (PE)
- PE.L1-3.10.1: Limit physical access
- PE.L1-3.10.3: Escort visitors
- PE.L1-3.10.4: Physical access logs
- PE.L1-3.10.5: Control physical access

System & Information Integrity (SI)
- SI.L1-3.14.1: Flaw remediation
- SI.L1-3.14.2: Malicious code protection
- SI.L1-3.14.4: Update malicious code protection
- SI.L1-3.14.5: System & file scanning
```

### CMMC Level 2 (Pro)

Adds 93 practices covering:
- Configuration Management
- Incident Response
- Risk Assessment
- Security Assessment
- System and Communications Protection

### Implementation Example

```go
// CMMC Level 1 Check
func CheckCMMCAccessControl(ctx context.Context) CheckResult {
    // AC.L1-3.1.1: Limit system access
    if !iamPoliciesRestrictive() {
        return CheckResult{
            Control: "AC.L1-3.1.1",
            Name: "Limit system access to authorized users",
            Status: "FAIL",
            Evidence: "IAM policies allow excessive permissions",
            Frameworks: map[string]string{
                "CMMC": "AC.L1-3.1.1",
                "NIST-800-171": "3.1.1",
            },
        }
    }
}
```

## HIPAA Security Rule

### Overview
Health Insurance Portability and Accountability Act security requirements for protected health information (PHI).

### Key Safeguards

1. **Administrative Safeguards**
   - Risk assessments
   - Workforce training
   - Access management
   - Incident procedures

2. **Physical Safeguards**
   - Facility access
   - Workstation use
   - Device controls

3. **Technical Safeguards** (AuditKit focus)
   - Access control (164.312(a))
   - Audit controls (164.312(b))
   - Integrity (164.312(c))
   - Transmission security (164.312(e))

### Implementation

```go
// HIPAA Technical Safeguards
"164.312(a)(1)": "Unique user identification"
"164.312(a)(2)(i)": "Automatic logoff"
"164.312(a)(2)(iii)": "Encryption/decryption"
"164.312(b)": "Audit logs"
"164.312(c)(1)": "Integrity controls"
"164.312(e)(1)": "Transmission security"
```

### Note on HIPAA
HIPAA compliance requires:
- Signed BAAs (Business Associate Agreements)
- Risk assessments
- Policies and procedures
- Employee training

AuditKit only checks technical controls.

## NIST 800-53 Rev 5

### Overview
National Institute of Standards and Technology control catalog with ~1,000 controls across 20 families. Required for federal systems and FedRAMP.

### How AuditKit Handles 800-53

Instead of implementing 1,000 separate checks, AuditKit uses a **crosswalk approach**:

1. Existing checks map to 800-53 controls
2. Framework crosswalk translates automatically
3. ~150 technical controls covered

### Control Families

```
AC - Access Control
AU - Audit and Accountability
CA - Assessment and Authorization
CM - Configuration Management
CP - Contingency Planning
IA - Identification and Authentication
IR - Incident Response
MA - Maintenance
MP - Media Protection
PE - Physical Protection
PL - Planning
PM - Program Management
PS - Personnel Security
RA - Risk Assessment
SA - System Acquisition
SC - System and Communications Protection
SI - System and Information Integrity
SR - Supply Chain Risk Management
```

### Crosswalk Example

```yaml
# SOC2 MFA check maps to multiple 800-53 controls
CC6.6: [IA-2, IA-2(1), IA-5]

# When running 800-53 scan:
[FAIL] IA-2, IA-2(1), IA-5 - Authentication Controls (via CC6.6)
  Issue: Root account has NO MFA protection
  Fix: aws iam enable-mfa-device...
```

### Coverage Limitations

AuditKit covers:
- ✅ Technical controls (~150)
- ❌ Administrative controls (~500)
- ❌ Physical controls (~200)
- ❌ Organizational controls (~150)

## Framework Comparison

### Severity Differences

| Control | SOC2 | PCI-DSS | CMMC | HIPAA |
|---------|------|---------|------|-------|
| MFA for admins | HIGH | CRITICAL | CRITICAL | HIGH |
| MFA for all users | MEDIUM | CRITICAL | HIGH | MEDIUM |
| 90-day key rotation | MEDIUM | CRITICAL | HIGH | MEDIUM |
| Encryption at rest | HIGH | CRITICAL | CRITICAL | CRITICAL |
| Logging enabled | HIGH | CRITICAL | HIGH | CRITICAL |

### Unique Requirements

**PCI-DSS Specific**
- Quarterly vulnerability scans
- Annual penetration testing
- Network segmentation validation
- 12-month log retention

**CMMC Specific**
- Media sanitization procedures
- Physical access logs
- Visitor escort requirements
- Flaw remediation timelines

**HIPAA Specific**
- Automatic logoff
- Audit log reviews
- Integrity controls
- PHI encryption

## Multi-Framework Strategy

### Running All Frameworks

```bash
auditkit scan -framework all
```

Benefits:
- Single scan satisfies multiple audits
- Identify framework-specific gaps
- Prioritize fixes by impact

### Framework Priority

If you need multiple frameworks, fix in this order:

1. **PCI-DSS** - Strictest requirements
2. **CMMC Level 2** - Comprehensive coverage
3. **HIPAA** - Healthcare specific
4. **SOC2** - Good baseline
5. **NIST 800-53** - Most comprehensive

### Overlapping Controls

Many controls satisfy multiple frameworks:

```
MFA Implementation satisfies:
- SOC2: CC6.6
- PCI-DSS: 8.3.1
- HIPAA: 164.312(a)(2)(i)
- CMMC: IA.L1-3.5.2
- NIST 800-53: IA-2, IA-2(1)
```

Fix once, comply with all.

### Evidence Collection

Different frameworks require different evidence:

**SOC2**
- Screenshots of configurations
- Sample testing (3-5 examples)
- Point-in-time evidence

**PCI-DSS**
- Full population testing
- Quarterly scan reports
- Configuration standards

**CMMC**
- System Security Plan (SSP)
- Practice implementation evidence
- Continuous monitoring

### Auditor Expectations

**SOC2 Auditor (CPA)**
- Wants risk-based approach
- Samples configurations
- Reviews policies

**PCI-DSS Assessor (QSA)**
- Requires 100% compliance
- Validates all systems
- Strict evidence requirements

**CMMC Assessor (C3PAO)**
- Verifies all 17/110 practices
- Requires documentation
- On-site assessment