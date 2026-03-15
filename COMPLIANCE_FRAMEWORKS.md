# AuditKit Compliance Frameworks Guide

## Overview

AuditKit supports multiple compliance frameworks with automated technical controls. This guide provides detailed information about each framework's coverage, requirements, and implementation.

## Supported Frameworks

### 1. SOC2 Type II

**Coverage:** 64 automated controls across Common Criteria (CC1-CC9)

**Trust Services Criteria:**
- **CC1 - Control Environment:** Organizational governance, ethics, and structure
- **CC2 - Communication and Information:** Information flow and communication
- **CC3 - Risk Assessment:** Risk identification and management
- **CC4 - Monitoring Activities:** Ongoing monitoring and evaluation
- **CC5 - Control Activities:** Control implementation and operation
- **CC6 - Logical and Physical Access Controls:** Access management and security
- **CC7 - System Operations:** System monitoring and incident response
- **CC8 - Change Management:** System changes and updates
- **CC9 - Risk Mitigation:** Risk response and mitigation

**Additional Criteria:**
- **A1 - Availability:** System availability and backup controls
- **PI1 - Privacy:** Data privacy and protection controls
- **C1 - Confidentiality:** Data confidentiality controls

**Key Controls:**
- CC6.6: Multi-factor authentication for privileged access
- CC6.2: Network security controls
- CC6.3: Encryption of data at rest
- CC7.1: Security monitoring and logging
- CC6.8: Access key rotation

**Audit Requirements:**
- Annual third-party assessment by CPA firm
- Management assertion letter
- Type II report covers 12-month period
- Continuous monitoring recommended

### 2. PCI-DSS v4.0

**Coverage:** 30+ technical controls across Requirements 1-12

**Requirements:**
- **Req 1:** Install and maintain network security controls
- **Req 2:** Apply secure configurations to all system components
- **Req 3:** Protect stored cardholder data
- **Req 4:** Protect cardholder data with strong cryptography during transmission
- **Req 5:** Protect all systems against malware and regularly update anti-virus software
- **Req 6:** Develop and maintain secure systems and applications
- **Req 7:** Restrict access to cardholder data by business need to know
- **Req 8:** Identify and authenticate access to system components
- **Req 9:** Restrict physical access to cardholder data
- **Req 10:** Log and monitor all access to network resources and cardholder data
- **Req 11:** Regularly test security systems and processes
- **Req 12:** Support information security with organizational policies

**Key Controls:**
- 8.3.1: MFA for all console access
- 3.4: Encrypt stored cardholder data
- 8.2.3: Strong password requirements
- 8.2.4: Password rotation every 90 days
- 10.1: Audit trail implementation
- 1.2.1: No direct public access to cardholder data environment

**Audit Requirements:**
- Annual assessment by Qualified Security Assessor (QSA)
- Quarterly vulnerability scans by Approved Scanning Vendor (ASV)
- Self-Assessment Questionnaire (SAQ) for smaller merchants
- Continuous compliance monitoring

### 3. CMMC Level 1

**Coverage:** 17 foundational practices for Federal Contract Information (FCI)

**Practice Families:**
- **AC (Access Control):** 3 practices
- **AT (Awareness and Training):** 1 practice
- **AU (Audit and Accountability):** 2 practices
- **CA (Security Assessment):** 1 practice
- **CM (Configuration Management):** 1 practice
- **IA (Identification and Authentication):** 2 practices
- **IR (Incident Response):** 1 practice
- **MA (Maintenance):** 1 practice
- **MP (Media Protection):** 1 practice
- **PE (Physical Protection):** 1 practice
- **PS (Personnel Security):** 1 practice
- **RA (Risk Assessment):** 1 practice
- **SA (System and Services Acquisition):** 1 practice
- **SC (System and Communications Protection):** 1 practice
- **SI (System and Information Integrity):** 1 practice

**Key Practices:**
- AC.L1-3.1.1: Limit information system access to authorized users
- AC.L1-3.1.2: Limit information system access to authorized processes
- IA.L1-3.5.1: Identify system users and processes acting on behalf of users
- IA.L1-3.5.2: Authenticate identities before allowing access
- SC.L1-3.13.1: Control and monitor user-installed software

**Audit Requirements:**
- Self-assessment for Level 1
- C3PAO assessment for Level 2+
- Annual reassessment required
- Continuous monitoring recommended

### 4. CMMC Level 2 (Pro Version)

**Coverage:** 110 practices for Controlled Unclassified Information (CUI)

**Additional Practice Families:**
- **AT (Awareness and Training):** 3 practices (vs 1 in Level 1)
- **AU (Audit and Accountability):** 9 practices (vs 2 in Level 1)
- **CA (Security Assessment):** 5 practices (vs 1 in Level 1)
- **CM (Configuration Management):** 9 practices (vs 1 in Level 1)
- **IA (Identification and Authentication):** 11 practices (vs 2 in Level 1)
- **IR (Incident Response):** 3 practices (vs 1 in Level 1)
- **MA (Maintenance):** 6 practices (vs 1 in Level 1)
- **MP (Media Protection):** 9 practices (vs 1 in Level 1)
- **PE (Physical Protection):** 6 practices (vs 1 in Level 1)
- **PS (Personnel Security):** 2 practices (same as Level 1)
- **RA (Risk Assessment):** 4 practices (vs 1 in Level 1)
- **SA (System and Services Acquisition):** 1 practice (same as Level 1)
- **SC (System and Communications Protection):** 16 practices (vs 1 in Level 1)
- **SI (System and Information Integrity):** 7 practices (vs 1 in Level 1)

**Key Additional Practices:**
- AU.L2-3.3.1: Create and retain audit logs
- AU.L2-3.3.2: Ensure audit logs are reviewed and analyzed
- CA.L2-3.12.1: Periodically assess organizational systems
- CM.L2-3.4.1: Establish and maintain baseline configurations
- IA.L2-3.5.3: Use multifactor authentication for local and network access
- IR.L2-3.6.1: Establish operational incident handling capability
- SC.L2-3.13.1: Control and monitor user-installed software
- SC.L2-3.13.2: Ensure mobile and other devices are configured securely

**Audit Requirements:**
- C3PAO assessment required
- Annual reassessment
- Continuous monitoring mandatory
- Documentation requirements significantly higher

### 5. NIST 800-53 Rev 5

**Coverage:** ~150 automated technical controls via framework crosswalk

**Control Families:**
- **AC (Access Control):** 25 controls
- **AT (Awareness and Training):** 4 controls
- **AU (Audit and Accountability):** 16 controls
- **CA (Security Assessment and Authorization):** 6 controls
- **CM (Configuration Management):** 12 controls
- **CP (Contingency Planning):** 13 controls
- **IA (Identification and Authentication):** 11 controls
- **IR (Incident Response):** 11 controls
- **MA (Maintenance):** 6 controls
- **MP (Media Protection):** 8 controls
- **PE (Physical and Environmental Protection):** 20 controls
- **PL (Planning):** 6 controls
- **PM (Program Management):** 3 controls
- **PS (Personnel Security):** 5 controls
- **RA (Risk Assessment):** 6 controls
- **SA (System and Services Acquisition):** 8 controls
- **SC (System and Communications Protection):** 33 controls
- **SI (System and Information Integrity):** 18 controls
- **SR (Supply Chain Risk Management):** 2 controls

**Key Controls:**
- AC-2: Account Management
- AC-3: Access Enforcement
- AC-17: Remote Access
- AU-2: Audit Events
- AU-3: Content of Audit Records
- AU-12: Audit Generation
- IA-2: Identification and Authentication
- IA-5: Authenticator Management
- SC-7: Boundary Protection
- SC-8: Transmission Confidentiality and Integrity
- SC-28: Protection of Information at Rest
- SI-2: Flaw Remediation

**Audit Requirements:**
- Continuous monitoring approach
- Annual security assessments
- Risk-based authorization decisions
- Documentation of security controls

### 6. HIPAA Security Rule

**Coverage:** ~10 basic technical safeguards (experimental)

**Administrative Safeguards:**
- 164.308(a)(1): Security Officer
- 164.308(a)(2): Workforce Security
- 164.308(a)(3): Information Access Management
- 164.308(a)(4): Access Authorization and Establishment
- 164.308(a)(5): Workforce Training and Information Access Management
- 164.308(a)(6): Security Incident Procedures
- 164.308(a)(7): Contingency Plan
- 164.308(a)(8): Evaluation

**Physical Safeguards:**
- 164.310(a)(1): Facility Access and Control
- 164.310(a)(2): Workstation Use
- 164.310(a)(2): Workstation Controls
- 164.310(b): Device and Media Controls

