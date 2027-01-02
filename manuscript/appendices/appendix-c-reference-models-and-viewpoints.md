← [Appendix B — Security Architecture Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — Security Architecture Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the reference models that the chapters use and the viewpoints through which security architecture is presented to its stakeholders. The models are starting points to tailor, not standards to adopt whole: each organization should adjust them to its own estate, risks and vocabulary, and record what it changed. C.1 gives a minimal metamodel that links risks, controls and evidence; C.2 the catalogue of shared security services; C.3 the reference zone model and site template; C.4 the security viewpoints; C.5 a crosswalk between the main frameworks; and C.6 the reference security architectures the practice maintains.

<a id="sec_c_1"></a>

## C.1 A Minimal Security Metamodel

Security architecture becomes traceable only when its elements are recorded with stable identifiers and explicit relationships. The metamodel in <a href="#tbl-c-1">Table C.1</a> is the minimum needed to answer the questions the chapters keep returning to: which controls protect a business service, which risks a control treats, which obligations it meets and what evidence shows it works (Sections <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-vocabulary">1.4</a>, <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec_3_1_3">3.1.3</a> and <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-compliance-as-code">22.3</a>). It extends the enterprise metamodel of the *Enterprise Architecture Handbook*’s <a href="#sec_app_c">Appendix C</a> rather than replacing it: business services, applications, data and technology components are the enterprise elements to which security elements attach.

<a id="tbl-c-1"></a>



Table C.1: Minimal security metamodel

| Element | Description | Key relationships |
|:---|:---|:---|
| Business attribute | A property the business needs from a service, such as available, confidential or auditable | Required by a business service; measured by a key risk indicator |
| Asset | Something of value: data, a system, a component, an identity or a process | Supports a business service; exposed to threats; classified |
| Threat scenario | An actor, method and effect against an asset | Targets assets; exploits weaknesses; realized as risk |
| Risk | A threat scenario with an estimated likelihood and impact | Owned by a business owner; treated by controls; accepted by decisions |
| Security service | A reusable capability such as identity and access or key management | Realized by mechanisms; consumed by systems; owned by a team |
| Control | A safeguard with a testable statement | Treats risks; meets obligations; implemented by mechanisms; tested by tests |
| Mechanism | A product, configuration, code or procedure that implements a control | Deployed in components; produces evidence |
| Obligation | A requirement from a law, regulation, standard or contract | Met by controls; applies to a scope |
| Evidence | A record that shows a control operated | Produced by mechanisms or tests; covers a population |
| Exception | An approved departure from a control or standard | Applies to a system; compensated by controls; expires |
| Decision | A recorded architecture or risk decision | Selects options; accepts risks; cited by briefs |



The relationships matter more than the element list. A risk without a treating control or an accepting decision is a gap; a control without an obligation or a risk is a candidate for removal; evidence whose population differs from the control’s scope gives false assurance (<a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-worked-example">Section 22.6</a>).

<a id="sec_c_2"></a>

## C.2 Shared Security Services

The shared security services are the stable layer between risks and products. <a href="#tbl-c-2">Table C.2</a> shows the catalogue as the chapters use it for the reference retailer: eight services, each with an owner and a service level (<a href="../chapters/ch01-security-architecture-foundations.md#sec-foundations-worked-example">Section 1.6</a>). Products change; the services, their owners and their consumers should not change with them.

<a id="tbl-c-2"></a>



Table C.2: Shared security services of the reference retailer

| Service | What it provides | Typical mechanisms | Chapters |
|:---|:---|:---|:---|
| Identity and access | Workforce, customer, partner and workload identities, authentication, federation and authorization | Identity providers, customer identity platform, policy decision points, workload identity | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>–<a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a> |
| Privileged access | Tiered administration, just-in-time elevation, vaulting and session control | Privileged access platform, privileged access workstations, break-glass procedures | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">7</a> |
| Key, certificate and secrets management | Key hierarchies, public key infrastructure, certificates and secrets | Key management services, hardware security modules, private CAs, secrets managers | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a>, <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |
| Secure connectivity | Zones, segmentation, zero trust access, edge protection and egress control | Firewalls, zero trust gateways, service mesh, web application and API protection | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">10</a>, <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a> |
| Platform protection | Secure baselines, hardened images, landing zone guardrails and admission control | Organization policies, image pipelines, admission controllers, endpoint protection | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a>, <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |
| Data protection | Discovery, classification, masking, tokenization and loss prevention | Data discovery, tokenization interfaces, data loss prevention, privacy request service | <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a>, <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| Logging, detection and exposure management | Security telemetry, vulnerability and attack-surface management | Log platform, posture management, vulnerability scanners, attack surface management | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a>, <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a>, <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |
| Backup and cyber recovery | Immutable backups, recovery vault and isolated recovery environment | Backup platform in a separate identity domain, recovery vault, clean room | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> |



At the start of the book, four of these services were covered by two or three overlapping products each, and secrets management and data discovery had neither a product nor an owner (<a href="../chapters/ch01-security-architecture-foundations.md#sec-what-security-architecture-is">Section 1.1</a>). Mapping products to services in this way is also the basis of tool rationalization (<a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec_23_4_2">Section 23.4.2</a>).

<a id="sec_c_3"></a>

## C.3 Reference Zone Model and Site Template

Zones group systems with similar risk, function and trust, separated by enforcement points that allow only defined flows (<a href="../chapters/ch11-network-security-architecture.md#sec-segmentation">Section 11.1</a>). <a href="#tbl-c-3">Table C.3</a> gives a reference zone model for data centres and clouds; <a href="#tbl-c-4">Table C.4</a> the site template for stores and distribution centres. Both are logical: a zone may be a network segment, a cloud account or project, a cluster namespace or an identity domain, and enforcement may be a firewall, a security group, a network policy or a policy enforcement point.

<a id="tbl-c-3"></a>



Table C.3: Reference zone model for data centres and clouds

| Zone | Contents | Main controls |
|:---|:---|:---|
| Internet edge | Content delivery, web application and API protection, public endpoints | DDoS protection, origin authentication, edge configuration as code |
| Public services | Internet-facing applications and APIs | Gateway policy, authentication, rate limits |
| Internal applications | Back-office and internal services | Zero trust access, service-to-service authorization |
| Data | Databases, data platform and object storage | Private endpoints, data access policies, encryption with managed keys |
| Payment | Systems in or connected to the cardholder data environment | Segmentation validated by testing, dedicated keys and hardware security modules |
| Partner connections | Connections to suppliers, carriers and marketplaces | Connection zones, API gateways, mutual TLS |
| Management | Administrative interfaces and tooling | Privileged access workstations, just-in-time access, separate identity tier |
| Security tooling and log archive | Security services and immutable logs | Separate accounts, restricted administration, organization policies |
| Recovery | Backup platform and recovery vault | Separate identity domain, immutability, two-person changes |



<a id="tbl-c-4"></a>



Table C.4: Reference site template for stores and distribution centres

| Segment | Contents | Main controls |
|:---|:---|:---|
| Payment terminals | Validated point-to-point encryption terminals and their management | Device certificates and network access control; no other device types |
| Tills and store servers | Locked-down till image, store servers and their local services | Tiered administration; reimaging from a central image |
| Staff devices | Handhelds, back-office PCs and store staff laptops | Device posture; zero trust access through the enclave gateway |
| Building and facilities | Building management, refrigeration and energy controllers | One-way monitoring; supplier access through the gateway only |
| Cameras and IoT | Camera recorders, sensors, signage and other connected devices | No internet reachability; default credentials replaced |
| Distribution centre OT | Supervisory, control, safety and automation zones with an OT DMZ (distribution centres only) | Zones and conduits by <span data-source="iec-62443">IEC 62443</span> security level; separate management domain |
| Guest and public | Guest Wi-Fi and public devices | Internet only; isolated from all other segments |



Stores use the first five segments and guest access; distribution centres add the OT zones of <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-worked-example">Section 18.6</a>. Every segment is reached from the central estate only through the site’s enclave gateway, and each site can trade offline within its tolerance when the gateway loses its connection (Sections <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-worked-example">10.6</a> and <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_3_5">18.3.5</a>).

<a id="sec_c_4"></a>

## C.4 Security Viewpoints

A viewpoint defines what a view shows, for whom and to answer which concern. <a href="#tbl-c-5">Table C.5</a> lists the viewpoints most often used in security architecture. Each is best maintained as a projection of the repository and the control framework rather than as a separately drawn diagram, so that it stays current.

<a id="tbl-c-5"></a>



Table C.5: Security viewpoints

| Viewpoint | Stakeholders | Concerns addressed | Contents | Chapters |
|:---|:---|:---|:---|:---|
| Business attribute profile | Business owners, board | What the business needs protected and how well | Attributes, targets, measures per service | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a>, <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">3</a> |
| Risk and treatment | Risk owners, CISO | Which risks matter and how they are treated | Scenarios, loss ranges, options, decisions | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a> |
| Trust boundary | Architects, engineers | Where trust changes and how it is enforced | Zones, identities, enforcement points, flows | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">10</a>, <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a> |
| Attack path | Security architects, red team | How an attacker reaches crown jewels | Identities, permissions, hosts, choke points | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a>, <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">7</a> |
| Identity and access | Identity architects, auditors | Who and what can do what | Populations, providers, trusts, roles, privileges | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>–<a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a> |
| Data protection | Data owners, privacy officer | Where sensitive data is and how it is protected | Data stores, classes, flows, keys, copies | <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a>, <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| Cryptographic | Crypto centre of excellence | Which algorithms and keys are used where | Inventory, profiles, hierarchies, migration status | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |
| Control coverage | Compliance, internal audit | Which controls cover which scope and obligations | Controls, mappings, test results, exceptions | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| Recovery | Business continuity, executives | How services recover after a destructive attack | Dependencies, sequence, objectives, test results | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> |
| Security posture | Board, executives | Whether the architecture is improving | Key risk indicators, trends, roadmap status | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a> |



<a id="sec_c_5"></a>

## C.5 Framework Crosswalk

The frameworks the chapters use answer different questions: SABSA how to derive security from business needs, <span data-source="nist-csf-2">NIST CSF 2.0</span> which outcomes to achieve and report, <span data-source="iso-iec-27001">ISO/IEC 27001</span> how to run a certifiable management system with the controls of ISO/IEC 27002, and the <span data-source="cis-controls-8-1">CIS Controls</span> which safeguards to implement first (<a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>). <a href="#tbl-c-6">Table C.6</a> relates them by architecture topic. It is an orientation aid built from the frameworks’ own structure, not an official mapping; the published informative references of each framework remain the authority, and the common control framework records the mapping actually used (<a href="../chapters/ch05-security-requirements-and-control-design.md#sec-control-catalogues">Section 5.3</a>).

<a id="tbl-c-6"></a>



Table C.6: Crosswalk between frameworks by architecture topic

| Topic | NIST CSF 2.0 | <span data-source="iso-iec-27002">ISO/IEC 27002:2022</span> | CIS Controls v8.1 | Chapters |
|:---|:---|:---|:---|:---|
| Governance, policy and roles | GV.OC, GV.RR, GV.PO, GV.OV | 5.1–5.4 | — | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-architecture-practice">2</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| Risk management | GV.RM, ID.RA | 5.7 (threat intelligence) and ISO/IEC 27005 | — | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a> |
| Asset inventory | ID.AM | 5.9 | 1, 2 | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a>, <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a>, <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a> |
| Identity, authentication and access | PR.AA | 5.15–5.18, 8.2, 8.5 | 5, 6 | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>–<a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a> |
| Data protection and classification | PR.DS | 5.12, 5.34, 8.11, 8.12 | 3 | <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a>, <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| Cryptography | PR.DS | 8.24 | 3 | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">15</a> |
| Secure configuration and platforms | PR.PS | 8.9, 8.19 | 4 | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a>, <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |
| Vulnerability management | ID.RA, PR.PS | 8.8 | 7 | <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |
| Network security | PR.IR | 8.20–8.22 | 12, 13 | <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a> |
| Application security | PR.PS | 8.25–8.28 | 16 | <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a> |
| Suppliers and cloud services | GV.SC | 5.19–5.23 | 15 | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a>, <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a> |
| Logging and monitoring | DE.CM, DE.AE | 8.15, 8.16 | 8, 13 | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> |
| Backup and recovery | PR.DS, RC.RP | 8.13, 5.29, 5.30 | 11 | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> |
| Incident response | RS.MA, RS.AN, RS.CO, RS.MI | 5.24–5.28 | 17 | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| Awareness and personnel | PR.AT | 6.1–6.8 | 14 | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| Testing and assurance | ID.IM | 5.35, 5.36, 8.29 | 18 | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |



SABSA does not appear as a column because it is a method rather than a control set: its contextual and conceptual layers produce the business attribute profiles, its logical layer the security services of <a href="#tbl-c-2">Table C.2</a>, and its physical and component layers the mechanisms recorded in the control framework (<a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-sabsa-in-depth">Section 3.1</a>). The *Enterprise Architecture Handbook*’s <a href="#sec_app_c">Appendix C</a> crosswalks the enterprise architecture frameworks; this table complements it for security.

<a id="sec_c_6"></a>

## C.6 Reference Security Architectures

A reference security architecture is a reusable design for a recurring type of system or initiative, with its threats, controls, patterns and the evidence expected (<a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-reference-security-architectures">Section 3.5</a>). The reference retailer published four reference architectures in the first year of its practice, which covered about 70% of tier 1 and tier 2 reviews (Sections <a href="../chapters/ch02-security-architecture-practice.md#sec-practice-worked-example">2.6</a> and <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-frameworks-worked-example">3.6</a>). <a href="#tbl-c-7">Table C.7</a> lists the types of reference architecture that the chapters describe; a practice should start with the few that cover most of its initiatives and add others when review demand shows the need.

<a id="tbl-c-7"></a>



Table C.7: Types of reference security architecture

| Reference architecture | Scope | Main patterns | Chapters |
|:---|:---|:---|:---|
| Internet-facing application | Web and mobile front ends, APIs and their edge | Back end for front end, gateway enforcement, content security policy, bot defence | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>, <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a>, <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a> |
| Cloud workload on the landing zone | Services in accounts or projects under organization policies | Workload identity, private endpoints, managed keys, admission control | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a>, <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a>, <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |
| SaaS adoption | Software-as-a-service applications and their integrations | Single sign-on and <span data-source="rfc-7643">SCIM</span>, posture management, integration governance, independent backup | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a>, <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a> |
| Data product and analytics | Data products, data platform zones and analytical access | Classification, purpose-based access, pseudonymization, clean rooms | <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a>, <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| Store and distribution-centre site | Site networks, tills, terminals, OT and devices | Site template, enclave gateway, offline trading, zones and conduits | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">10</a>, <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a>, <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a> |
| Partner and supplier integration | APIs, file transfers and remote access for third parties | Connection zones, partner authentication, zero trust supplier access | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">7</a>, <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-partner-identity">8</a>, <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">19</a> |
| AI application and agent | Model gateway, retrieval and tool use | Curated indexes, tool gateway with delegated tokens, guardrails, sandboxing | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> |
| Recovery for an important service | Backups, vault and recovery environment | Separate recovery identity, immutable copies, clean room, tested sequence | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> |

---

← [Appendix B — Security Architecture Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — Security Architecture Review Checklist](appendix-d-review-checklist.md) →
