← [Appendix E — Security Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalogue lists the recurring security architecture decisions from the Decision & Trade-off callouts of each chapter, with the options the chapter compares. It is meant as a starting point for a decision record: find the decision, read the options and the conditions in the section listed, and record the choice with its context, consequences and review date. The section each entry points to gives the conditions for choosing each option and its consequences.

**Using the catalogue.** Most security architecture decisions recur: where to place the practice, which authentication method to require for a population, how to deploy a policy engine, which key model to use for a data store, how far to isolate a recovery environment. Treating them as recurring decisions with known options shortens debates and makes the choice explicit. Where the organization has already decided, record the decision once, with its scope and review date, and cite it in security briefs instead of reopening it (<a href="../chapters/ch02-security-architecture-practice.md#sec_2_4_4">Section 2.4.4</a>). The worked example of each chapter (<a href="appendix-a-worked-security-cases.md#tbl-a-3">Table A.3</a>) shows one of these decisions taken for the reference retailer, with the alternatives considered and what went wrong. Enterprise-level decisions are catalogued in the *Enterprise Architecture Handbook*’s <a href="#sec_app_f">Appendix F</a> and solution-level decisions in the *Solutions Architecture Handbook*’s Appendix J.

<a id="sec_f_1"></a>

## F.1 Chapter 1: Security Architecture Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where to place the security architecture function. | Inside the architecture practice; Inside the security function; Dual reporting | <a href="../chapters/ch01-security-architecture-foundations.md#sec-what-security-architecture-is">1.1</a> |
| Choose how to staff security architecture across levels. | Central security architects for all levels; Enterprise security architects plus security champions in teams; Security architects embedded per domain | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-three-levels">1.2</a> |
| Choose how to express security objectives for a service. | CIA ratings per system; Business attributes profile per service; Requirements from a verification standard | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-objectives">1.3</a> |
| Choose the starting point of security analysis. | Asset-driven; Threat-driven; Control-driven (gap against a framework) | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-vocabulary">1.4</a> |
| Choose how security architecture engages with delivery. | Stage gates with formal reviews; Continuous engagement with guardrails; Risk-tiered mix | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-lifecycle">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: The Security Architecture Practice

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to fund the security architecture practice. | Central budget; Allocation to portfolios or value streams; Central core plus funded embedded architects | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-practice-mandate">2.1</a> |
| Choose the federation model for security architecture. | Central team; Domain architects plus champions; Embedded in product organizations | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-practice-roles">2.2</a> |
| Choose the default engagement for a mid-risk initiative. | Full review by an architect; Threat model plus asynchronous decision review; Paved-road checklist only | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-practice-engagement">2.3</a> |
| Choose how security design decisions are governed. | Separate security design authority; Combined architecture and security authority; Delegated decisions with sampling | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-design-authority">2.4</a> |
| Choose how to fund security debt reduction. | Reserved capacity in every team; Dedicated remediation programme; Paydown inside modernization projects | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-architecture-debt">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Security Frameworks and Reference Architectures

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how widely to apply SABSA traceability. | Full traceability for the whole estate; Full for important services, standards for the rest; Attribute profiles only, no traces | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-sabsa-in-depth">3.1</a> |
| Choose the scope of CSF profiles. | One enterprise-wide profile; Profile per business unit; Profile per important business service plus a shared profile | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-nist-csf">3.2</a> |
| Choose the initial ISMS scope. | Whole organization; Customer-facing services and their platforms; One site or data centre | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-iso-27001">3.3</a> |
| Choose the hardening baseline approach. | Adopt public benchmarks with a deviation register; Write internal hardening standards; Use vendor defaults with selected hardening | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-cis-controls">3.4</a> |
| Choose the depth of internal reference architectures. | Logical reference only; Logical reference plus paved-road templates; Adopt public or vendor references as-is | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-reference-security-architectures">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Security Risk Engineering

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the primary risk identification approach. | Asset-based; Event-based (scenarios); Scenarios supported by asset-based analysis on the path | <a href="../chapters/ch04-security-risk-engineering.md#sec-risk-based-architecture">4.1</a> |
| Choose where to apply quantitative risk analysis. | Qualitative everywhere; Quantitative for top scenarios and large decisions; Quantitative everywhere | <a href="../chapters/ch04-security-risk-engineering.md#sec-quantifying-cyber-risk">4.2</a> |
| Choose who owns estate-level threat modelling. | Central security architecture; Teams own service models, practice owns composition; Red team or offensive security | <a href="../chapters/ch04-security-risk-engineering.md#sec-threat-modelling-scale">4.3</a> |
| Choose how to analyse attack paths. | Manual analysis in workshops; Automated graph analysis of identities and exposure; Testing only (red and purple teams) | <a href="../chapters/ch04-security-risk-engineering.md#sec-attack-paths">4.4</a> |
| Choose how to handle a high residual risk whose structural fix takes years. | Accept until the fix is delivered; Interim compensating controls plus structural fix; Avoid by suspending the activity | <a href="../chapters/ch04-security-risk-engineering.md#sec-risk-treatment">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Security Requirements and Control Design

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how security requirements reach delivery teams. | Requirements document per project; Baseline plus backlog items and pipeline checks; Platform-inherited only | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-risks-to-requirements">5.1</a> |
| Choose where to place a control that many systems need. | In each application; In a shared platform or gateway; Both, platform plus application check | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-control-types-layers">5.2</a> |
| Choose how to store and manage the common control framework. | Spreadsheets; Governance, risk and compliance platform; Structured data in a repository (framework as code) | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-control-catalogues">5.3</a> |
| Choose how to assure a critical shared control. | Owner self-assessment with evidence; Continuous monitoring plus periodic independent testing; External certification or attestation | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-control-effectiveness">5.4</a> |
| Choose the form in which to provide a security pattern. | Documented pattern only; Paved road implementation; Mandatory platform control | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-patterns">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Identity Architecture

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the target workforce identity topology. | One cloud identity provider, legacy directory contained; On-premises directory as primary, federated to the cloud; Broker over several providers | <a href="../chapters/ch06-identity-architecture.md#sec-identity-fabric">6.1</a> |
| Choose the passkey type for a population. | Synced passkeys; Device-bound passkeys on managed devices or security keys; Mixed by role | <a href="../chapters/ch06-identity-architecture.md#sec-authentication-assurance">6.2</a> |
| Choose how user identity travels across a chain of services. | Pass the original token through; Token exchange per hop with audience restriction; Service identity only, user context as a claim | <a href="../chapters/ch06-identity-architecture.md#sec-federation-architecture">6.3</a> |
| Choose the access token format for an API tier. | Opaque tokens with introspection; Self-contained JWTs with short lifetimes; Opaque at the edge, internal JWTs behind the gateway | <a href="../chapters/ch06-identity-architecture.md#sec-session-token-architecture">6.4</a> |
| Choose how a critical site authenticates during an identity provider outage. | No offline authentication; Cached authentication with limited scope and duration; Local break-glass accounts | <a href="../chapters/ch06-identity-architecture.md#sec-identity-attack-surface">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Authorization and Access Governance

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the primary authorization model for a domain. | RBAC; ABAC; ReBAC | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-models">7.1</a> |
| Choose where policy decision points run. | Central PDP service; Sidecar PDPs with central policy distribution; Embedded library | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-externalized-authorization">7.2</a> |
| Choose how to handle an application that does not support automated provisioning. | Build a custom connector; Federate with just-in-time provisioning and periodic reconciliation; Manual tickets with service levels | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-identity-governance">7.3</a> |
| Choose how administrators obtain privilege for routine work. | Standing privileged accounts; JIT activation with justification; JIT with approval and session recording | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-privileged-access">7.4</a> |
| Choose how a partner’s users authenticate. | Federation from the partner’s provider; Guest accounts in the organization’s provider; Local accounts in the application | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-third-party-access">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Customer and Partner Identity

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the platform for customer identity. | Commercial CIAM service; Open-source identity server operated in-house; Extend the workforce provider | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-identity-architecture">8.1</a> |
| Choose the response to a suspicious customer sign-in. | Block; Step up with a strong method; Allow but restrict sensitive actions | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-account-takeover">8.2</a> |
| Choose how downstream systems learn about consent changes. | Query the consent service at processing time; Subscribe to consent change events; Nightly synchronization | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-consent-preferences">8.3</a> |
| Choose how partner users are administered. | Central administration by the organization; Delegated administration within ceilings; Federation with partner-managed lifecycle | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-partner-access">8.4</a> |
| Choose the recovery path for a customer account with high value. | Verified email or phone only; Verified channel plus waiting period and notifications; Identity verification through a trusted provider | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-proofing-recovery">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Workload and Machine Identity

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to handle a non-human identity with no identifiable owner. | Disable immediately; Restrict permissions and monitor, then disable after notice; Assign provisional ownership to the platform team | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-non-human-identity-inventory">9.1</a> |
| Choose the workload identity system for a multi-platform estate. | Native identity per platform; SPIFFE-based identity across platforms; Service mesh identity only | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-identity-federation">9.2</a> |
| Choose how services access a legacy database that accepts only passwords. | Vaulted static password per service with automated rotation; Dynamic credentials from the secrets manager; Broker service holding one rotated credential | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-eliminating-secrets">9.3</a> |
| Choose the lifetime of internal workload certificates. | Hours; Days; Months to a year | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-certificates-short-lived">9.4</a> |
| Choose the authority under which an AI agent acts. | User’s full session; Narrow delegation from the user via token exchange; Agent’s own workload identity with fixed permissions | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-ai-agent-identity">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Zero Trust Architecture in Depth

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the trust algorithm for a class of resources. | Criteria-based, singular; Score-based, singular; Contextual, with behaviour history | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-logical-components">10.1</a> |
| Choose the reference model for the zero trust programme. | CISA <span data-source="cisa-zero-trust-maturity-model-2">Zero Trust Maturity Model</span>; Detailed activity model (for example the Department of Defense strategy); Provider adoption framework | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-maturity-models">10.2</a> |
| Choose how to admit devices that cannot be fully managed. | Browser isolation or resource portal; Application protection without device management; Full management required | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-device-trust">10.3</a> |
| Choose how to source network access and edge security. | Single-provider SASE; Separate SSE and SD-WAN providers; ZTNA only, existing network kept | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-network-access">10.4</a> |
| Choose the first wave of the migration. | Remote access for office staff; Protect surfaces for crown jewels; Operational sites first | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-migration">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Network Security Architecture

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the segmentation granularity for a zone of internal servers. | Zone boundaries only; Microsegmentation for crown jewels; Microsegmentation for every workload | <a href="../chapters/ch11-network-security-architecture.md#sec-segmentation">11.1</a> |
| Choose how a partner integrates with internal systems. | API integration with partner credentials; Dedicated network connection zone; Site-to-site VPN into internal networks | <a href="../chapters/ch11-network-security-architecture.md#sec-secure-connectivity">11.2</a> |
| Choose the DDoS mitigation model for a customer-facing service. | Always-on edge mitigation; On-demand scrubbing; Own capacity only | <a href="../chapters/ch11-network-security-architecture.md#sec-edge-protection">11.3</a> |
| Choose the DMARC policy for a domain. | `p=none` (monitor); `p=quarantine`; `p=reject` | <a href="../chapters/ch11-network-security-architecture.md#sec-dns-email-domain">11.4</a> |
| Choose the scope of TLS inspection for user traffic. | No inspection; rely on endpoints and DNS; Selective inspection of high-risk and unknown categories; Inspect everything except legal exemptions | <a href="../chapters/ch11-network-security-architecture.md#sec-egress-control">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Cloud Security Architecture

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose who carries customer-side responsibilities for a cloud service. | Platform team, offered as a managed internal service; Product teams, within guardrails; Shared, with an explicit matrix | <a href="../chapters/ch12-cloud-security-architecture.md#sec-shared-responsibility">12.1</a> |
| Choose how to enforce a cloud security rule. | Preventive organization policy; Detective rule with auto-remediation; Detective rule with ticket to owner | <a href="../chapters/ch12-cloud-security-architecture.md#sec-secure-landing-zones">12.2</a> |
| Choose how engineers change production cloud resources. | Direct console and command-line access; Pipelines only, with read-only human access and just-in-time elevation; Pipelines only, no human write access at all | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-entitlements">12.3</a> |
| Choose the posture and protection tooling approach. | Provider-native tools only; Consolidated CNAPP; Best-of-breed tools per layer | <a href="../chapters/ch12-cloud-security-architecture.md#sec-posture-management">12.4</a> |
| Choose the key control model for a sensitive data class in cloud. | Provider-managed keys; Customer-managed keys in the provider’s key service; External key management | <a href="../chapters/ch12-cloud-security-architecture.md#sec-multicloud-sovereignty">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Platform and Workload Security

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how a class of servers receives patches. | In-place patching; Rebuild and redeploy from updated images; Managed service where the provider patches | <a href="../chapters/ch13-platform-and-workload-security.md#sec-hardening-immutable">13.1</a> |
| Choose the isolation for a sensitive containerized workload. | Namespace in a shared cluster; Dedicated node pool in a shared cluster; Dedicated cluster in a dedicated account | <a href="../chapters/ch13-platform-and-workload-security.md#sec-container-kubernetes">13.2</a> |
| Choose the tenant isolation model for a multi-tenant service. | Silo; Pool with data-layer enforcement; Bridge | <a href="../chapters/ch13-platform-and-workload-security.md#sec-serverless-tenant-isolation">13.3</a> |
| Choose how to protect highly sensitive data during processing in cloud. | Standard instances with strong access controls; Confidential virtual machines with attestation; Process-level enclaves | <a href="../chapters/ch13-platform-and-workload-security.md#sec-confidential-computing">13.4</a> |
| Choose how employees use personal phones for work. | Not allowed; corporate devices only; Application-level protection on personal devices; Full management of personal devices | <a href="../chapters/ch13-platform-and-workload-security.md#sec-devices-media-physical">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Data Security Architecture

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how data is classified. | Manual classification by owners; Automated discovery and labelling; Defaults by system and domain, refined by discovery | <a href="../chapters/ch14-data-security-architecture.md#sec-data-discovery-classification">14.1</a> |
| Choose where fine-grained data access is enforced. | In each application; In the data platform with tag-based policies; In a data access proxy or gateway | <a href="../chapters/ch14-data-security-architecture.md#sec-data-centric-controls">14.2</a> |
| Choose who controls the keys for cloud and SaaS data. | Provider-managed keys; Customer-managed or BYOK keys; External key management or client-side encryption | <a href="../chapters/ch14-data-security-architecture.md#sec-encryption-architecture">14.3</a> |
| Choose a tokenization model for a data category. | Provider or network tokens; Internal vaulted tokenization; Vaultless, format-preserving or keyed tokens | <a href="../chapters/ch14-data-security-architecture.md#sec-tokenization-scope">14.4</a> |
| Choose how analysts get access to sensitive data. | Role-based access to curated datasets; Purpose-based access with masked and pseudonymized views; Isolated workspaces or clean rooms per project | <a href="../chapters/ch14-data-security-architecture.md#sec-securing-analytics">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Cryptography and Key Management

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how teams consume cryptography. | Approved libraries used directly; Wrappers and paved-road components; Central cryptographic services through APIs | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-crypto-inventory-agility">15.1</a> |
| Choose where a class of keys is held. | Cloud provider key service; Dedicated or single-tenant HSM; External key manager | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture">15.2</a> |
| Choose how a private certificate authority is operated. | Cloud provider private CA service; Self-operated CA with dedicated HSMs; Managed PKI from a specialist provider | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-pki-design">15.3</a> |
| Choose how to adopt post-quantum key exchange on a channel. | Wait for default support in products; Hybrid key exchange; Post-quantum only | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-post-quantum-migration">15.4</a> |
| Choose how cryptographic compliance is enforced. | Design review against standards; Automated posture checks and scans; Paved-road components and templates | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptographic-governance">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Privacy Engineering Architecture

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how privacy threat modelling is integrated. | Separate privacy review by the privacy team; Combined security and privacy threat modelling; Self-service screening with escalation | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-threat-modelling">16.1</a> |
| Choose a privacy-enhancing technology for sharing results with a partner. | Aggregated reports with minimum group sizes; Clean room with private set intersection; Differentially private outputs | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-enhancing-technologies">16.2</a> |
| Choose how systems participate in data subject requests. | Manual tasks per system; Orchestrator calling system APIs; Event-driven, systems subscribe to request events | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-data-subject-rights">16.3</a> |
| Choose how a category of personal data is deleted. | Hard deletion; Anonymization in place; Crypto-shredding | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-retention-deletion">16.4</a> |
| Choose the residency and sovereignty level for a data category. | Global processing with transfer mechanisms; Regional residency with customer-managed keys; Sovereign offerings or external key management | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-transfers-residency">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Application and API Security Architecture

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how application security requirements are met. | Each team implements the baseline; Shared components and service templates; Platform enforcement at gateways and meshes | <a href="../chapters/ch17-application-and-api-security.md#sec-appsec-reference-architecture">17.1</a> |
| Choose where API request validation is enforced. | In each service; At the gateway against specifications; Both, with business rules in services | <a href="../chapters/ch17-application-and-api-security.md#sec-api-security-architecture">17.2</a> |
| Choose where browser applications keep tokens. | Tokens in browser storage; Tokens in memory with refresh via secure cookie; Backend-for-frontend with HttpOnly session cookie | <a href="../chapters/ch17-application-and-api-security.md#sec-browser-front-end-security">17.3</a> |
| Choose how much data an event carries. | Thin events with references; Fat events with full state; Fat events with encrypted sensitive fields | <a href="../chapters/ch17-application-and-api-security.md#sec-event-messaging-security">17.4</a> |
| Choose how to protect a high-demand product release. | First come, first served with bot detection; Virtual queue with purchase limits; Lottery or draw with verified accounts | <a href="../chapters/ch17-application-and-api-security.md#sec-business-logic-abuse">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Operational Technology, Stores and IoT

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how OT assets are discovered. | Supplier and site records; Passive network discovery; Selective active queries in maintenance windows | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-cyber-physical-retail">18.1</a> |
| Choose how a critical OT zone exchanges data with IT. | Brokered two-way flows through the OT DMZ; One-way gateway for data out of OT; Manual transfer with controlled media | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-zones-conduits">18.2</a> |
| Choose how card payments are integrated with the till. | Fully integrated, till handles card data; Semi-integrated with validated P2PE; Software-based acceptance on commercial devices | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-pos-payment-terminals">18.3</a> |
| Choose how a vulnerable device that cannot be patched is handled. | Accept with compensating controls; Isolate in a restricted zone; Replace early | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-device-lifecycle">18.4</a> |
| Choose how an OT site responds when IT is compromised. | Keep OT connected and monitor; Isolate OT at the DMZ and run on local systems; Stop operations and switch to manual procedures | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-safety-security">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Third-Party and Ecosystem Security

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how a supplier’s support staff access internal systems. | Site-to-site VPN to the supplier; Zero trust supplier gateway with named accounts; Supplier-managed service with no inbound access | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture">19.1</a> |
| Choose how new SaaS services are approved. | Full security review for every service; Tiered approval by data and integration; Allow by default, monitor and restrict | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-saas-security">19.2</a> |
| Choose how to respond to concentration on a critical provider. | Accept with fallbacks and exit plan; Second provider for the specific service; Bring the function in-house | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-concentration-fourth-party">19.3</a> |
| Choose the main source of assurance for a critical supplier. | Independent reports and certifications; Direct assessment and audit; Continuous monitoring of access and exposure | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-contracts-assurance">19.4</a> |
| Choose how identities are connected after an acquisition. | Two-way directory trust; Federation or one-way trust for selected applications; Immediate migration into the acquirer’s directory | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-mergers-acquisitions">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Security Architecture for AI Systems

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how an AI system accesses data on behalf of users. | Service account with broad access; User-delegated access with the user’s permissions; Pre-filtered, purpose-built data views | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-threat-landscape">20.1</a> |
| Choose how models are sourced for an AI system. | Provider-hosted model through the gateway; Open model self-hosted on the AI platform; Fine-tuned model on curated data | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-securing-models-retrieval">20.2</a> |
| Choose the autonomy of an agent that takes business actions. | Propose only; humans execute; Act within policy limits; humans approve above; Fully autonomous within a sandbox | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents">20.3</a> |
| Choose how AI governance is structured. | Separate AI governance with its own processes; AI management system built on the existing ISMS; AI risks handled within project reviews only | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-frameworks-regulation">20.4</a> |
| Choose the role of AI in security architecture reviews. | No AI assistance; AI drafts, architects review and decide; AI self-service checks for teams, escalation to architects | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-in-security-practice">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Cyber Resilience Architecture

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to limit blast radius in a large platform. | Segmentation and least privilege within one platform; Cells with independent infrastructure; Separate platforms per domain or business unit | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-assume-breach-blast-radius">21.1</a> |
| Choose the cyber recovery capability for an important service. | Immutable backups in the production environment; Cyber recovery vault with separate identity; Recovery-as-a-service from a specialist provider | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery">21.2</a> |
| Choose how stores are handled when ransomware is detected centrally. | Keep stores connected and monitor; Isolate stores and trade offline; Close affected stores | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-ransomware-resilient-design">21.3</a> |
| Choose how to cover the gap between severe-scenario recovery time and business tolerance. | Invest to shorten recovery; Degraded and manual operations; Accept the gap with insurance and board decision | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company">21.4</a> |
| Choose the depth of resilience testing for an important service. | Component restore tests; Full service recovery in an isolated environment; Combined technical and executive exercise | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-testing-resilience">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Security Governance, Compliance and Regulation

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where security standards are published and maintained. | Document management system; Repository with versioned text and checks; Governance, risk and compliance platform | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-policy-architecture">22.1</a> |
| Choose how new regulation is absorbed. | Dedicated programme per regulation; Mapping into the common control framework; Wait for guidance and supervisory practice | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape">22.2</a> |
| Choose how a control’s operation is evidenced. | Periodic manual evidence; Automated tests with stored results; Attestation by control owners with sampling | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-compliance-as-code">22.3</a> |
| Choose who accepts a residual security risk. | Security team; Business owner with security advice; Executive committee or board | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-exceptions-risk-acceptance">22.4</a> |
| Choose how security risk is presented to the board. | Qualitative heat maps; Key risk indicators with targets and trends; Quantified scenarios with financial ranges | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-board-reporting">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Measuring and Evolving Security Architecture

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the primary basis for security measures. | Control implementation and coverage; Key risk indicators tied to scenarios; Quantified exposure and losses | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-metrics">23.1</a> |
| Choose how maturity is assessed. | Internal self-assessment; Evidence-based internal assessment; Independent external assessment | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-maturity-assessment">23.2</a> |
| Choose how security initiatives are funded. | Central security budget; Embedded in product and platform budgets; Project funding for programmes | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-roadmaps">23.3</a> |
| Choose how to retire a legacy security control. | Hard cut-over on a date; Gradual migration with usage monitoring; Keep for exceptions behind compensating controls | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-modernizing-legacy-security">23.4</a> |
| Choose how to respond to an emerging security direction. | Watch and record; Adopt design principles that ease future adoption; Launch an initiative | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-emerging-directions">23.5</a> |

---

← [Appendix E — Security Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →
