← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →

<a id="sec_app_g"></a>

# Appendix G — Standards, Frameworks and Regulations

This appendix brings together, in one place, the security frameworks, standards, specifications and regulations used in the book. Each entry gives the issuer and the edition the book relies on, what the reference is for in security architecture work, and the chapters where it is discussed. The chapters explain how to apply each reference; this appendix is the index to them. Full bibliographic details are in the References.

**How to read the catalogue.** The entries are grouped by architecture topic, in the order of the parts of the book. *Frameworks* give a method or a structure for organizing work; *standards* are formal documents from a standards body or an industry council, usually with requirements an organization can conform to; *specifications* define protocols and formats that products implement; *knowledge bases* describe threats and techniques; *regulations* are binding law in the jurisdictions they cover. Products and vendor frameworks appear only as labelled examples.

**Editions.** Editions are those current in December 2026, when this edition of the handbook was written. Security standards are revised often, specifications are superseded and regulations are amended; check the current edition before relying on a specific clause, and record the edition used in the control framework, as the Document Control review cycle requires.

<a id="sec_g_1"></a>

## G.1 Security Architecture Frameworks and Management Systems

<a id="tbl-g-1"></a>



Table G.1: Security architecture frameworks and management systems

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| SABSA | The SABSA Institute; method described by Sherwood, Clark and Lynas (2005) | Deriving security from business attributes; two-way traceability from attributes to mechanisms | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a>, <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">3</a> |
| NIST Cybersecurity Framework | NIST, CSF 2.0 (2024) | Outcomes, profiles and tiers for reporting and target setting | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a>, <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">3</a>, <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a> |
| ISO/IEC 27001 | ISO/IEC, 2022 edition | Certifiable information security management system | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">3</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| ISO/IEC 27002 | ISO/IEC, 2022 edition | Control guidance and attributes for the control framework | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">3</a>, <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>, <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">7</a>, <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |
| CIS Critical Security Controls | Center for Internet Security, version 8.1 (2024) | Prioritized safeguards by implementation group | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">3</a> |
| NIST SP 800-53 and 800-53B | NIST, Revision 5 and control baselines (2020) | Control catalogue and baselines for requirement derivation | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a> |
| NIST SP 800-160 Volume 1 | NIST, Revision 1 (2022) | Systems security engineering and trustworthy secure design | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a> |
| OSCAL | NIST, current version | Controls, component definitions and assessment results as data | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |



<a id="sec_g_2"></a>

## G.2 Risk and Threat Knowledge

<a id="tbl-g-2"></a>



Table G.2: Risk and threat knowledge

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| ISO/IEC 27005 | ISO/IEC, 2022 edition | Information security risk management process | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a> |
| NIST SP 800-30 | NIST, Revision 1 (2012) | Conducting risk assessments | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a> |
| FAIR | FAIR Institute; model described by Freund and Jones (2014) | Quantitative risk analysis in loss and frequency ranges | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a>, <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a> |
| MITRE ATT&CK; | MITRE, current version | Adversary techniques for threat models, attack paths and coverage | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> |
| STRIDE and attack trees | Good practices described by Shostack (2014) | Threat elicitation at system and service scale | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a> |



<a id="sec_g_3"></a>

## G.3 Identity and Access

<a id="tbl-g-3"></a>



Table G.3: Identity and access references

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| NIST SP 800-63-4 | NIST, Digital Identity Guidelines (2025) | Identity, authenticator and federation assurance levels | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>, <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-partner-identity">8</a> |
| WebAuthn and FIDO2 | W3C Web Authentication Level 2 (2021); FIDO Alliance specifications | Phishing-resistant authentication and passkeys | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>, <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-partner-identity">8</a> |
| SAML 2.0 | OASIS | Federation with legacy and enterprise applications | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a> |
| OpenID Connect and OAuth 2.0 | OpenID Foundation; IETF | Federation, delegated authorization and token flows | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>, <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-partner-identity">8</a> |
| OAuth 2.0 Security Best Current Practice | IETF RFC 9700 (2025) | Secure use of OAuth flows | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a> |
| JWT Profile for OAuth 2.0 Access Tokens | IETF RFC 9068 (2021) | Structured access tokens and their validation | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a> |
| DPoP and mutual-TLS bound tokens | IETF RFC 9449 and RFC 8705 | Proof-of-possession for tokens | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>, <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a> |
| OAuth 2.0 Token Exchange | IETF RFC 8693 (2020) | Delegation and per-hop tokens in service chains | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>, <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a> |
| FAPI 2.0 | OpenID Foundation | High-assurance API security profile for payment and partner APIs | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a> |
| SCIM | IETF RFC 7643 and RFC 7644 | Automated provisioning and deprovisioning | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">7</a> |
| ABAC guidance | NIST SP 800-162 | Attribute-based access control design | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">7</a> |
| SPIFFE | Cloud Native Computing Foundation, current specification | Workload identity across platforms | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a> |
| ACME | IETF RFC 8555 (2019) | Automated certificate issuance and renewal | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a>, <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |



<a id="sec_g_4"></a>

## G.4 Zero Trust and Networks

<a id="tbl-g-4"></a>



Table G.4: Zero trust and network references

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| NIST SP 800-207 | NIST, Zero Trust Architecture (2020) | Logical components and deployment models of zero trust | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">10</a> |
| NIST SP 1800-35 | NIST National Cybersecurity Center of Excellence | Example zero trust implementations | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">10</a> |
| Zero Trust Maturity Model | CISA, version 2.0 (2023) | Pillars and maturity stages for zero trust programmes | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">10</a> |
| NIST SP 800-41 | NIST, Revision 1 (2009) | Firewall policy design | <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a> |
| DMARC and MTA-STS | IETF RFC 7489 and RFC 8461 | Email authentication and transport security | <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a> |
| OWASP Core Rule Set | OWASP, current version | Web application firewall rules | <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a> |



<a id="sec_g_5"></a>

## G.5 Cloud and Platforms

<a id="tbl-g-5"></a>



Table G.5: Cloud and platform references

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| Cloud Controls Matrix | Cloud Security Alliance, version 4 (2021) | Cloud control framework and provider assessment | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>, <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a> |
| CSA Security Guidance | Cloud Security Alliance, version 5 (2024) | Cloud security domains | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a> |
| ISO/IEC 27017 and 27018 | ISO/IEC, 2015 and 2019 editions | Cloud security controls and protection of personal data in public clouds | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a> |
| CIS Benchmarks | Center for Internet Security, current versions | Secure configuration of operating systems, clouds and platforms | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">3</a>, <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |
| Kubernetes Hardening Guide | NSA and CISA, version 1.2 | Cluster hardening | <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |
| NIST SP 800-190 | NIST, Application Container Security Guide (2017) | Container and orchestrator security | <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |



<a id="sec_g_6"></a>

## G.6 Data, Cryptography and Privacy

<a id="tbl-g-6"></a>



Table G.6: Data, cryptography and privacy references

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| FIPS 140-3 | NIST (2019) | Validated cryptographic modules | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |
| FIPS 203, 204 and 205 | NIST (2024) | Post-quantum key encapsulation and signatures: ML-KEM, ML-DSA, SLH-DSA | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |
| NIST IR 8547 | NIST, final (2026) | Timeline for deprecating and disallowing quantum-vulnerable algorithms | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |
| NIST SP 800-57 Part 1 | NIST, Revision 5 (2020) | Key management, key types and cryptoperiods | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |
| NIST SP 800-131A | NIST, Revision 2 (2019) | Transitions of algorithms and key lengths | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |
| NIST SP 800-38G | NIST | Format-preserving encryption | <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a> |
| CA/Browser Forum Baseline Requirements | CA/Browser Forum, current version | Public TLS certificates and their shrinking lifetimes | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a>, <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |
| NIST SP 800-88 | NIST, Revision 2 (2025) | Media sanitization | <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a>, <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| ISO/IEC 27701 | ISO/IEC, 2025 edition | Privacy information management system | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| ISO/IEC 31700-1 | ISO/IEC, 2023 edition | Privacy by design for consumer goods and services | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| NIST Privacy Framework | NIST | Privacy risk management outcomes | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| LINDDUN | DistriNet, KU Leuven, current version | Privacy threat modelling | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| ENISA pseudonymisation guidance | ENISA (2019) | Pseudonymization techniques | <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a> |



<a id="sec_g_7"></a>

## G.7 Applications and APIs

<a id="tbl-g-7"></a>



Table G.7: Application and API references

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| OWASP ASVS | OWASP, version 5.0 (2025) | Verification levels and application security requirements | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>, <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a> |
| OWASP Top 10 | OWASP, 2025 edition | Most critical web application risks | <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a> |
| OWASP API Security Top 10 | OWASP, 2023 edition | API-specific risks such as broken object-level authorization | <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a> |
| OWASP Automated Threats to Web Applications | OWASP, current version | Bot and abuse taxonomy | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-partner-identity">8</a>, <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a> |



<a id="sec_g_8"></a>

## G.8 Operational Technology, Stores and Payments

<a id="tbl-g-8"></a>



Table G.8: Operational technology, store and payment references

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| IEC 62443 | IEC, series, current parts | Zones, conduits and security levels for industrial automation | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a> |
| NIST SP 800-82 | NIST, Revision 3 (2023) | Operational technology security | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a> |
| ETSI EN 303 645 | ETSI | Baseline security for consumer IoT devices, used in procurement | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a> |
| PCI DSS | PCI SSC, version 4.0.1 (2024) | Cardholder data protection and scope | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>, <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a>, <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a>, <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a>, <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a> |
| PCI P2PE | PCI SSC, current version | Point-to-point encryption for store payments | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a> |
| PCI PTS POI | PCI SSC, current version | Security requirements for payment terminals | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a> |
| PCI MPoC | PCI SSC, current version | Payments on commercial off-the-shelf mobile devices | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a> |
| PCI DSS Tokenization Guidelines | PCI SSC (2011) | Tokenization and scope reduction | <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a> |



