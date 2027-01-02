← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Security Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — Security Architecture Review Checklist

This appendix turns the review criteria of the book into checklists that a design authority, a security champion or an assurance reviewer can apply (<a href="../chapters/ch02-security-architecture-practice.md#sec_2_4_3">Section 2.4.3</a>). It has three parts. D.1 decides the review tier of an initiative. The design checklists (<a href="#sec_d_2">D.2</a> to <a href="#sec_d_9">D.9</a>) are applied to a brief, a design or a change before and during delivery, one section per domain of the book. The practice checklist (<a href="#sec_d_10">D.10</a>) is applied to the security architecture function itself once a year. D.11 then maps, requirement by requirement, the security requirements baseline of the *Solutions Architecture Handbook*’s <a href="appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> to the units of this book that treat each requirement in depth and to the evidence that shows it is met.

**How to use the checklists.** Select the items by review tier, not by habit. A tier 3 initiative, which stays on the paved roads, is checked automatically or by self-assessment against the items its patterns do not already satisfy; a tier 2 initiative is reviewed by a domain security architect or an experienced champion against the sections that apply to its scope; a tier 1 initiative is reviewed in the architecture design authority against every applicable section, with a threat model and a trust boundary model as mandatory artifacts (Sections <a href="../chapters/ch02-security-architecture-practice.md#sec_2_3_1">2.3.1</a> and <a href="../chapters/ch02-security-architecture-practice.md#sec-security-design-authority">2.4</a>). Record the result of each item as met, not met with a remediation, accepted as an exception with a reference, or not applicable with the reason. An item answered “met” without evidence is not met, and evidence that covers only part of the scope is partial.

**Combined reviews.** The reference retailer merged security reviews into its architecture design authority so that a team answers each question once (<a href="../chapters/ch02-security-architecture-practice.md#sec_2_4_2">Section 2.4.2</a>). The items below can be combined with the *Enterprise Architecture Handbook*’s <a href="#sec_app_d">Appendix D</a> and the *Solutions Architecture Handbook*’s <a href="#sec_app_d">Appendix D</a> in the same way: items owned by privacy, resilience or compliance are signed off by that function, and a review that function has already carried out is cited rather than repeated.

<a id="sec_d_1"></a>

## D.1 Review Tiers and Triage

Triage decides how much security review an initiative receives. It should take minutes, use published criteria and give the same answer whoever applies it (<a href="../chapters/ch02-security-architecture-practice.md#sec_2_3_1">Section 2.3.1</a>).

<a id="tbl-d-1"></a>



Table D.1: Triage criteria for security review tiers

| Triage question | Tier 1 if | Tier 2 if | Tier 3 if |
|:---|:---|:---|:---|
| Does it change an important business service or a crown jewel? | Yes, directly | Through a dependency | No |
| Does it process restricted data, such as payment, credential or health data, or personal data in a new way? | New category or new regulated scope | New use of an existing category | No change |
| Does it create a new trust boundary, such as an internet exposure, a partner connection or a new identity domain? | New external boundary or identity trust | New internal boundary | No |
| Does it introduce a supplier, SaaS or technology outside the approved catalogue? | Critical or high-tier supplier; strategic technology | Moderate-tier supplier; contained technology | No |
| Does it depart from a reference architecture or a mandatory standard? | More than one standard, or a principle | One standard | None |
| Does it deploy an AI system with tools, customer data or high-risk use? | Agent with write tools; high-risk use | Retrieval over internal data | None or minimal |
| Does it touch stores, distribution centres or operational technology? | Safety or control systems | Site network or store devices | No |



The highest tier triggered by any question applies. At the reference retailer, about 13 of some 120 initiatives a year were tier 1 and 37 tier 2 (<a href="../chapters/ch02-security-architecture-practice.md#sec-security-practice-engagement">Section 2.3</a>).

<a id="sec_d_2"></a>

## D.2 Foundations, Risk and Requirements

These items check that the design is anchored in business risk and inherits the right requirements (Chapters <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a>, <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a> and <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>).

<a id="tbl-d-2"></a>



Table D.2: Foundations, risk and requirements checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The business services supported and their security attributes or objectives are stated | Attribute profile or objectives with targets | <a href="../chapters/ch01-security-architecture-foundations.md#sec_1_3_5">1.3.5</a>, <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec_3_1_2">3.1.2</a> |
| Assets and data are inventoried, owned and classified | Inventory entries with owner and classification | <a href="../chapters/ch01-security-architecture-foundations.md#sec_1_4_1">1.4.1</a>, <a href="../chapters/ch14-data-security-architecture.md#sec-data-discovery-classification">14.1</a> |
| A threat model at the depth of the tier exists and matches the design | Threat model record (<a href="appendix-b-artifact-schemas.md#sec_b_3">Appendix B.3</a>) | <a href="../chapters/ch04-security-risk-engineering.md#sec-threat-modelling-scale">4.3</a> |
| Attack paths to crown jewels have been analysed and choke points identified | Attack path view; list of choke points | <a href="../chapters/ch04-security-risk-engineering.md#sec_4_4_2">4.4.2</a>, <a href="../chapters/ch04-security-risk-engineering.md#sec_4_4_3">4.4.3</a> |
| Significant risks have options compared and a recorded treatment decision | Security risk records (<a href="appendix-b-artifact-schemas.md#sec_b_5">Appendix B.5</a>) | <a href="../chapters/ch04-security-risk-engineering.md#sec_4_5_2">4.5.2</a> |
| The applicable requirement baseline is identified and tailoring is justified | Baseline version; tailoring record | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_1_5">5.1.5</a> |
| Controls are placed by function and layer, with inherited controls identified | Control list by layer; inheritance from platforms | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_2_3">5.2.3</a>, <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_2_4">5.2.4</a> |
| Departures from reference architectures are named explicitly | Departure list in the design | <a href="../chapters/ch02-security-architecture-practice.md#sec-practice-worked-example">2.6</a>, <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-reference-security-architectures">3.5</a> |



<a id="sec_d_3"></a>

## D.3 Identity and Access

These items check how people, customers, partners, workloads and agents authenticate and what they may do (Chapters <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>–<a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">10</a>).

<a id="tbl-d-3"></a>



Table D.3: Identity and access checklist

| Item | Evidence | Section |
|:---|:---|:---|
| Each population uses the standard identity provider, or the exception is recorded | Federation configuration; exception reference | <a href="../chapters/ch06-identity-architecture.md#sec_6_1_2">6.1.2</a> |
| Authentication assurance matches the risk, with phishing-resistant methods for administrators and payment roles | Assurance level per role; authenticator policy | <a href="../chapters/ch06-identity-architecture.md#sec_6_2_2">6.2.2</a>, <a href="../chapters/ch06-identity-architecture.md#sec_6_2_3">6.2.3</a> |
| Federation uses current protocols and profiles; tokens are validated fully | Protocol choice; token validation rules | <a href="../chapters/ch06-identity-architecture.md#sec-federation-architecture">6.3</a>, <a href="../chapters/ch06-identity-architecture.md#sec_6_4_2">6.4.2</a> |
| Token lifetimes, refresh and revocation follow the standard; browser apps use a back end for front end | Token profile; session design | <a href="../chapters/ch06-identity-architecture.md#sec_6_4_3">6.4.3</a>–<a href="../chapters/ch06-identity-architecture.md#sec_6_4_5">6.4.5</a> |
| Authorization is enforced on every object and function, preferably by an externalized policy | Authorization model; policy tests | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-externalized-authorization">7.2</a>, <a href="../chapters/ch17-application-and-api-security.md#sec_17_2_3">17.2.3</a> |
| Joiners, movers and leavers are provisioned automatically, with leaver revocation tested | <span data-source="rfc-7643">SCIM</span> or connector; leaver test result | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_3_1">7.3.1</a>, <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_3_5">7.3.5</a> |
| Privileged access is tiered, just-in-time and from privileged access workstations, with break-glass tested | Privilege design; break-glass test | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-privileged-access">7.4</a> |
| Supplier and partner access uses the approved patterns, with sponsors and expiry | Access pattern; sponsor and expiry records | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-third-party-access">7.5</a>, <a href="../chapters/ch08-customer-and-partner-identity.md#sec-partner-access">8.4</a> |
| Workloads use platform-issued identities; no long-lived secrets in code or pipelines | Workload identity design; secret scan result | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-identity-federation">9.2</a>, <a href="../chapters/ch09-workload-and-machine-identity.md#sec-eliminating-secrets">9.3</a> |
| AI agents act with delegated, scoped credentials and are registered | Agent registry entry; delegation design | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-ai-agent-identity">9.5</a> |
| Access decisions use the zero trust policy service and the required signals | Policy enforcement point; signals used | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-logical-components">10.1</a> |
| Orders placed by customers’ agents record the agent, the customer and the permission | Order record with evidence | <a href="../chapters/ch08-customer-and-partner-identity.md#sec_8_2_6">8.2.6</a> |



<a id="sec_d_4"></a>

## D.4 Networks, Cloud and Platforms

These items check that the system runs in a defensible place, mostly through inherited platform controls (Chapters <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a>–<a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a>).

<a id="tbl-d-4"></a>



Table D.4: Networks, cloud and platforms checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The system is placed in the right zone and every cross-zone flow is defined and owned | Trust boundary model (<a href="appendix-b-artifact-schemas.md#sec_b_4">Appendix B.4</a>) | <a href="../chapters/ch11-network-security-architecture.md#sec-segmentation">11.1</a> |
| Traffic is encrypted in transit, including on private circuits and inside the platform | TLS and mesh configuration | <a href="../chapters/ch11-network-security-architecture.md#sec_11_2_2">11.2.2</a>, <a href="../chapters/ch11-network-security-architecture.md#sec_11_2_3">11.2.3</a> |
| Internet exposure goes through the approved edge with origin protection | Edge configuration as code | <a href="../chapters/ch11-network-security-architecture.md#sec-edge-protection">11.3</a> |
| Egress is restricted to the destinations the workload needs | Egress policy | <a href="../chapters/ch11-network-security-architecture.md#sec-egress-control">11.5</a> |
| Cloud resources sit in the landing zone under its preventive policies | Account or project placement; policy inheritance | <a href="../chapters/ch12-cloud-security-architecture.md#sec-secure-landing-zones">12.2</a> |
| Cloud permissions are least privilege, with no human long-lived keys | Entitlement analysis | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-entitlements">12.3</a> |
| Posture findings for the system are tracked and critical findings are zero | Posture report | <a href="../chapters/ch12-cloud-security-architecture.md#sec-posture-management">12.4</a> |
| Images come from the approved base images and are rebuilt regularly | Image provenance; rebuild date | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_1_2">13.1.2</a>, <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_2_1">13.2.1</a> |
| Admission policies, network policies and runtime detection apply to the workloads | Cluster policy configuration | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_2_3">13.2.3</a>–<a href="../chapters/ch13-platform-and-workload-security.md#sec_13_2_5">13.2.5</a> |
| Vulnerabilities are fixed within the standard’s deadlines | Vulnerability report against service levels | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_1_4">13.1.4</a> |
| End-user and store devices are managed, encrypted and meet posture rules | Device management records | <a href="../chapters/ch13-platform-and-workload-security.md#sec-devices-media-physical">13.5</a> |
| Emergency patches have an agreed order, and the running version or the active live patch is confirmed | Exercise result; version report | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_1_6">13.1.6</a> |
| AI agents on user devices are approved, limited to named folders and centrally configured | Device inventory; managed settings | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_5_6">13.5.6</a> |



<a id="sec_d_5"></a>

## D.5 Data, Cryptography and Privacy

These items check that what the system holds and exchanges is protected through its whole life (Chapters <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a>–<a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a>).

<a id="tbl-d-5"></a>



Table D.5: Data, cryptography and privacy checklist

| Item | Evidence | Section |
|:---|:---|:---|
| Data stores are discovered, classified and labelled, and labels propagate to copies | Discovery result; labels | <a href="../chapters/ch14-data-security-architecture.md#sec_14_1_3">14.1.3</a>, <a href="../chapters/ch14-data-security-architecture.md#sec_14_1_4">14.1.4</a> |
| Access to sensitive data is by policy, with masking for those who do not need the clear value | Data access policies; masking rules | <a href="../chapters/ch14-data-security-architecture.md#sec_14_2_1">14.2.1</a>, <a href="../chapters/ch14-data-security-architecture.md#sec_14_2_2">14.2.2</a> |
| Encryption at rest uses the right key model, and key loss is covered for backups | Key model choice; backup key test | <a href="../chapters/ch14-data-security-architecture.md#sec-encryption-architecture">14.3</a> |
| Tokenization or pseudonymization reduces the scope where possible, and detokenization is controlled | Scope analysis; detokenization limits | <a href="../chapters/ch14-data-security-architecture.md#sec-tokenization-scope">14.4</a> |
| Non-production environments use masked or synthetic data | Test data method | <a href="../chapters/ch14-data-security-architecture.md#sec_14_5_4">14.5.4</a> |
| Algorithms, protocols and libraries follow the approved profiles | Cryptographic inventory entry | <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_1_2">15.1.2</a>, <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_1_3">15.1.3</a> |
| A key management plan exists for keys the system owns | Key management plan (<a href="appendix-b-artifact-schemas.md#sec_b_8">Appendix B.8</a>) | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture">15.2</a> |
| Certificates are issued from the right hierarchy and renewed automatically | Certificate profile; renewal automation | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-pki-design">15.3</a>, <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_4_3">9.4.3</a> |
| The system is in the post-quantum migration plan with its priority | Migration plan entry | <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_4_4">15.4.4</a> |
| Privacy threats were modelled and a DPIA performed where required | Privacy screening; DPIA reference | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec_16_1_2">16.1.2</a>, <a href="../chapters/ch16-privacy-engineering-architecture.md#sec_16_1_4">16.1.4</a> |
| Data subject requests, retention and deletion are handled by the shared services | Connector to the privacy request service; retention rules | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec_16_3_4">16.3.4</a>, <a href="../chapters/ch16-privacy-engineering-architecture.md#sec_16_4_1">16.4.1</a> |
| Transfers and processing locations are recorded with their lawful mechanism | Transfer record | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec_16_5_1">16.5.1</a> |



<a id="sec_d_6"></a>

## D.6 Applications and APIs

These items check the code the business exposes and the logic it implements (<a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>). Secure coding, security testing and the software supply chain are reviewed with the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices).

<a id="tbl-d-6"></a>



Table D.6: Applications and APIs checklist

| Item | Evidence | Section |
|:---|:---|:---|
| A verification level from OWASP <span data-source="owasp-2025-application-security-verification">ASVS</span> is set for the application | Level per application | <a href="../chapters/ch17-application-and-api-security.md#sec_17_1_2">17.1.2</a> |
| The application uses the shared security components and service templates | Template use; component list | <a href="../chapters/ch17-application-and-api-security.md#sec_17_1_3">17.1.3</a> |
| APIs are inventoried with their exposure class and go through the gateway | API catalogue entry; gateway configuration | <a href="../chapters/ch17-application-and-api-security.md#sec_17_2_1">17.2.1</a>, <a href="../chapters/ch17-application-and-api-security.md#sec_17_2_2">17.2.2</a> |
| Object-level and function-level authorization are tested for every API | Authorization test results | <a href="../chapters/ch17-application-and-api-security.md#sec_17_2_3">17.2.3</a> |
| Resource consumption and abuse limits are set per client and per action | Rate limits and quotas | <a href="../chapters/ch17-application-and-api-security.md#sec_17_2_4">17.2.4</a>, <a href="../chapters/ch17-application-and-api-security.md#sec_17_5_4">17.5.4</a> |
| Front ends use a content security policy and control third-party scripts | Policy; script inventory | <a href="../chapters/ch17-application-and-api-security.md#sec_17_3_2">17.3.2</a>, <a href="../chapters/ch17-application-and-api-security.md#sec_17_3_3">17.3.3</a> |
| Events and webhooks are authenticated, integrity-protected and minimized | Broker grants; signature verification | <a href="../chapters/ch17-application-and-api-security.md#sec-event-messaging-security">17.4</a> |
| Abuse cases are modelled and business invariants enforced server-side | Abuse cases; invariants | <a href="../chapters/ch17-application-and-api-security.md#sec_17_5_2">17.5.2</a>, <a href="../chapters/ch17-application-and-api-security.md#sec_17_5_4">17.5.4</a> |
| Runtime and framework versions are known and supported, with a way to shield the service | Version register; edge rule or shutdown test | <a href="../chapters/ch17-application-and-api-security.md#sec_17_1_6">17.1.6</a> |
| Apps and front ends ship no secret shared by all copies and no rule that only the client enforces | Test with a changed client | <a href="../chapters/ch17-application-and-api-security.md#sec_17_3_6">17.3.6</a> |



