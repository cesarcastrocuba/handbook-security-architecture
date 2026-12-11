# Outline — *Security Architecture Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 2, 2026-12-11 |
| Approval evidence | Owner approval of the merge of [PR #2](https://github.com/cesarcastrocuba/handbook-security-architecture/pull/2) |
| Version | 0.1 |
| Date | 2026-12-11 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.1.0` |
| Pilot | Section 10.1 Logical Components and Policy Decisions — Gate 3 approved 2026-12-11 ([PR #3](https://github.com/cesarcastrocuba/handbook-security-architecture/pull/3)) |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway* and ends with a *Worked
Example* (with its *Review Checklist*) and *Further Reading*; those elements are not repeated below.
"EA", "SA" and "SwA" refer to the *Enterprise*, *Solutions* and *Software Architecture Handbooks*;
"SSD" and "DIR" to the *Secure Software Delivery* and *Detection and Incident Response Handbooks*.
A ⚠ marks a topic with a counterpart in the architecture trilogy: this book treats it in more depth
first and then links to that section. A → marks an interface with a sibling security book.

The toolkit groups the reading order into front matter, chapters, appendices and references; the
five parts below are an editorial grouping, presented in the introduction.

## Front matter

- **Document Control**
- **Introduction** — Purpose · Scope · Security Architecture and the Two Trilogies · Audience and
  Prerequisites · How to Use This Handbook · Conventions · Reference Scenario
- **The Security Architect Role** — Responsibilities and Accountabilities · Working with the CISO,
  Risk and Audit · Working with Enterprise, Solutions and Software Architects (RACI consistent with
  EA and SA) · Competencies and Career Paths · Anti-Patterns

## Part I — Foundations and practice

### Chapter 1 — Security Architecture Foundations ⚠ EA 15, SA 13, SwA 18

1.1 What Security Architecture Is · 1.2 Security at Enterprise, Solution and Software Level ·
1.3 Security Objectives Beyond Confidentiality, Integrity and Availability · 1.4 Assets, Threats,
Vulnerabilities and Controls · 1.5 The Security Architecture Lifecycle → DIR 5 (telemetry the
design must produce) · 1.6 Worked Example — Scoping Security Architecture for the Retailer

*Sources:* Enterprise Security Architecture (Sherwood, Clark and Lynas); NIST CSF 2.0; ISO/IEC
27001:2022; Secure by Design (Johnsson, Deogun and Sawano); Alice and Bob Learn Application Security.

### Chapter 2 — The Security Architecture Practice ⚠ EA 2, EA 18

2.1 Mandate, Charter and Services · 2.2 Roles and Federation · 2.3 Engagement Models with Delivery
Teams · 2.4 Security Design Authority and Reviews · 2.5 Security Architecture Debt · 2.6 Worked
Example — Standing Up the Practice After the Acquisition

*Sources:* The Practice of Enterprise Architecture; The Software Architect Elevator; Team
Topologies; NIST SP 800-160 Vol. 1.

### Chapter 3 — Security Frameworks and Reference Architectures ⚠ EA 15.1, EA 15.5, SA 13.1.2

3.1 SABSA in Depth · 3.2 NIST Cybersecurity Framework 2.0 and Profiles · 3.3 ISO/IEC 27001 and
27002 · 3.4 CIS Controls and Benchmarks · 3.5 Reference Security Architectures · 3.6 Worked
Example — A Target Profile for Important Business Services

*Sources:* Enterprise Security Architecture (SABSA); NIST CSF 2.0 (2024); ISO/IEC 27001:2022 and
27002:2022; CIS Controls v8.1; NIST SP 800-207; published cloud security benchmarks as labelled
examples.

### Chapter 4 — Security Risk Engineering ⚠ EA 15.2, SA 13.1.1

4.1 Risk-Based Security Architecture · 4.2 Quantifying Cyber Risk · 4.3 Threat Modelling at
System-of-Systems Scale → SSD 4 · 4.4 Attack Paths and Crown Jewels · 4.5 Risk Treatment and Residual
Risk · 4.6 Worked Example — Quantifying Ransomware Risk for Store Operations

*Sources:* ISO/IEC 27005:2022; NIST SP 800-30 Rev. 1; Measuring and Managing Information Risk (FAIR);
Threat Modeling: Designing for Security (Shostack); Threat Modeling (Tarandach and Coles); MITRE
ATT&CK.

### Chapter 5 — Security Requirements and Control Design ⚠ SA 13.1.2, SA Appendix F

5.1 From Risks to Security Requirements → SSD 3 · 5.2 Control Types and Layers · 5.3 Control
Catalogues and Common Control Frameworks · 5.4 Control Effectiveness and Assurance · 5.5 Security
Patterns and Anti-Patterns · 5.6 Worked Example — A Common Control Set for PCI DSS, NIS2 and ISO 27001

*Sources:* NIST SP 800-53 Rev. 5; CSA Cloud Controls Matrix v4; Pattern and Security Requirements
(Beckers); PCI DSS v4.0.1; OWASP ASVS 5.0.

## Part II — Identity and trust

### Chapter 6 — Identity Architecture ⚠ SA 13.2, EA 15.4, SwA 18.4

6.1 The Identity Fabric · 6.2 Authentication Assurance and Phishing-Resistant Methods (factors,
passkeys and FIDO2, AAL/IAL/FAL) · 6.3 Federation Architecture (SAML 2.0, OpenID Connect, OAuth 2.0
and 2.1 flows, token exchange, FAPI 2.0) · 6.4 Session and Token Architecture (opaque tokens and
introspection, JWT structure and validation, access-token profile, refresh-token rotation,
proof-of-possession, revocation, back end for front end) · 6.5 The Identity Attack Surface → DIR 8 ·
6.6 Worked Example — Consolidating Three Workforce Directories

*Sources:* NIST SP 800-63-4; OAuth 2 in Action; OpenID Connect in Action; Keycloak — Identity and
Access Management for Modern Applications (labelled example); IETF RFC 7519, RFC 9068, RFC 9449,
RFC 9700; FIDO Alliance specifications.

### Chapter 7 — Authorization and Access Governance ⚠ SA 13.3, SwA 18.4.2

7.1 Authorization Models (RBAC, ABAC, ReBAC, scopes and fine-grained permissions) · 7.2 Externalized
Authorization and Policy Engines · 7.3 Identity Governance and Administration (joiner-mover-leaver,
reviews, segregation of duties, SCIM) · 7.4 Privileged and Just-in-Time Access · 7.5 Third-Party and
B2B Access · 7.6 Worked Example — Removing Standing Privilege from Store Systems

*Sources:* NIST SP 800-162; OpenID AuthZEN; Policy as Code (Ray); API Security in Action; ISO/IEC
27002:2022.

### Chapter 8 — Customer and Partner Identity ⚠ EA 15.4.4

8.1 Customer Identity Architecture · 8.2 Account Takeover and Bot Defence · 8.3 Consent and
Preferences · 8.4 Partner and Marketplace Access · 8.5 Proofing, Recovery and Passkeys · 8.6 Worked
Example — Merging Customer Accounts After the Acquisition

*Sources:* NIST SP 800-63-4; OWASP Automated Threats to Web Applications; GDPR; OpenID Connect in
Action.

### Chapter 9 — Workload and Machine Identity ⚠ SA 13.2.5, EA 15.4.5, SwA 18.5.1

9.1 Non-Human Identity Inventory · 9.2 Workload Identity Federation · 9.3 Eliminating Long-Lived
Secrets → SSD 15.3 · 9.4 Certificates and Short-Lived Credentials (mTLS, SPIFFE, ACME) · 9.5 Identity
for AI Agents · 9.6 Worked Example — Secretless Access from the Order Service

*Sources:* SPIFFE specification; Microservices Security in Action; Zero Trust Networks 2nd ed.;
CA/Browser Forum Baseline Requirements; IETF RFC 8555.

### Chapter 10 — Zero Trust Architecture in Depth ⚠ SA 13.4.1, EA 15.3

10.1 Logical Components and Policy Decisions · 10.2 Maturity Models · 10.3 Device Trust and Posture ·
10.4 Zero Trust Network Access, SSE and SASE · 10.5 Migrating from Perimeter Models · 10.6 Worked
Example — Zero Trust Access for Store and Warehouse Staff

*Sources:* NIST SP 800-207 and SP 1800-35; CISA Zero Trust Maturity Model 2.0; Zero Trust Networks
2nd ed. (Rais, Morillo, Gilman and Barth).

## Part III — Protecting infrastructure and data

### Chapter 11 — Network Security Architecture ⚠ SA 12.2

11.1 Segmentation and Microsegmentation · 11.2 Secure Connectivity and Service Mesh · 11.3 Edge
Protection: WAF, WAAP and DDoS · 11.4 DNS, Email and Domain Security · 11.5 Egress Control and
Inspection · 11.6 Worked Example — Segmenting the Cardholder Data Environment

*Sources:* Cryptography and Network Security 8th ed. (Stallings); PCI DSS v4.0.1; NIST SP 800-41;
IETF RFC 7489 (DMARC); Zero Trust Networks 2nd ed.

### Chapter 12 — Cloud Security Architecture ⚠ SA 12.1, SA 17.6–17.7, EA 14.2

12.1 Shared Responsibility in Practice · 12.2 Secure Landing Zones and Organization Policies →
SSD 16 · 12.3 Cloud Entitlements · 12.4 Posture Management and Cloud-Native Protection · 12.5
Multi-Cloud and Sovereignty Controls · 12.6 Worked Example — Security Guardrails for the First
Migration Wave

*Sources:* CSA Security Guidance v5 and CCM v4; Enterprise Cloud Strategy 2nd ed.; cloud
adoption frameworks and security benchmarks as labelled examples; ISO/IEC 27017.

### Chapter 13 — Platform and Workload Security ⚠ SA 12.3, SA 13.4.4, SA 13.4.6

13.1 Hardening and Immutable Infrastructure · 13.2 Container and Kubernetes Security Architecture →
SSD 18 · 13.3 Serverless, Managed Services and Tenant Isolation · 13.4 Confidential Computing · 13.5
End-User Devices, Media and Physical Security · 13.6 Worked Example — A Hardened Runtime for the
Checkout Platform

*Sources:* CIS Benchmarks; NIST SP 800-190; Kubernetes in Action; Managing Kubernetes; NIST SP
800-88 Rev. 2; ISO/IEC 27002:2022 (physical controls).

### Chapter 14 — Data Security Architecture ⚠ SA 13.4.2–13.4.3, EA 10.6

14.1 Discovery and Classification · 14.2 Data-Centric Controls · 14.3 Encryption Architecture
(envelope encryption, BYOK, HYOK) · 14.4 Tokenization and Scope Reduction · 14.5 Securing Analytics
and Data Products · 14.6 Worked Example — Protecting the Customer Data Product

*Sources:* NIST SP 800-111; PCI DSS v4.0.1 and PCI tokenization guidance; DAMA-DMBOK 2nd ed.;
Architecting Data and Machine Learning Platforms.

### Chapter 15 — Cryptography and Key Management ⚠ SA 13.4.2, SA 13.4.5, SwA 18.5.2

15.1 Cryptographic Inventory and Agility · 15.2 Key Management Architecture (KMS, HSM, key
hierarchy, custody and destruction) · 15.3 Public Key Infrastructure Design · 15.4 Post-Quantum
Migration · 15.5 Cryptographic Governance · 15.6 Worked Example — A Post-Quantum Migration Plan

*Sources:* Cryptography and Network Security 8th ed.; NIST SP 800-57 Part 1 Rev. 5; FIPS 140-3; FIPS
203, 204 and 205; NIST IR 8547; NIST SP 800-131A.

### Chapter 16 — Privacy Engineering Architecture ⚠ SA 13.9, EA 10.6

16.1 Privacy Threat Modelling · 16.2 Privacy-Enhancing Technologies · 16.3 Data-Subject Rights at
Scale · 16.4 Retention, Deletion and Sanitization · 16.5 Transfers and Residency · 16.6 Worked
Example — Deletion Across 150 Applications

*Sources:* LINDDUN; ISO/IEC 27701; ISO/IEC 31700-1; GDPR; NIST Privacy Framework 1.0; NIST SP 800-88
Rev. 2.

## Part IV — Applications, ecosystems and emerging domains

### Chapter 17 — Application and API Security Architecture ⚠ SA 13.5, SwA 12.6, SwA 13

17.1 Application Security Reference Architecture · 17.2 API Security Architecture · 17.3 Browser and
Front-End Security · 17.4 Event and Messaging Security · 17.5 Business Logic Abuse · 17.6 Worked
Example — Controlling Payment-Page Scripts

*Sources:* API Security in Action; Hacking APIs; The Tangled Web; OWASP Top 10:2025; OWASP API
Security Top 10 2023; OWASP ASVS 5.0; PCI DSS v4.0.1 (requirements 6.4.3 and 11.6.1).

### Chapter 18 — Operational Technology, Stores and IoT ⚠ SA 12.6

18.1 Cyber-Physical Systems in Retail · 18.2 Zones and Conduits · 18.3 Point-of-Sale and Payment
Terminals · 18.4 Device Lifecycle and Updates · 18.5 Safety and Security · 18.6 Worked Example —
Securing Warehouse Automation

*Sources:* IEC 62443 series; NIST SP 800-82 Rev. 3; PCI PTS POI and P2PE standards; ETSI EN 303
645.

### Chapter 19 — Third-Party and Ecosystem Security ⚠ SA 13.8, EA 15.2.5, EA 16

19.1 Third-Party Risk Architecture · 19.2 SaaS Security and Integrations · 19.3 Concentration and
Fourth-Party Risk · 19.4 Contracts, Audit Rights, Assurance Reports and Monitoring · 19.5 Mergers
and Acquisitions · 19.6 Worked Example — Day-1 Security for the Acquired Chain

*Sources:* NIST SP 800-161 Rev. 1; ISO/IEC 27036; AICPA Trust Services Criteria; DORA (Regulation
(EU) 2022/2554); NIS2 (Directive (EU) 2022/2555).

### Chapter 20 — Security Architecture for AI Systems ⚠ SA 19.5, SA 19.8, EA 22.3, SwA 25

20.1 The AI Threat Landscape · 20.2 Securing Models, Data and Retrieval · 20.3 Guardrails, Isolation
and Tool Use for Agents · 20.4 AI Security Frameworks and Regulation · 20.5 AI in the Security
Architecture Practice · 20.6 Worked Example — Securing the Customer Service Assistant → SSD 10, DIR 21

*Sources:* OWASP Top 10 for LLM Applications 2025; MITRE ATLAS; NIST AI 100-2; NIST AI 600-1;
ISO/IEC 42001:2023; EU AI Act (Regulation (EU) 2024/1689).

## Part V — Resilience, governance and assurance

### Chapter 21 — Cyber Resilience Architecture ⚠ EA 15.6, SA 12.4

21.1 Assume Breach and Blast Radius · 21.2 Cyber Recovery: Immutable Backups, Vaults and Clean
Rooms → DIR 15 · 21.3 Ransomware-Resilient Design · 21.4 Minimum Viable Company · 21.5 Testing
Resilience → DIR 20 · 21.6 Worked Example — A Cyber Recovery Vault for Important Business Services

*Sources:* NIST SP 800-160 Vol. 2 Rev. 1; NIST SP 800-184; ISO 22301:2019; Architecting for Scale
2nd ed.

### Chapter 22 — Security Governance, Compliance and Regulation ⚠ EA 6, EA 15.5, EA 18

22.1 Policy Architecture and Personnel Security · 22.2 The Regulatory Landscape → SSD 21.4, DIR 18 ·
22.3 Compliance as Code and Continuous Control Monitoring · 22.4 Exceptions and Risk Acceptance ·
22.5 Reporting to the Board · 22.6 Worked Example — One Evidence Model for NIS2, DORA-Style
Suppliers and PCI DSS

*Sources:* NIS2; DORA; Cyber Resilience Act (Regulation (EU) 2024/2847); GDPR; PCI DSS v4.0.1;
NIST OSCAL; Policy as Code (Ray).

### Chapter 23 — Measuring and Evolving Security Architecture ⚠ EA 21, SwA 23

23.1 Metrics, KPIs and Risk Indicators · 23.2 Maturity Assessment · 23.3 Security Roadmaps and
Investment · 23.4 Modernizing Legacy Security · 23.5 Emerging Directions · 23.6 Worked Example — A
Three-Year Security Architecture Roadmap

*Sources:* NIST SP 800-55 Vol. 1 and 2; NIST CSF 2.0 tiers; ISO/IEC 27004:2016; Measuring and
Managing Information Risk.

## Back matter and appendices

- Conclusions
- Appendix A — Worked Security Cases on the Reference Scenario (including the canonical security
  facts and the case index)
- Appendix B — Security Architecture Artifact Schemas: Security Architecture Document, Trust
  Boundary Model, Security Risk Record, Control Mapping, Security Exception, Key Management Plan
- Appendix C — Reference Models and Viewpoints
- Appendix D — Security Architecture Review Checklist, with the requirement-by-requirement coverage
  of SA Appendix F (requirement, unit, evidence)
- Appendix E — Security Pattern and Anti-Pattern Catalog
- Appendix F — Decision Catalog
- Appendix G — Standards, Frameworks and Regulations
- Appendix H — Glossary of Terms and Acronyms
- References

## Source gaps

The owner's library covers application and API security, identity protocols, zero trust,
cryptography, threat modelling and policy as code well. It has little on security frameworks,
quantitative risk, operational technology and AI security. The public standards listed per chapter
fill that gap; their editions are confirmed before each chapter cites them. Book titles outside the
owner's library are added to the References only after their edition is checked.
