← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Security Architecture Artifact Schemas](appendix-b-artifact-schemas.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Security Cases on the Reference Scenario

The chapters develop the reference retailer’s security architecture one concern at a time, in the examples of each section and the worked example at the end of each chapter. This appendix assembles those steps into cases that cross chapters. A.1 describes the reference organization and its security architecture as they stand at the end of the book; A.2 follows one risk, store ransomware, from the board’s appetite to the controls and the recovery test; A.3 to <a href="#sec_a_5">A.5</a> show the architecture at work in an acquisition, in the protection of the online checkout and in a change of regulation; A.6 collects the canonical security facts that the chapters share; and A.7 indexes the worked examples and their failure scenarios. Figures, measures and dates are illustrative: they come from the narrative of the chapters and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the architecture trilogy. It sells through about 180 own stores, 40 more after the acquisition of a regional competitor, a web shop, a mobile app, a contact centre and a marketplace channel. It runs about 150 applications, four distribution centres, a primary cloud provider and a remaining data centre that it is leaving. Its online ordering takes about 38,000 orders on a normal day and about 190,000 on Black Friday. Peaks reach 800 orders a minute. Six important business services carry impact tolerances that the board set to meet the NIS2 continuity duties (Article 21): online ordering (4 hours), store sales and payment (2 hours, with tills that trade offline), click and collect, customer refunds, store replenishment and supplier payment. As the provider of an online marketplace it is an important entity under <span data-source="eu-directive-2022-2555">NIS2</span> (<a href="../chapters/ch05-security-requirements-and-control-design.md#sec-controls-worked-example">Section 5.6</a>).

**Starting point.** At the start of the book the retailer owned 27 security products and no catalogue of security services. In one year it suffered a card-skimming script on a marketing page, credential stuffing against customer accounts and a failed audit of privileged access (<a href="../chapters/ch01-security-architecture-foundations.md#sec-foundations-worked-example">Section 1.6</a>). Its security team of 14 people worked mostly in operations.

**Practice.** A chief security architect and three domain security architects — identity and access, cloud and platform, and stores and operational technology — sit in the architecture practice with a dotted line to the CISO. They run eight security architecture services, with 22 security champions in delivery teams, and review designs in the weekly architecture design authority by risk tier (Sections <a href="../chapters/ch02-security-architecture-practice.md#sec-security-practice-roles">2.2</a> and <a href="../chapters/ch02-security-architecture-practice.md#sec-practice-worked-example">2.6</a>). The mandate, from the CIO and the CISO, covers standards, tier 1 and tier 2 designs and all exceptions.

**Architecture.** Nine security principles and eight shared security services organize the design (<a href="../chapters/ch01-security-architecture-foundations.md#sec-foundations-worked-example">Section 1.6</a>). SABSA attribute profiles describe the six important services, <span data-source="nist-csf-2">NIST CSF 2.0</span> profiles report to the board and <span data-source="iso-iec-27001">ISO/IEC 27001</span> certifies online ordering and the shared platforms (<a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-frameworks-worked-example">Section 3.6</a>). A common control framework of 180 controls, held as data, maps to <span data-source="pci-dss-4-0-1">PCI DSS</span> v4.0.1, NIS2, ISO/IEC 27001, <span data-source="eu-regulation-2016-679">GDPR</span>, the Cyber Resilience Act, the <span data-source="eu-regulation-2024-1689">AI Act</span> and contractual requirements (Sections <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-controls-worked-example">5.6</a> and <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape">22.2</a>). Identity is the primary boundary: one workforce identity provider, phishing-resistant sign-in, externalized authorization, just-in-time privilege, one customer identity and owned workload identities (Part II). Platforms carry most controls: a site template for stores and distribution centres, a landing zone with preventive guardrails, hardened images and admission policies, and service templates for applications (Parts III and IV). A cyber recovery vault and a tested minimum viable company protect the important services when prevention fails (<a href="../chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example">Section 21.6</a>).

**Governance and measures.** A six-page security policy approved by the board risk committee, 31 standards, an exception process with expiry and compensating controls, and a one-page board scorecard of eight key risk indicators govern the architecture (Sections <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-policy-architecture">22.1</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-exceptions-risk-acceptance">22.4</a> and <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-metrics">23.1</a>). A three-year roadmap of 14 initiatives in five themes evolves it (<a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-worked-example">Section 23.6</a>).

<a id="sec_a_2"></a>

## A.2 Following One Risk from the Board to the Recovery Test

**The risk.** Ransomware that stops the stores is the retailer’s largest quantified cyber risk. The risk analysis of <a href="../chapters/ch04-security-risk-engineering.md#sec-risk-worked-example">Section 4.6</a> estimated a 90th-percentile annual loss of about 21 million euros against a tolerance of 8 million. The attack path was clear: a supplier’s remote-access tool with a shared local administrator account reached store servers, store servers shared credentials with central systems, and the same administrators could change the backups.

**The design decision.** Of the options compared, the retailer chose a combination: supplier access through a zero trust gateway, tiered administration of store servers, a separate identity domain for backup administration and immutable backups. It cost about 2.3 million euros and reduced the estimated 90th-percentile loss to about 5 million (<a href="../chapters/ch04-security-risk-engineering.md#sec-risk-worked-example">Section 4.6</a>). The design rule that no credential may reach more than one important service became one of six risk-derived design rules.

**The controls in each domain.**

<a id="tbl-a-1"></a>



Table A.1: Controls that treat the store ransomware risk

| Step | Control | Chapter |
|:---|:---|:---|
| Remove standing privilege | Just-in-time, ticket-linked elevation for store support staff, up to four hours; standing assignments 1,180 → 64 | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-worked-example">7.6</a> |
| Govern supplier access | 31 suppliers moved from VPN to the zero trust gateway; later, revocation of a managed service provider tested in 9 minutes | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-third-party-access">7.5</a>, <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-concentration-fourth-party">19.3</a> |
| Contain the store | Store and distribution-centre site template with segmented zones; refunds and price changes fail closed offline | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-worked-example">10.6</a>, <a href="../chapters/ch11-network-security-architecture.md#sec-network-worked-example">11.6</a> |
| Harden endpoints | Endpoint detection on store systems as a condition of the CFO’s risk acceptance for store payments | <a href="../chapters/ch01-security-architecture-foundations.md#sec-foundations-worked-example">1.6</a> |
| Separate recovery | Backup administration in its own identity domain with hardware keys; compliance-mode retention of 35 days | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery">21.2</a> |
| Recover cleanly | Cyber recovery vault in a separate cloud organization, isolated recovery environment, escrowed keys | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example">21.6</a> |



**The test.** The first recovery exercise was blocked for about nine hours because the order database’s customer-managed key had not been escrowed to the vault; key escrow became automatic at key creation, with a daily check. The second exercise restored the minimum viable company in about 22 hours, against about five days before the vault (<a href="../chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example">Section 21.6</a>). Store restoration from the vault takes about 1 hour 40 minutes (<a href="../chapters/ch04-security-risk-engineering.md#sec-risk-worked-example">Section 4.6</a>).

**The measure.** Measured recovery time of the minimum viable company is one of the eight board indicators. In the roadmap of <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-worked-example">Section 23.6</a> the estimated 90th-percentile loss from store ransomware falls from about 6 million to about 4 million euros. The same chapter shows why the indicators matter: a privileged access initiative reported all milestones green while identities with a path to domain administration grew from 37 to 58, because cloud roles created during the data-centre exit carried directory synchronization rights. Since then a roadmap item is green only if its indicators are in range.

<a id="sec_a_3"></a>

## A.3 Securing an Acquisition End to End

**Context.** The retailer acquired a regional competitor with 40 stores, about 46 applications and a security team of three; integration was planned over 24 months in three tranches (<a href="../chapters/ch02-security-architecture-practice.md#sec-practice-worked-example">Section 2.6</a>).

**Before close.** Security due diligence started four months before signing. Exposed services (14, two of them remote desktop) and nine leaked credentials were closed before close as a condition of the deal. Endpoint detection coverage on the acquired estate went from 61% to 99% within three weeks of close (<a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-worked-example">Section 19.6</a>).

**Day 1.** A connection zone with nine permitted flows and a one-way trust to three acquirer applications connected the two estates. The acquired estate was measured against 18 critical standards in 30 days, giving 11 remediation items and three bridging controls (Sections <a href="../chapters/ch02-security-architecture-practice.md#sec-practice-worked-example">2.6</a> and <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-worked-example">19.6</a>). A privileged password reset hit an undiscovered service account of the price and promotion distribution service, and 40 acquired stores showed old prices for about four hours; service-account discovery now precedes any mass reset.

**Integration.** Three workforce directories and 11 trust and synchronization relationships became one identity provider; the acquired directory was switched off in month 23 of the integration and leaver processing fell from three days to 22 minutes (<a href="../chapters/ch06-identity-architecture.md#sec-identity-worked-example">Section 6.6</a>). Of 1.4 million acquired customer accounts, 380,000 overlapped with the retailer’s 5.8 million; wrapped password hashes avoided forced resets and 71% of the overlaps were linked, with 27 fraudulent link attempts found and reversed (<a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-identity-worked-example">Section 8.6</a>). The flat networks of the acquired stores were rebuilt on the site template with network access control and validated point-to-point encryption, removing about 2,300 devices from <span data-source="pci-dss-4-0-1">PCI DSS</span> scope (<a href="../chapters/ch11-network-security-architecture.md#sec-network-worked-example">Section 11.6</a>).

**Cost.** The first six months of security integration cost about 1.3 million euros with a temporary team of eight (<a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-worked-example">Section 19.6</a>).

<a id="sec_a_4"></a>

## A.4 Protecting the Online Checkout

The checkout is the system that both the architecture trilogy and this book follow most closely. Its protection crosses almost every chapter:

- **Identity.** Customers sign in through the customer identity platform, with passkeys used in 46% of sign-ins; account takeover fell by 87% (<a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-identity-worked-example">Section 8.6</a> and <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>). The web checkout uses a back end for front end; tokens for payment and administration live five minutes; the mobile app uses <span data-source="rfc-9449">DPoP</span> (<a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>).
- **Authorization.** Order, refund and pricing decisions are externalized to policy decision points, with refunds above 250 euros requiring a second approval and refunds never exceeding the original payment (Chapters <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">7</a> and <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a>).
- **Workload identity.** The order service replaced 23 static secrets with workload identity and short-lived certificates (<a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-identity-worked-example">Section 9.6</a>).
- **Runtime.** The checkout platform moved from 41 container images with 312 critical vulnerabilities to six hardened images, admission control and nodes replaced every 14 days (<a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-worked-example">Section 13.6</a>).
- **Data.** The order database and the customer data product use customer-managed keys; card data is tokenized at the payment provider, with detokenization for refunds rate-limited (Chapters <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a> and <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a>).
- **Payment page.** Scripts on the payment page fell from 47 to 9, under a nonce-based content security policy, subresource integrity and a synthetic browser that checks the page every 15 minutes (<a href="../chapters/ch17-application-and-api-security.md#sec-appsec-worked-example">Section 17.6</a>).
- **Edge.** A web application and API protection service with always-on DDoS protection absorbed a layer 7 attack of 1.2 million requests per minute on search (<a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). External TLS is 63% hybrid post-quantum after the first year of the migration plan (<a href="../chapters/ch15-cryptography-and-key-management.md#sec-crypto-worked-example">Section 15.6</a>).
- **Recovery.** Online ordering has its own regional cells and staged deployments; its core range for home delivery is part of the minimum viable company (<a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">Chapter 21</a>).

<a id="sec_a_5"></a>

## A.5 Responding to a Change in Regulation

**Context.** In the same period, the retailer became an important entity under <span data-source="eu-directive-2022-2555">NIS2</span>, prepared for the Cyber Resilience Act as a producer of 23 own-brand products with digital elements, and deployed two high-risk AI systems in human resources under the <span data-source="eu-regulation-2024-1689">AI Act</span> (Sections <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-controls-worked-example">5.6</a>, <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-frameworks-regulation">20.4</a> and <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape">22.2</a>).

**One control set.** Instead of a project per regulation, each new obligation was mapped to the common control framework (<a href="../chapters/ch05-security-requirements-and-control-design.md#sec-controls-worked-example">Section 5.6</a>). The framework moved to an <span data-source="nist-oscal">OSCAL</span> catalogue with component definitions for the landing zone, the identity provider and the service templates; 155 of 180 controls are tested automatically, and evidence is stored once in an immutable evidence store with views for each audience (<a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-compliance-as-code">Section 22.3</a>). One reporting decision tree, shared by the security operations centre and the data protection officer, decides which incident goes to which authority (<a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape">Section 22.2</a>).

**Effect.** Automated evidence rose from 74% to 86%, preparation for the <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment fell from nine to four weeks, and a NIS2 supervisory questionnaire that had taken six weeks was answered in eight working days (<a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-worked-example">Section 22.6</a>). The failure scenario of the same section is a warning about populations: the multi-factor authentication test covered only federated applications and missed 11 administrator accounts in a legacy finance application that still used passwords alone. Tests now compare their population with the full inventory.

<a id="sec_a_6"></a>

## A.6 Canonical Security Facts

The chapters share the facts in <a href="#tbl-a-2">Table A.2</a>. New examples that use the reference retailer should remain consistent with them. Facts inherited from the *Enterprise Architecture Handbook* are marked EA.

<a id="tbl-a-2"></a>



Table A.2: Canonical security facts of the reference retailer

| Area | Fact | Value | Section |
|:---|:---|:---|:---|
| Organization | Stores and sites | ~180 own stores + 40 acquired; 4 distribution centres | <a href="../chapters/ch01-security-architecture-foundations.md#sec-foundations-worked-example">1.6</a>, <a href="../chapters/ch18-ot-stores-and-iot.md#sec-zones-conduits">18.2</a> |
| Organization | Applications | ~150; 23 support important business services | EA |
| Organization | Important business services | 6; tolerances online ordering 4 h, store sales 2 h with offline tills | EA, <a href="../chapters/ch01-security-architecture-foundations.md#sec-foundations-worked-example">1.6</a> |
| Practice | Security architects | Chief + 3 domain architects; 22 champions at 10% of their time | <a href="../chapters/ch02-security-architecture-practice.md#sec-practice-worked-example">2.6</a> |
| Practice | Review lead time | Tier 1 from 4 weeks to 6 days; 88% reviewed before implementation | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-design-authority">2.4</a>, <a href="../chapters/ch02-security-architecture-practice.md#sec-practice-worked-example">2.6</a> |
| Practice | Security debt | 63 items from 9 root causes → 29 after 18 months | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-architecture-debt">2.5</a> |
| Frameworks | Controls | 142 (61% automated evidence) → 171 → 180; 155 tested automatically | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-frameworks-worked-example">3.6</a>, <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-controls-worked-example">5.6</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-compliance-as-code">22.3</a> |
| Frameworks | <span data-source="iso-iec-27001">ISO/IEC 27001</span> | Online ordering + platforms; certified in month 14 | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-frameworks-worked-example">3.6</a> |
| Risk | Store ransomware | P90 loss 21 M EUR → 5 M after option C (cost 2.3 M); tolerance 8 M | <a href="../chapters/ch04-security-risk-engineering.md#sec-risk-worked-example">4.6</a> |
| Risk | Domain-admin paths | 2,140 identities → 37 in 9 months; 58 after the data-centre exit, then corrected | <a href="../chapters/ch04-security-risk-engineering.md#sec-attack-paths">4.4</a>, <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-worked-example">23.6</a> |
| Identity | Workforce | ~16,500 identities, ~13,800 people (~7,200 employees); 108 applications federated | <a href="../chapters/ch06-identity-architecture.md#sec-identity-worked-example">6.6</a> |
| Identity | Phishing-resistant sign-in | 93% of sign-ins after 18 months | <a href="../chapters/ch06-identity-architecture.md#sec-authentication-assurance">6.2</a> |
| Identity | Roles | 1,370 application roles → 214 business roles + 96 rules | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-models">7.1</a> |
| Identity | Privilege | 42 privileged access workstations; 1,900 credentials vaulted | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-privileged-access">7.4</a> |
| Identity | Customers | ~7.2 M customer accounts (<a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_8">5.8</a> M + 1.4 M acquired); passkeys 34% of active customers, 46% of sign-ins | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-identity-worked-example">8.6</a>, <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-worked-example">14.6</a> |
| Identity | Non-human identities | ~9,400 (31% unowned, 2,300 removed); workload certificates 24 h | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-non-human-identity-inventory">9.1</a>, <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-identity-worked-example">9.6</a> |
| Zero trust | Devices | ~2,600 laptops, 2,900 handhelds, 900 back-office PCs, ~1,600 payment terminals | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-device-trust">10.3</a> |
| Zero trust | Store access | Badge + PIN per shift; gateway cache 4 h; 140 test scenarios | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-worked-example">10.6</a> |
| Network | Firewall rules | 7,400 rules; 2,800 unused removed, 340 broad rules narrowed | <a href="../chapters/ch11-network-security-architecture.md#sec-segmentation">11.1</a> |
| Network | Cardholder data environment | 2,300 devices out of scope; 7 months; ~1.1 M EUR | <a href="../chapters/ch11-network-security-architecture.md#sec-network-worked-example">11.6</a> |
| Cloud | Guardrails | 21 preventive policies; 52 detective rules (18 auto-remediating) | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-worked-example">12.6</a> |
| Platform | Images | Server 17 → 4, container 41 → 6; critical internet-facing fix 41 → 6 days | <a href="../chapters/ch13-platform-and-workload-security.md#sec-hardening-immutable">13.1</a> |
| Data | Customer data copies | 37 → 6; direct-identifier readers ~140 → 12; ~0.8 M EUR | <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-worked-example">14.6</a> |
| Cryptography | Inventory | ~38,000 certificates; 1,260 cloud keys | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-crypto-inventory-agility">15.1</a> |
| Cryptography | Post-quantum plan | 3 phases to 2031; ~1.4 M EUR over 6 years; 63% external TLS hybrid in year 1 | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-crypto-worked-example">15.6</a> |
| Privacy | Data subject requests | ~1,900 erasure + 700 access per month; median 41 → 6 days | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-worked-example">16.6</a> |
| Applications | APIs | ~1,100 (96 public, 140 partner) | <a href="../chapters/ch17-application-and-api-security.md#sec-api-security-architecture">17.2</a> |
| Applications | Payment page | Scripts 47 → 9; ~3 months; ~180 k EUR | <a href="../chapters/ch17-application-and-api-security.md#sec-appsec-worked-example">17.6</a> |
| OT | Largest distribution centre | 60 AMRs; 27 direct IT-to-PLC paths → 0; ~1.6 M EUR | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-worked-example">18.6</a> |
| Third parties | Suppliers | ~2,400 active; ~60 critical, 210 high | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture">19.1</a> |
| Third parties | Acquisition Day 1 | EDR 61% → 99% in 3 weeks; ~1.3 M EUR in 6 months | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-worked-example">19.6</a> |
| AI | AI systems | 47 inventoried; 3 approved models; AI platform as fifth shared platform | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-threat-landscape">20.1</a>, <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-securing-models-retrieval">20.2</a> |
| AI | Customer assistant | 4 tools; ~450 k EUR; resolves ~34% of order contacts | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-worked-example">20.6</a> |
| Resilience | Recovery vault | MVC in ~22 h vs ~5 days; ~1.9 M EUR + ~420 k EUR per year | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example">21.6</a> |
| Governance | Evidence | Automated 74% → 86%; <span data-source="eu-directive-2022-2555">NIS2</span> questionnaire 6 weeks → 8 working days | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-worked-example">22.6</a> |
| Governance | Exceptions | ~140 open after year 1; 61% closed by pattern compensating controls | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-exceptions-risk-acceptance">22.4</a> |
| Measures | Board scorecard | 8 key risk indicators; independent CSF assessment every second year | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-metrics">23.1</a>, <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-maturity-assessment">23.2</a> |
| Measures | Tools | 27 → 16 over 3 years; ~1.1 M EUR per year saved | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-modernizing-legacy-security">23.4</a> |
| Roadmap | Three-year plan | 14 initiatives, 5 themes, ~11.5 M EUR | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-worked-example">23.6</a> |



<a id="sec_a_7"></a>

## A.7 Case Index

Each chapter ends with a worked example that applies its content to the retailer and records what went wrong. <a href="#tbl-a-3">Table A.3</a> lists them with their failure scenarios, so that a reader can find a case by the decision it illustrates or by the kind of failure it teaches.

<a id="tbl-a-3"></a>



Table A.3: Worked examples and failure scenarios

| Section | Worked example | Failure scenario and lesson |
|:---|:---|:---|
| <a href="../chapters/ch01-security-architecture-foundations.md#sec-foundations-worked-example">1.6</a> | Scoping security architecture | Customer-service store tools left out of scope; data sensitivity added as a scoping criterion |
| <a href="../chapters/ch02-security-architecture-practice.md#sec-practice-worked-example">2.6</a> | Standing up the practice after the acquisition | A champion-approved API exposed without the gateway; departures named explicitly and champion approvals sampled monthly |
| <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-frameworks-worked-example">3.6</a> | A target profile for important services | Tier 4 targets everywhere gave a roadmap three times the budget; targets above Tier 3 need an attribute-based rationale |
| <a href="../chapters/ch04-security-risk-engineering.md#sec-risk-worked-example">4.6</a> | Quantifying store ransomware risk | A supplier monitoring tool used one shared local administrator account; local accounts added to path analysis |
| <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-controls-worked-example">5.6</a> | One control set for <span data-source="pci-dss-4-0-1">PCI DSS</span>, <span data-source="eu-directive-2022-2555">NIS2</span> and ISO 27001 | Log collection missed the payment terminal management segment; coverage tested against the inventory |
| <a href="../chapters/ch06-identity-architecture.md#sec-identity-worked-example">6.6</a> | Consolidating three workforce directories | A merchandising SaaS kept 30-day sessions after leavers were disabled; automated leaver tests and <span data-source="rfc-7643">SCIM</span> or shared-signals revocation |
| <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-worked-example">7.6</a> | Removing standing privilege from store systems | The privileged access platform’s certificate expired on a sales Saturday; 50 minutes without elevation; regional break-glass |
| <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-identity-worked-example">8.6</a> | Merging customer accounts | 27 fraudulent account links through unverified emails; proof of email control at linking |
| <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-identity-worked-example">9.6</a> | Secretless access from the order service | An agent upgrade stopped certificate renewal; ~35 minutes of failed orders; alerts at the first missed renewal |
| <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-worked-example">10.6</a> | Zero trust access for store staff | A Saturday policy release cut stock access in 30 stores for 40 minutes; rules tested against signal freshness |
| <a href="../chapters/ch11-network-security-architecture.md#sec-network-worked-example">11.6</a> | Segmenting the cardholder data environment | A signage player on a terminal port; access control on all ports, weekly terminal inventory comparison |
| <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-worked-example">12.6</a> | Guardrails for the second migration wave | Auto-remediation made product images private for 25 minutes; notify mode for new rules |
| <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-worked-example">13.6</a> | A hardened runtime for checkout | A root debug image passed the pipeline in warn mode and was rejected at admission on a peak day |
| <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-worked-example">14.6</a> | Protecting the customer data product | A legacy service account let ~18,000 customers without consent be emailed; consent filter in views |
| <a href="../chapters/ch15-cryptography-and-key-management.md#sec-crypto-worked-example">15.6</a> | A post-quantum migration plan | Hybrid key exchange broke ~300 older handhelds in 40 stores; device lab and canary stores |
| <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-worked-example">16.6</a> | Deletion across 150 applications | Shared household emails deleted 23 other customers’ loyalty data; verified account identifiers and a soft-delete hold |
| <a href="../chapters/ch17-application-and-api-security.md#sec-appsec-worked-example">17.6</a> | Controlling payment-page scripts | A content security policy directive blocked one issuer’s 3DS challenge; report-only for new directives |
| <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-worked-example">18.6</a> | Securing warehouse automation | An IT endpoint policy rebooted HMIs and stopped the sorter for ~50 minutes; OT excluded from IT tooling |
| <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-worked-example">19.6</a> | Day-1 security for the acquired chain | A privileged reset broke price distribution to 40 stores; service-account discovery before resets |
| <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-worked-example">20.6</a> | Securing the customer service assistant | An unlabelled staff guide leaked goodwill codes (~38 k EUR); mandatory audience labels |
| <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example">21.6</a> | A cyber recovery vault | An unescrowed database key blocked recovery for ~9 hours; escrow at key creation |
| <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-worked-example">22.6</a> | One evidence model | The MFA test population missed 11 password-only administrator accounts; populations compared with the inventory |
| <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-worked-example">23.6</a> | A three-year roadmap | A green initiative while domain-admin paths grew from 37 to 58; green only if indicators are in range |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Security Architecture Artifact Schemas](appendix-b-artifact-schemas.md) →