<a id="sec_d_7"></a>

## D.7 Operational Technology, Third Parties and AI

These items check the domains where security architecture meets different owners and constraints (Chapters <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a>–<a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a>).

<a id="tbl-d-7"></a>



Table D.7: Operational technology, third parties and AI checklist

| Item | Evidence | Section |
|:---|:---|:---|
| OT and IoT assets are inventoried with owners, zones, conduits and target security levels | OT inventory; zone and conduit model | <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_1_3">18.1.3</a>, <a href="../chapters/ch18-ot-stores-and-iot.md#sec-zones-conduits">18.2</a> |
| Supplier remote access to OT goes through the approved gateway with approval and recording | Access design | <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_2_4">18.2.4</a> |
| Safety functions are independent of security controls and fail safe | Safety analysis | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-safety-security">18.5</a> |
| Devices are procured against the security annex, with updates supported for their life | Procurement record | <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_4_1">18.4.1</a> |
| The supplier is tiered and assessed proportionately, with contract clauses for its tier | Supplier record; clauses | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture">19.1</a>, <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec_19_4_1">19.4.1</a> |
| SaaS uses single sign-on and <span data-source="rfc-7643">SCIM</span> and is covered by posture management where high tier | SaaS configuration | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec_19_2_2">19.2.2</a>, <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec_19_2_4">19.2.4</a> |
| Concentration and fourth-party dependencies of important services are recorded, with exit plans | Dependency map; exit plan | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-concentration-fourth-party">19.3</a> |
| AI systems are inventoried and use the AI platform, the model gateway and curated retrieval | Inventory entry; platform use | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-securing-models-retrieval">20.2</a> |
| Agent tools are permitted by policy with delegated tokens and human approval for risky actions | Tool policy; approval rules | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_2">20.3.2</a>, <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_4">20.3.4</a> |
| AI-specific threats such as prompt injection and excessive agency are in the threat model | Threat model record | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-threat-landscape">20.1</a> |
| Agent designs are reviewed against the <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span>, including memory poisoning and cascading failures | Review record | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_4_1">20.4.1</a> |
| Model providers and AI features in SaaS are assessed as suppliers, with terms on retention, training use and incident notice | Supplier record; contract | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec_19_2_3">19.2.3</a> |
| AI services have a tested degraded mode and can be switched off without a release | Runbook; test record | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_4_3">21.4.3</a> |
| Limits against model extraction apply to groups of accounts | Limit configuration | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_1_6">20.1.6</a> |
| Browsing agents have their own profile and separate lists for reading and acting | Agent configuration; test page | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_6">20.3.6</a> |
| Agent extensions are reviewed, fixed in version and removable everywhere | Catalogue entry | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_7">20.3.7</a> |
| Approval covers exactly the action that is executed | Test with a changed address | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_8">20.3.8</a> |



<a id="sec_d_8"></a>

## D.8 Resilience and Recovery

These items check that the system can be contained and recovered when prevention fails (<a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">Chapter 21</a>). Detection and incident handling are reviewed with the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch01-detection-and-response-foundations.md#sec-dr-lifecycle).

<a id="tbl-d-8"></a>



Table D.8: Resilience and recovery checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The blast radius of a compromised component or identity is analysed and limited | Assume-breach answers in the threat model | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_1_1">21.1.1</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_1_2">21.1.2</a> |
| The system emits the telemetry security operations need and offers containment points | Logging specification; containment runbook | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_3_3">21.3.3</a> |
| Backups are immutable and administered from a separate identity domain | Backup configuration | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_2_2">21.2.2</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_3_2">21.3.2</a> |
| Data and configuration needed for clean recovery are in the recovery vault | Vault scope | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_2_3">21.2.3</a> |
| Recovery dependencies and sequence are documented and tested | Recovery plan (<a href="appendix-b-artifact-schemas.md#sec_b_10">Appendix B.10</a>); test record | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_2_5">21.2.5</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_5_1">21.5.1</a> |
| The system’s role in the minimum viable company is defined, with degraded operation | MVC list; manual procedures | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company">21.4</a> |



<a id="sec_d_9"></a>

## D.9 Governance and Evidence

These items check that the design can be governed and its controls shown to work (<a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>).

<a id="tbl-d-9"></a>



Table D.9: Governance and evidence checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The system’s controls are mapped in the common control framework | Control mappings (<a href="appendix-b-artifact-schemas.md#sec_b_6">Appendix B.6</a>) | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_3_1">22.3.1</a> |
| Automated tests cover the controls, with populations drawn from the full inventory | Test definitions; population source | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_3_3">22.3.3</a> |
| Evidence is collected into the evidence store automatically where possible | Evidence pipeline | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_3_4">22.3.4</a> |
| Exceptions have compensating controls, an approver of the right level and an expiry | Exception records (<a href="appendix-b-artifact-schemas.md#sec_b_7">Appendix B.7</a>) | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-exceptions-risk-acceptance">22.4</a> |
| Regulatory obligations and incident reporting duties for the system are identified | Obligation mapping; reporting decision tree | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape">22.2</a> |



<a id="sec_d_10"></a>

## D.10 Practice Health Review

These items are applied to the security architecture practice itself, once a year or when its mandate changes (Chapters <a href="../chapters/ch02-security-architecture-practice.md#sec-security-architecture-practice">2</a> and <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a>).

<a id="tbl-d-10"></a>



Table D.10: Practice health review checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The mandate and decision rights are written, current and known to delivery teams | Charter; review date | <a href="../chapters/ch02-security-architecture-practice.md#sec_2_1_1">2.1.1</a>, <a href="../chapters/ch02-security-architecture-practice.md#sec_2_1_2">2.1.2</a> |
| The service catalogue has owners and service levels, and lead times are measured | Catalogue; lead time trend | <a href="../chapters/ch02-security-architecture-practice.md#sec_2_1_3">2.1.3</a>, <a href="../chapters/ch02-security-architecture-practice.md#sec_2_4_5">2.4.5</a> |
| Champions are trained, active and their approvals sampled | Champion records; sample results | <a href="../chapters/ch02-security-architecture-practice.md#sec_2_2_3">2.2.3</a> |
| The security debt register is current and repayment is on the roadmap | Debt register; roadmap links | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-architecture-debt">2.5</a> |
| Reference architectures and patterns cover most reviews and are maintained | Coverage of reviews; review dates | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec_3_5_5">3.5.5</a>, <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_5_5">5.5.5</a> |
| Key risk indicators are reported to executives and the board with trends | Scorecard | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec_23_1_2">23.1.2</a> |
| A maturity assessment based on evidence was performed in the cycle | Assessment report | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec_23_2_3">23.2.3</a> |
| The roadmap is prioritized by risk reduction and its status depends on indicators | Roadmap; status rules | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-roadmaps">23.3</a> |
| Security tools are mapped to shared services, with overlaps being removed | Tool inventory | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec_23_4_2">23.4.2</a> |



<a id="sec_d_11"></a>

## D.11 Coverage of the Solutions Architecture Security Requirements Baseline

The *Solutions Architecture Handbook*’s <a href="appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> consolidates the security requirements that enterprise customers commonly place on suppliers and that organizations apply to their own solutions. Its tables F.2 to <a href="appendix-f-decision-catalog.md#sec_f_9">F.9</a> hold 51 requirements. The tables below list each requirement in short form, with the unit of this book that explains how to design for it and the architecture evidence that shows it is met. Requirements numbered as in the source, such as F.4-1 for the first row of <a href="appendix-f-decision-catalog.md#tbl-f-4">Table F.4</a>. Where a requirement belongs mainly to a sibling security book, the unit named here gives the architecture view and the sibling book is named.

<a id="tbl-d-11"></a>



Table D.11: Coverage of SA Table F.2 — Governance, assurance and audit

| Req. | Requirement (short form) | Unit | Evidence |
|:---|:---|:---|:---|
| F.2-1 | Security programme aligned with standards, owned and reviewed annually | 2.1.1, 3.3.1, 22.1.1 | Charter; ISMS scope; policy approval record |
| F.2-2 | Risk assessment at least annually | 4.1.5, 4.5.5 | Risk register with treatment decisions and review dates |
| F.2-3 | Independent assurance for restricted data | 3.3.4, 19.4.3 | Certificate or attestation report whose scope includes the service |
| F.2-4 | <span data-source="pci-dss-4-0-1">PCI DSS</span> evidence when handling cardholder data | 11.1.4, 14.4.2, 18.3.2 | Attestation of compliance; validated scope and segmentation tests |
| F.2-5 | Permit audits and share findings | 19.4.2, 22.3.5 | Audit clause; evidence store views for auditors |
| F.2-6 | Tamper-evident audit trail of privileged actions and data access | 7.4.3, 22.3.4 | Session records; immutable log archive |



<a id="tbl-d-12"></a>



Table D.12: Coverage of SA Table F.3 — Third parties and personnel

| Req. | Requirement (short form) | Unit | Evidence |
|:---|:---|:---|:---|
| F.3-1 | Assess and monitor subcontractors; disclose subprocessors | 19.1.1, 19.3.2, 16.5.4 | Supplier register with tier and review dates; sub-processor list |
| F.3-2 | Annual security training | 22.1.5 | Training records by role |
| F.3-3 | Screen personnel before access | 22.1.4 | Screening policy by role; completion records |



<a id="tbl-d-13"></a>



Table D.13: Coverage of SA Table F.4 — Access control and identity

| Req. | Requirement (short form) | Unit | Evidence |
|:---|:---|:---|:---|
| F.4-1 | Strong authentication; MFA for remote and privileged access | 6.2.2, 6.2.3, 7.4.2 | Authenticator policy by role; sign-in reports by method |
| F.4-2 | Access on business need; periodic review; prompt revocation | 7.3.1, 7.3.3 | Access review results; leaver revocation times |
| F.4-3 | Encrypted remote connections with network access control | 10.4.1, 11.2.5 | Zero trust access configuration; remote administration paths |
| F.4-4 | Mobile access controlled by device and application management | 10.3, 13.5.2 | Device management enrolment and posture rules |
| F.4-5 | Customer single sign-on with SAML 2.0 or OIDC | 6.3.1, 6.3.2, 8.4.2 | Federation metadata; partner authentication options |
| F.4-6 | Programmatic access with rotated tokens or certificates | 9.3.3, 9.4.2 | Workload identity design; credential lifetimes and rotation |



<a id="tbl-d-14"></a>



Table D.14: Coverage of SA Table F.5 — System security

| Req. | Requirement (short form) | Unit | Evidence |
|:---|:---|:---|:---|
| F.5-1 | Formal change control | 12.2.5, 13.1.3, 22.3.2 | Infrastructure as code with reviewed changes; policy as code |
| F.5-2 | Endpoint detection, firewalls and intrusion detection or prevention | 11.1, 13.1.5, 13.5.1 | Endpoint coverage report; zone enforcement points |
| F.5-3 | Hardened, securely configured systems | 3.4.3, 13.1.1, 13.1.2 | Benchmark compliance; golden image definitions |
| F.5-4 | Periodic vulnerability scanning; remediation by criticality | 13.1.4, 12.4.1 | Vulnerability reports against service levels |
| F.5-5 | Patch firmware, operating systems, middleware and applications | 13.1.4, 18.4.3 | Patch compliance; rebuild and redeploy dates |
| F.5-6 | Annual penetration test of externally accessible systems | 4.4.4, 21.5.3 | Test reports and remediation status; [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-testing-methodologies) for testing practice |
| F.5-7 | Continuous logging, monitoring and response | 12.2.4, 12.4.5, 21.3.3 | Logging by default; telemetry specification; [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage) for operations |



<a id="tbl-d-15"></a>



Table D.15: Coverage of SA Table F.6 — Data protection

| Req. | Requirement (short form) | Unit | Evidence |
|:---|:---|:---|:---|
| F.6-1 | Segregate customer data from other customers and environments | 13.3.4, 8.4.4 | Tenant isolation model; environment separation |
| F.6-2 | Encrypt in transit and restricted data at rest, including backups | 11.2.2, 14.3.1, 14.3.5 | TLS profiles; encryption configuration; backup key hierarchy |
| F.6-3 | Protect keys against unauthorized access and loss | 15.2.4, 15.2.5 | Key management plan; custody and escrow records |
| F.6-4 | Separate production from test; masked or synthetic test data | 14.5.4, 16.2.5 | Environment separation; test data method |
| F.6-5 | Log access to customer data; retain logs | 14.2.5 | Data audit configuration and retention |
| F.6-6 | No restricted data on removable media or unapproved cloud services | 13.5.3, 14.2.3, 19.2.1 | Media controls; DLP rules; SaaS governance |
| F.6-7 | Back up data to meet RTO and RPO | 21.2.2, 21.4.5 | Backup policy; restore test results against objectives |
| F.6-8 | Return or securely destroy data at contract end | 16.4.5, 19.2.5, 13.5.4 | Exit plan; sanitization records and certificates |
| F.6-9 | Assess privacy risk before high-risk processing | 16.1.4 | DPIA records |
| F.6-10 | Fulfil data subject requests within deadlines | 16.3.1, 16.3.4 | Request service metrics |
| F.6-11 | Disclose locations and subprocessors; lawful transfers | 16.5.1, 16.5.4, 12.5.3 | Transfer records; residency configuration |



<a id="tbl-d-16"></a>



Table D.16: Coverage of SA Table F.7 — Application security

| Req. | Requirement (short form) | Unit | Evidence |
|:---|:---|:---|:---|
| F.7-1 | Developer training and secure coding standards | 17.1.1, 22.1.5 | Training records; [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch05-secure-coding-practices.md#sec-coding-standards) for coding standards |
| F.7-2 | Agreed OWASP <span data-source="owasp-2025-application-security-verification">ASVS</span> level | 17.1.2 | Level per application; verification results |
| F.7-3 | Threat-model applications and systems | 4.3.1, 2.3.2 | Threat model records |
| F.7-4 | Static source code analysis | 17.1.5 | Pipeline results; [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch07-static-and-composition-analysis.md#sec-static-analysis-engines) |
| F.7-5 | Software composition analysis | 17.1.5, 19.1.5 | Dependency and SBOM results; [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch07-static-and-composition-analysis.md#sec-composition-analysis) |
| F.7-6 | Authenticated dynamic application scans | 17.1.5 | Scan results; [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dast-pipelines) |
| F.7-7 | Penetration tests | 4.4.4, 17.1.5 | Test reports and remediation status |
| F.7-8 | Notify customers of vulnerabilities with CVSS rating | 19.1.5, 22.2.3 | Disclosure process; [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.md#sec-coordinated-disclosure) for vulnerability handling |



<a id="tbl-d-17"></a>



Table D.17: Coverage of SA Table F.8 — Cloud services

| Req. | Requirement (short form) | Unit | Evidence |
|:---|:---|:---|:---|
| F.8-1 | Shared responsibility model and secure configuration guidance | 12.1.1, 12.1.2 | Responsibility matrix per service |
| F.8-2 | Integrate with the customer’s single sign-on | 6.3.2, 19.2.4 | Federation configuration |
| F.8-3 | Inventory of cloud identities and account or tenant mappings | 9.1, 12.2.1, 12.3.4 | Non-human identity inventory; account hierarchy |
| F.8-4 | Access logs to the customer in near real time | 12.2.4, 22.3.4 | Log export configuration |
| F.8-5 | Delete personal data when no longer needed; export at contract end | 16.4.1, 19.2.5 | Retention rules; exit and data return plan |



<a id="tbl-d-18"></a>



Table D.18: Coverage of SA Table F.9 — Business continuity and incident management

| Req. | Requirement (short form) | Unit | Evidence |
|:---|:---|:---|:---|
| F.9-1 | Business continuity and disaster recovery plans tested annually | 21.2.1, 21.5.1, 21.5.2 | Recovery plans (<a href="appendix-b-artifact-schemas.md#sec_b_10">Appendix B.10</a>); test records |
| F.9-2 | RTO and RPO in the service agreement | 21.4.5 | Objectives per service; contract schedule |
| F.9-3 | Report incidents within the agreed deadline | 22.2.5, 19.4.1 | Reporting decision tree; notification clauses; [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch18-regulatory-notification.md#sec-notification-map) |
| F.9-4 | Security contact and corrective plan after an incident | 21.5.5, 19.4.1 | Contact in contract; post-incident improvement records |
| F.9-5 | Restrict physical access to systems and media | 13.5.5 | Physical security standard; access records |



Every requirement of the baseline has at least one unit in this book. Some requirements, such as static, composition and dynamic analysis, developer training, vulnerability notification and continuous monitoring, are treated here at architecture level and in depth by the sibling security books; the *Secure Software Delivery Handbook* and the *Detection and Incident Response Handbook* will carry the corresponding coverage tables for their parts.

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Security Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