**Technical Safeguards:**
- 164.312(a)(1): Access Control
- 164.312(a)(2)(i): Unique User Identification
- 164.312(a)(2)(ii): Emergency Access Procedure
- 164.312(a)(2)(iii): Automatic Logoff
- 164.312(a)(2)(iv): Encryption and Decryption
- 164.312(b): Audit Controls
- 164.312(c)(1): Integrity
- 164.312(c)(2): Person or Entity Authentication
- 164.312(d): Transmission Security

**Key Technical Controls:**
- 164.312(a)(1): Access control to ePHI
- 164.312(a)(2)(i): Unique user identification
- 164.312(a)(2)(iv): Encryption of ePHI
- 164.312(b): Audit controls
- 164.312(c)(1): Integrity controls
- 164.312(e)(1): Transmission security

**Audit Requirements:**
- Risk assessment required
- Security officer designation
- Workforce training
- Incident response procedures
- Business associate agreements

## Framework Comparison

| Framework | Controls | Focus | Audit Frequency | Cost |
|-----------|----------|-------|-----------------|------|
| SOC2 | 64 | Service organizations | Annual | $15K-50K |
| PCI-DSS | 30+ | Payment card data | Annual | $5K-25K |
| CMMC L1 | 17 | Federal contractors | Self-assessment | Free |
| CMMC L2 | 110 | DoD contractors | Annual | $25K-100K |
| NIST 800-53 | 150+ | Federal systems | Continuous | $50K-200K |
| HIPAA | 10+ | Healthcare | Risk-based | $10K-30K |

## Implementation Guidelines

### 1. Framework Selection

**Choose SOC2 if:**
- You're a service organization
- You need broad market recognition
- You handle customer data
- You want annual certification

**Choose PCI-DSS if:**
- You process payment card data
- You're a merchant or service provider
- You need specific payment security requirements
- You want quarterly vulnerability scanning

**Choose CMMC if:**
- You're a DoD contractor
- You handle Federal Contract Information (FCI)
- You need Controlled Unclassified Information (CUI) protection
- You want to bid on DoD contracts

**Choose NIST 800-53 if:**
- You're a federal agency or contractor
- You need comprehensive security controls
- You want continuous monitoring
- You're implementing FedRAMP

**Choose HIPAA if:**
- You're a healthcare organization
- You handle protected health information (PHI)
- You need healthcare-specific requirements
- You want risk-based approach

### 2. Implementation Phases

#### Phase 1: Assessment
1. Run initial compliance scan
2. Identify critical gaps
3. Prioritize remediation efforts
4. Document current state

#### Phase 2: Remediation
1. Fix critical issues first
2. Implement security controls
3. Update policies and procedures
4. Train staff on requirements

#### Phase 3: Documentation
1. Collect evidence for all controls
2. Document policies and procedures
3. Create audit trails
4. Prepare for assessment

#### Phase 4: Assessment
1. Engage qualified assessor
2. Provide evidence and documentation
3. Address findings
4. Obtain certification

### 3. Evidence Collection

#### Automated Evidence
- Screenshots of console configurations
- API responses showing settings
- Configuration files and scripts
- Log entries and monitoring data

#### Manual Evidence
- Policy documents
- Training records
- Incident response procedures
- Business continuity plans
- Third-party assessments
- Physical security documentation

### 4. Continuous Monitoring

#### Technical Controls
- Automated compliance scanning
- Security monitoring and alerting
- Configuration drift detection
- Vulnerability management

#### Administrative Controls
- Regular policy reviews
- Staff training updates
- Incident response testing
- Business continuity exercises

## Common Pitfalls

### 1. Scope Creep
- Don't try to implement all frameworks simultaneously
- Start with one framework and expand
- Focus on business requirements first

### 2. Documentation Gaps
- Many controls require manual documentation
- Don't rely solely on automated checks
- Maintain evidence collection discipline

### 3. Third-Party Dependencies
- Include business associates in scope
- Ensure vendor compliance
- Document third-party relationships

### 4. Continuous Compliance
- Compliance is ongoing, not one-time
- Regular monitoring and updates required
- Staff training and awareness critical

## Getting Help

### 1. AuditKit Resources
- GitHub Issues: Technical support
- Documentation: Implementation guides
- Sample reports: Reference implementations

### 2. Professional Services
- Compliance consultants
- Security assessors
- Legal counsel for requirements

### 3. Community Support
- Compliance forums
- Professional associations
- Industry conferences

This guide provides comprehensive information about AuditKit's compliance framework support and implementation guidance for organizations seeking certification.