<a id="sec_g_9"></a>

## G.9 Third Parties and AI

<a id="tbl-g-9"></a>



Table G.9: Third-party and AI references

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| NIST SP 800-161 | NIST, Revision 1 | Cybersecurity supply chain risk management | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a> |
| ISO/IEC 27036 | ISO/IEC, series | Information security in supplier relationships | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a> |
| AICPA Trust Services Criteria | AICPA, 2017 with revised points of focus | Basis of SOC 2 reports used as supplier assurance | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a> |
| ISO/IEC 42001 | ISO/IEC, 2023 edition | AI management system | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| NIST AI RMF | NIST AI 100-1 (2023) and Generative AI Profile | AI risk management | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| NIST AI 100-2 | NIST, E2025 edition | Taxonomy of adversarial machine learning attacks | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| OWASP Top 10 for LLM Applications | OWASP, 2026 edition | Risks of applications built on large language models | <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a>, <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| OWASP Top 10 for Agentic Applications | OWASP, 2026 edition (December 2025) | Risks of AI agents that plan, use tools and keep memory | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>, <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| OWASP Agentic Skills Top 10 | OWASP, version 1.0, draft under review (2026) | Risks of skills and other agent extensions | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| Careful Adoption of Agentic AI Services | Cyber security agencies of five countries, May 2026, updated December 2026 | Guidance on harness, privileges, approvals and providers of agents | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| ISO/IEC 42005 | ISO/IEC, 2025 edition | AI system impact assessment | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a>, <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| ETSI EN 304 223 | ETSI, V2.1.1 (2025) | Baseline cyber security requirements for AI models and systems | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a>, <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| NIST IR 8596 (Cyber AI Profile) | NIST, preliminary draft (2025) | CSF 2.0 outcomes for securing AI, AI-enabled defence and AI-enabled attacks | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| MITRE ATLAS | MITRE, current version | Adversary techniques against AI systems | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |



<a id="sec_g_10"></a>

## G.10 Resilience and Measurement

<a id="tbl-g-10"></a>



Table G.10: Resilience and measurement references

| Reference | Issuer and edition | Use in security architecture | See |
|:---|:---|:---|:---|
| ISO 22301 | ISO, 2019 edition | Business continuity management | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> |
| NIST SP 800-184 | NIST (2016) | Cybersecurity event recovery | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> |
| NIST SP 800-160 Volume 2 | NIST, Revision 1 (2021) | Cyber-resilient systems engineering | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> |
| NIST SP 800-55 | NIST, Volumes 1 and 2 | Selecting measures and building a measurement programme | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a> |
| ISO/IEC 27004 | ISO/IEC, 2016 edition | Monitoring, measurement, analysis and evaluation of the ISMS | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a> |



<a id="sec_g_11"></a>

## G.11 Regulations

<a id="tbl-g-11"></a>



Table G.11: Regulations

| Regulation | Reference | Use in security architecture | See |
|:---|:---|:---|:---|
| General Data Protection Regulation | Regulation (EU) 2016/679 | Lawful processing, data subject rights, transfers and security of processing | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-partner-identity">8</a>, <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| NIS2 Directive | Directive (EU) 2022/2555 | Cybersecurity risk management and incident reporting for essential and important entities | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>, <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| Digital Operational Resilience Act | Regulation (EU) 2022/2554 | ICT risk and third-party register practices, used as a model outside finance | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| Cyber Resilience Act | Regulation (EU) 2024/2847 | Security requirements for products with digital elements; reporting from September 2026, full application from December 2027 | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| Artificial Intelligence Act | Regulation (EU) 2024/1689, as amended in 2026 | Obligations for high-risk AI systems and transparency; Annex III obligations from 2 December 2027 | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| Data Act | Regulation (EU) 2023/2854 | Switching between cloud providers and data access | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a> |



<a id="sec_g_12"></a>

## G.12 Keeping the Catalogue Current

An organization should maintain its own version of this catalogue in the common control framework, with one entry per reference that its controls, standards or contracts rely on. Record for each entry the edition adopted, the owner who watches for new editions, the controls and standards that depend on it, and the date of the last review (<a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_3_5">Section 5.3.5</a>). When a new edition or an amendment is published, the owner assesses the impact once against the control framework and raises changes to the dependent standards and mappings, rather than letting each project discover it (<a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape">Section 22.2</a>). Retire an entry when no control or contract depends on it any longer.

Security references for one solution are listed in the *Solutions Architecture Handbook*’s <a href="#sec_app_g">Appendix G</a>, and software-level standards and guidelines in the *Software Architecture Handbook*’s <a href="#sec_app_g">Appendix G</a>. The enterprise frameworks with which security works, such as TOGAF and COBIT, are catalogued in the *Enterprise Architecture Handbook*’s <a href="#sec_app_g">Appendix G</a>.

---

← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →
