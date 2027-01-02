← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms and Acronyms

The glossary is **<a href="#tbl-h-1">Table H.1</a>**. Terms are listed alphabetically; the last column points to the section that defines or discusses each term. Terms that belong to the enterprise, solution or system level, such as capability, value stream, solution building block or bounded context, are defined in the glossaries of the *Enterprise Architecture Handbook* (<a href="#sec_app_h">Appendix H</a>), the *Solutions Architecture Handbook* (Appendix K) and the *Software Architecture Handbook*. Terms of secure delivery and security operations are defined in the sibling security books.

Where a framework, standard or protocol is named, the definition gives its role in this book, not a full summary; the edition used is listed in <a href="appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> and the References.

<!-- library:glossary terms -->

<a id="tbl-h-1"></a>



Table H.1: Glossary of terms and acronyms

| Term | Meaning | Defined in |
|:---|:---|:---|
| AAL | Authenticator assurance level: the NIST SP 800-63 measure of confidence that the person authenticating controls the authenticator, from AAL1 to AAL3. | <a href="../chapters/ch06-identity-architecture.md#sec_6_2_2">6.2.2</a> |
| ABAC | Attribute-based access control: authorization decided by policies over attributes of the subject, resource, action and context. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_1_2">7.1.2</a> |
| Abuse case | A description of how a feature can be misused for gain or harm, used to design limits and invariants. | <a href="../chapters/ch17-application-and-api-security.md#sec_17_5_2">17.5.2</a> |
| Account takeover (ATO) | The use of a customer’s or employee’s account by an attacker, usually after credential stuffing, phishing or recovery abuse. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec_8_2_1">8.2.1</a> |
| ACME | Automatic Certificate Management Environment: the protocol for automated issuance and renewal of certificates. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_4_3">9.4.3</a> |
| Admission control | Policy evaluated when a workload is deployed to a cluster, rejecting images or configurations that break the standard. | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_2_3">13.2.3</a> |
| Agent goal hijack | Redirecting an AI agent’s objective, usually through injected content, so that it pursues an attacker’s goal with its own tools. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_4_1">20.4.1</a> |
| Agentic browser | A browser in which an AI agent reads pages and acts for the user. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_6">20.3.6</a> |
| AI platform | A shared platform that provides a model gateway, approved models, evaluation and curated retrieval to teams building AI features. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_2_1">20.2.1</a> |
| Assume breach | A design stance that asks what an attacker who controls a component can reach next, and limits it. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_1_1">21.1.1</a> |
| Attack path | A sequence of identities, permissions, hosts and weaknesses that leads an attacker from an entry point to a crown jewel. | <a href="../chapters/ch04-security-risk-engineering.md#sec_4_4_2">4.4.2</a> |
| Attack surface management | Continuous discovery and assessment of an organization’s internet-facing assets and exposures. | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec_19_4_4">19.4.4</a> |
| Attestation | Evidence, produced by hardware or a platform, that a workload or device is what it claims to be and runs in a known state. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_2_2">9.2.2</a>, <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_4_2">13.4.2</a> |
| Back end for front end (BFF) | A server-side component that holds tokens on behalf of a browser application, which keeps only a secure session cookie. | <a href="../chapters/ch06-identity-architecture.md#sec_6_4_5">6.4.5</a> |
| Blast radius | The set of systems, data and identities affected when one component or credential is compromised. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_1_2">21.1.2</a> |
| BOLA | Broken object-level authorization: an API returns or changes objects the caller is not entitled to, because it checks only the token’s scope. | <a href="../chapters/ch17-application-and-api-security.md#sec_17_2_3">17.2.3</a> |
| Break-glass access | Emergency access used when normal privileged access fails, with sealed credentials, a two-person rule and alerting. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_4_5">7.4.5</a> |
| Business attribute | A property the business needs from a service, such as available, accurate or auditable, used as a security objective in SABSA. | <a href="../chapters/ch01-security-architecture-foundations.md#sec_1_3_5">1.3.5</a>, <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec_3_1_2">3.1.2</a> |
| CASB | Cloud access security broker: a service that discovers and controls the use of cloud applications, now usually part of a security service edge. | <a href="../chapters/ch10-zero-trust-architecture.md#sec_10_4_2">10.4.2</a> |
| Cell | An independent partition of a system or estate, so that a failure or compromise affects only part of it. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_1_3">21.1.3</a> |
| CIAM | Customer identity and access management: the platform for customer registration, sign-in, consent and account recovery. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-identity-architecture">8.1</a> |
| Clean room (data) | An environment in which parties analyse combined data under agreed rules without seeing each other’s records. | <a href="../chapters/ch14-data-security-architecture.md#sec_14_5_5">14.5.5</a> |
| Clean room (recovery) | An isolated recovery environment in which systems are rebuilt and checked before they return to production. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_2_4">21.2.4</a> |
| ClickFix | A lure that asks a user to paste and run a command to fix a fake error or pass a fake check, so that the user runs the attacker’s code. | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_5_1">13.5.1</a> |
| CNAPP | Cloud-native application protection platform: a combination of posture management, workload protection and entitlement analysis for cloud estates. | <a href="../chapters/ch12-cloud-security-architecture.md#sec_12_4_4">12.4.4</a> |
| Common control framework | One set of controls, held as data, mapped to every obligation the organization must meet. | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_3_2">5.3.2</a> |
| Compensating control | A control that reduces the risk of a requirement that cannot be met as written. | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_2_5">5.2.5</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_4_2">22.4.2</a> |
| Conduit | In IEC 62443, the defined communication path between two zones, with its own security requirements. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_2_1">18.2.1</a> |
| Confidential computing | Processing data inside hardware-based trusted execution environments that protect it from the host. | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_4_1">13.4.1</a> |
| Consent phishing | Tricking a user into granting a malicious application access through a genuine consent screen. | <a href="../chapters/ch06-identity-architecture.md#sec_6_5_2">6.5.2</a> |
| Continuous control monitoring | Automated, frequent testing of controls against their full population, replacing periodic sampling where possible. | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_4_3">5.4.3</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_3_3">22.3.3</a> |
| Control | A safeguard with a testable statement that treats one or more risks. | <a href="../chapters/ch01-security-architecture-foundations.md#sec_1_4_4">1.4.4</a> |
| Crown jewel | An asset whose compromise would cause the greatest harm to the organization. | <a href="../chapters/ch04-security-risk-engineering.md#sec_4_4_1">4.4.1</a> |
| Crypto-agility | The ability to replace algorithms, parameters and keys without redesigning systems. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_1_4">15.1.4</a> |
| Crypto-shredding | Making data unreadable by destroying the keys that encrypt it, used for deletion in streams and backups. | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec_16_4_2">16.4.2</a> |
| Cryptographic inventory | The record of where algorithms, keys, certificates and libraries are used, with owners and expiry. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_1_1">15.1.1</a> |
| CSP | Content security policy: a browser mechanism that restricts which scripts, frames and connections a page may use. | <a href="../chapters/ch17-application-and-api-security.md#sec_17_3_2">17.3.2</a> |
| CSPM | Cloud security posture management: continuous checking of cloud configurations against policies. | <a href="../chapters/ch12-cloud-security-architecture.md#sec_12_4_1">12.4.1</a> |
| Data loss prevention (DLP) | Controls that detect and block the movement of sensitive data to unapproved destinations. | <a href="../chapters/ch14-data-security-architecture.md#sec_14_2_3">14.2.3</a> |
| Data security posture management | Discovery and classification of data stores and their exposure across clouds and SaaS. | <a href="../chapters/ch14-data-security-architecture.md#sec_14_1_3">14.1.3</a> |
| Defence in depth | Independent layers of controls, so that the failure of one does not expose the asset. | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_2_3">5.2.3</a> |
| Differential privacy | A mathematical guarantee that limits what can be learned about any individual from published statistics. | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec_16_2_2">16.2.2</a> |
| DPIA | Data protection impact assessment: the GDPR assessment required before processing likely to result in high risk. | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec_16_1_4">16.1.4</a> |
| DPoP | Demonstrating proof of possession: an OAuth mechanism that binds tokens to a key held by the client. | <a href="../chapters/ch06-identity-architecture.md#sec_6_4_4">6.4.4</a> |
| Enclave gateway | A policy enforcement point at a site, such as a store, that controls access to local systems and caches policy for offline operation. | <a href="../chapters/ch10-zero-trust-architecture.md#sec_10_1_3">10.1.3</a>, <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-worked-example">10.6</a> |
| Envelope encryption | Encrypting data with data keys that are themselves encrypted by key-encryption keys held in a key management service. | <a href="../chapters/ch14-data-security-architecture.md#sec_14_3_2">14.3.2</a> |
| European Digital Identity Wallet | An application provided under the revised eIDAS Regulation in which a person holds and presents identity credentials with selective disclosure. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec_8_5_6">8.5.6</a> |
| Exception | An approved, time-limited departure from a standard or control, with compensating controls. | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_4_1">22.4.1</a> |
| FAIR | Factor Analysis of Information Risk: a model for quantifying risk as the frequency and magnitude of loss. | <a href="../chapters/ch04-security-risk-engineering.md#sec_4_2_2">4.2.2</a> |
| FAPI 2.0 | A high-assurance security profile of OAuth and OpenID Connect, originally for financial APIs. | <a href="../chapters/ch06-identity-architecture.md#sec_6_3_5">6.3.5</a> |
| Federation | Trust between identity providers and applications so that users authenticate once and present assertions or tokens elsewhere. | <a href="../chapters/ch06-identity-architecture.md#sec-federation-architecture">6.3</a> |
| Guardrail | A preventive or detective control built into a platform, such as an organization policy in a landing zone. | <a href="../chapters/ch12-cloud-security-architecture.md#sec_12_2_2">12.2.2</a> |
| Harness | The software around a model that builds the context, calls tools, keeps memory and enforces permissions. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_7">20.3.7</a> |
| Harvest now, decrypt later | Recording encrypted traffic today to decrypt it once quantum computers can break current public-key cryptography. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_4_1">15.4.1</a> |
| HSM | Hardware security module: a tamper-resistant device that generates, stores and uses keys. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_2_2">15.2.2</a> |
| Hybrid key exchange | A key exchange that combines a classical and a post-quantum algorithm, secure if either holds. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_4_3">15.4.3</a> |
| IAL | Identity assurance level: the NIST SP 800-63 measure of confidence in identity proofing. | <a href="../chapters/ch06-identity-architecture.md#sec_6_2_2">6.2.2</a> |
| Identity provider (IdP) | The service that authenticates users and issues assertions or tokens to applications. | <a href="../chapters/ch06-identity-architecture.md#sec_6_1_2">6.1.2</a> |
| IGA | Identity governance and administration: joiner, mover and leaver processes, access requests, reviews and separation of duties. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-identity-governance">7.3</a> |
| Immutable backup | A backup that cannot be changed or deleted before its retention ends, even by administrators. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_2_2">21.2.2</a> |
| Impact tolerance | The maximum tolerable disruption to an important business service, expressed as time or volume. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_4_5">21.4.5</a> |
| Important business service | A service whose disruption would cause intolerable harm to customers, the market or the organization. | <a href="../chapters/ch01-security-architecture-foundations.md#sec-foundations-worked-example">1.6</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company">21.4</a> |
| Key risk indicator (KRI) | A measure that signals a change in the level of a risk, reported to executives and the board. | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec_23_1_2">23.1.2</a> |
| Landing zone | The pre-configured cloud foundation of accounts, networks, identity, logging and guardrails into which workloads are deployed. | <a href="../chapters/ch12-cloud-security-architecture.md#sec-secure-landing-zones">12.2</a> |
| Least privilege | Granting each identity only the permissions needed for its task, for only as long as needed. | <a href="../chapters/ch01-security-architecture-foundations.md#sec_1_1_5">1.1.5</a>, <a href="../chapters/ch12-cloud-security-architecture.md#sec_12_3_2">12.3.2</a> |
| LINDDUN | A privacy threat modelling method covering linking, identifying, non-repudiation, detecting, data disclosure, unawareness and non-compliance. | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec_16_1_2">16.1.2</a> |
| Mandate (agent payment) | A signed statement of what an agent may buy for a customer, with limits and an expiry date. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec_8_2_6">8.2.6</a> |
| Microsegmentation | Fine-grained segmentation that controls traffic between individual workloads rather than between networks. | <a href="../chapters/ch11-network-security-architecture.md#sec_11_1_3">11.1.3</a> |
| Minimum viable company | The smallest set of services, data and people the organization needs to keep operating after a severe attack. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_4_1">21.4.1</a> |
| ML-KEM, ML-DSA, SLH-DSA | The post-quantum key encapsulation and signature algorithms standardized in FIPS 203, 204 and 205. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_4_2">15.4.2</a> |
| Model extraction | Reconstructing the abilities or decision rules of a model from its answers, often by training another model on them. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_1_6">20.1.6</a> |
| Model gateway | A component through which all calls to AI models pass, applying authentication, guardrails, logging and quotas. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_2_1">20.2.1</a> |
| mTLS | Mutual TLS: TLS in which both client and server authenticate with certificates. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_4_4">9.4.4</a> |
| NAC | Network access control: admission of devices to a network segment based on their identity and posture. | <a href="../chapters/ch11-network-security-architecture.md#sec-network-worked-example">11.6</a> |
| Non-human identity (NHI) | An identity used by software rather than a person: service accounts, workload identities, API keys, certificates and agents. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_1_1">9.1.1</a> |
| OSCAL | Open Security Controls Assessment Language: NIST formats for control catalogues, component definitions and assessment results. | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_3_1">22.3.1</a> |
| OT | Operational technology: systems that monitor and control physical processes, such as warehouse automation and building management. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_1_2">18.1.2</a> |
| P2PE | Point-to-point encryption: card data encrypted in a validated terminal and decrypted only by the payment provider. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_3_2">18.3.2</a> |
| PAM | Privileged access management: vaulting, brokering, just-in-time elevation and session control for privileged accounts. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_4_3">7.4.3</a> |
| Passkey | A FIDO credential that replaces passwords with a key pair bound to a site, synced or bound to a device. | <a href="../chapters/ch06-identity-architecture.md#sec_6_2_3">6.2.3</a> |
| Patch wave | A period in which many urgent updates arrive at once. | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_1_6">13.1.6</a> |
| Paved road | A supported, secure-by-default way to build or run something, offered as a platform or template. | <a href="../chapters/ch02-security-architecture-practice.md#sec_2_3_3">2.3.3</a>, <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_5_4">5.5.4</a> |
| PAW | Privileged access workstation: a dedicated, hardened device used only for administration. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_4_2">7.4.2</a> |
| PDP and PEP | Policy decision point and policy enforcement point: the components that decide and enforce access. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_2_1">7.2.1</a>, <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-logical-components">10.1</a> |
| Phishing-resistant authentication | Authentication that cannot be relayed by a fake site, such as passkeys or certificate-based methods. | <a href="../chapters/ch06-identity-architecture.md#sec_6_2_3">6.2.3</a> |
| PKI | Public key infrastructure: the hierarchy of certificate authorities, policies and services that issue and revoke certificates. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-pki-design">15.3</a> |
| Policy as code | Policies expressed in a machine-readable language, versioned, tested and enforced automatically. | <a href="../chapters/ch10-zero-trust-architecture.md#sec_10_1_5">10.1.5</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_3_2">22.3.2</a> |
| Post-quantum cryptography (PQC) | Public-key algorithms believed secure against quantum computers. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-post-quantum-migration">15.4</a> |
| Memory poisoning | Planting false or malicious content in an AI agent’s stored memory or context so that it shapes later actions. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_4_1">20.4.1</a> |
| Prompt injection | Instructions placed in input or retrieved content that cause an AI model to act against its intended use. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_1_2">20.1.2</a> |
| Protect surface | In zero trust, a small set of critical data, applications, assets and services around which controls are designed first. | <a href="../chapters/ch10-zero-trust-architecture.md#sec_10_5_1">10.5.1</a> |
| Pseudonymization | Replacing identifiers with pseudonyms so that data cannot be attributed to a person without separately held information. | <a href="../chapters/ch14-data-security-architecture.md#sec_14_4_3">14.4.3</a> |
| Purple team | A joint exercise in which attackers and defenders work together to test and improve detection and controls. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_5_3">21.5.3</a> |
| ReBAC | Relationship-based access control: authorization decided by relationships between subjects and objects. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_1_3">7.1.3</a> |
| Recovery vault | An isolated environment, with its own identity, that holds immutable copies of the data and configuration needed for recovery. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_2_3">21.2.3</a> |
| Reference security architecture | A reusable design for a recurring type of system, with threats, controls and patterns. | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec_3_5_1">3.5.1</a> |
| Residual risk | The risk that remains after treatment, compared with appetite and accepted by an authorized owner. | <a href="../chapters/ch04-security-risk-engineering.md#sec_4_5_3">4.5.3</a> |
| RAG | Supplying an AI model with documents retrieved at query time, which makes retrieval a security boundary. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_2_4">20.2.4</a> |
| Risk appetite | The amount and type of risk an organization is willing to take, expressed in terms that guide design. | <a href="../chapters/ch04-security-risk-engineering.md#sec_4_1_4">4.1.4</a> |
| SABSA | A business-driven method for security architecture that derives controls from business attributes across layers. | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-sabsa-in-depth">3.1</a> |
| SASE | Secure access service edge: networking and security services delivered together from the cloud. | <a href="../chapters/ch10-zero-trust-architecture.md#sec_10_4_3">10.4.3</a> |
| SBOM | Software bill of materials: an inventory of the components in a software product. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_4_1">18.4.1</a> |
| SCIM | System for Cross-domain Identity Management: the standard API for provisioning and deprovisioning accounts. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_3_5">7.3.5</a> |
| Secrets manager | A service that stores, issues and rotates secrets, ideally as short-lived dynamic credentials. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_3_2">9.3.2</a> |
| Security architecture | The design of the controls an organization relies on: which risks they treat, where they sit, how they depend on each other and how they are assured. | <a href="../chapters/ch01-security-architecture-foundations.md#sec_1_1_1">1.1.1</a> |
| Security champion | A member of a delivery team who spends part of their time on security and is the first point of contact for the practice. | <a href="../chapters/ch02-security-architecture-practice.md#sec_2_2_3">2.2.3</a> |
| Security debt | Known gaps between the security architecture as built and the target, recorded with risk, interest and a repayment plan. | <a href="../chapters/ch02-security-architecture-practice.md#sec_2_5_1">2.5.1</a> |
| Security level (SL) | In IEC 62443, the target strength of protection of a zone or conduit against attackers of increasing capability. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_2_2">18.2.2</a> |
| Security service | A reusable security capability, such as identity and access or key management, provided to many systems. | <a href="../chapters/ch01-security-architecture-foundations.md#sec_1_4_4">1.4.4</a> |
| Separation of duties | Dividing tasks so that no single identity can complete a sensitive action alone. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_3_4">7.3.4</a> |
| Service mesh | An infrastructure layer that handles service-to-service traffic, typically with mutual TLS and authorization. | <a href="../chapters/ch11-network-security-architecture.md#sec_11_2_3">11.2.3</a> |
| Shadow SaaS | SaaS adopted without review, often discovered through network or identity logs. | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec_19_2_1">19.2.1</a> |
| Shared responsibility model | The division of security responsibilities between a cloud or SaaS provider and its customer. | <a href="../chapters/ch12-cloud-security-architecture.md#sec_12_1_1">12.1.1</a> |
| Skill | A package of instructions, often with scripts, that an agent loads for a task. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_7">20.3.7</a> |
| SPIFFE | Secure Production Identity Framework for Everyone: a standard for workload identities across platforms. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_2_4">9.2.4</a> |
| SSE | Security service edge: cloud-delivered secure web gateway, CASB and zero trust network access. | <a href="../chapters/ch10-zero-trust-architecture.md#sec_10_4_2">10.4.2</a> |
| SSPM | SaaS security posture management: continuous checking of SaaS configurations and integrations. | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec_19_2_2">19.2.2</a> |
| Statement of applicability | The ISO/IEC 27001 document that lists the Annex A controls, whether they apply and why. | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec_3_3_2">3.3.2</a> |
| Step-up authentication | Requiring stronger or fresher authentication for a risky action. | <a href="../chapters/ch06-identity-architecture.md#sec_6_2_4">6.2.4</a> |
| Threat model | A structured analysis of what can go wrong with a system and what the design does about it. | <a href="../chapters/ch04-security-risk-engineering.md#sec-threat-modelling-scale">4.3</a> |
| Tiering (privilege) | Separating administrative identities and devices by the control planes they manage, so that lower tiers cannot reach higher ones. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_4_1">7.4.1</a> |
| Token exchange | An OAuth flow in which a service exchanges a token for another restricted to a new audience or delegation. | <a href="../chapters/ch06-identity-architecture.md#sec_6_3_4">6.3.4</a> |
| Tokenization | Replacing a sensitive value with a token that has no exploitable meaning, with a controlled service to recover the value. | <a href="../chapters/ch14-data-security-architecture.md#sec_14_4_1">14.4.1</a> |
| Tool gateway | A component that mediates an AI agent’s use of tools, applying policy and delegated credentials. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_2">20.3.2</a> |
| Trust boundary | A point at which data or control passes between parties or components with different levels of trust. | <a href="../chapters/ch04-security-risk-engineering.md#sec_4_3_1">4.3.1</a>, <a href="../chapters/ch11-network-security-architecture.md#sec-segmentation">11.1</a> |
| WAAP | Web application and API protection: edge services that combine web application firewall, API protection, bot management and DDoS protection. | <a href="../chapters/ch11-network-security-architecture.md#sec_11_3_2">11.3.2</a> |
| Workload identity | An identity issued by a platform to a running workload, used instead of static secrets. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_2_1">9.2.1</a> |
| Zero trust architecture | An architecture in which no request is trusted because of its network location; each is decided on identity, device and context. | <a href="../chapters/ch10-zero-trust-architecture.md#sec_10_1_1">10.1.1</a> |
| Zone | A group of systems with similar risk, function and trust, separated from others by enforcement points. | <a href="../chapters/ch11-network-security-architecture.md#sec_11_1_1">11.1.1</a>, <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_2_1">18.2.1</a> |
| ZTNA | Zero trust network access: access to individual applications based on identity and device, without network-level access. | <a href="../chapters/ch10-zero-trust-architecture.md#sec_10_4_1">10.4.1</a> |



<!-- /library -->

---

← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
