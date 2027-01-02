← [18. Operational Technology, Stores and IoT](ch18-ot-stores-and-iot.md) · [Contents](../../README.md) · [20. Security Architecture for AI Systems](ch20-security-architecture-for-ai-systems.md) →

<a id="sec-third-party-ecosystem"></a>

# 19. Third-Party and Ecosystem Security

No retailer operates alone. Suppliers ship goods and exchange orders, carriers deliver parcels, payment providers take money, marketplaces sell on the retailer’s behalf, loyalty partners share members, cloud and SaaS providers run much of the technology, and integrators and managed service providers maintain what remains. Every one of these relationships extends the organization’s attack surface into someone else’s environment, and several of the largest incidents of recent years started at a supplier: a compromised managed service provider, a breached file transfer product, a faulty update that stopped thousands of organizations at once. Third-party and ecosystem security architecture decides how the organization knows its third parties, how much it trusts each, how they connect, what it requires of them, how it detects when they fail, and how it absorbs entire organizations through acquisitions. The *Solutions Architecture Handbook* covers supplier security for one solution in [Section 13.8](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_8); the *Enterprise Architecture Handbook* covers third-party and supply chain risk at enterprise level in [Section 15.2.5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec_15_2_5) and the planning of acquisition integration in [Chapter 16](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions). This chapter covers the shared architecture that makes those plans secure.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can list which suppliers have access to which systems and data.
> - Supplier assessments are questionnaires that nobody reads, sent to every supplier regardless of risk.
> - SaaS services and their integrations are adopted by business teams without security involvement.
> - Several important business services depend on the same few providers, and nobody has planned for their failure.
> - An acquisition is coming, and the security plan for Day 1 is still a blank page.

> [!TIP]
>
> ### Key Takeaway
>
> Tier third parties by the access and dependency they represent, and spend assurance effort accordingly; connect them through a few controlled patterns rather than bespoke links; govern SaaS and its integrations as part of the estate; map suppliers and their own suppliers to important services to find concentration; make contracts, audit rights and monitoring work together; and treat acquisitions as the largest third-party onboarding of all, with a Day-1 baseline ready before the deal closes.

<a id="sec-third-party-risk-architecture"></a>

## 19.1 Third-Party Risk Architecture

Third-party risk management is often run as a procurement process. Third-party risk architecture adds the technical view: what each third party can reach, how it connects, what software it supplies, and how access ends when the relationship does. <a href="#fig-19-1">Figure 19.1</a> shows third-party tiers and the controls each receives.



<a id="fig-19-1"></a>

![Third-party tiers and the controls each receives](../../assets/diagrams/rendered/ch19-tiering.png)

*Figure 19.1: Third-party tiers and the controls each receives*



<a id="sec_19_1_1"></a>

### 19.1.1 Third-Party Inventory and Tiering

**Definition.** A third-party inventory records every external organization that provides services, software, data or access to the organization; tiering assigns each to a risk tier that determines the controls and assurance it requires.

**Purpose.** It concentrates effort on the third parties whose failure or compromise would matter most.

**What it includes.** Third parties from procurement, contracts, accounts payable, identity systems and network connections, reconciled into one list. Attributes such as services provided, data accessed, systems connected, important business services supported and contract owner. Tiers based on access, data sensitivity and business dependency, for example critical, high, moderate and low. Links to the application repository and the data inventory (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Owners for each relationship.

**Why it is needed.** Large retailers have thousands of suppliers. Treating them all alike either overwhelms the assessment team or leaves critical suppliers with the same light checks as a stationery vendor.

Tiering should rest on facts the organization can observe rather than on supplier self-declarations. Network connections, identity accounts, API clients and data flows show which suppliers actually reach systems and data, and they often reveal suppliers that procurement does not know about, such as subcontractors of an integrator with their own accounts.

<a id="sec_19_1_2"></a>

### 19.1.2 Proportionate Assessment

**Definition.** Proportionate assessment applies assessment methods to third parties according to their tier, from light screening to detailed technical review.

**Purpose.** It gives the organization adequate assurance about each third party at a cost that matches the risk.

**What it includes.** Screening for all third parties, covering sanctions, financial stability and basic security posture. Standard questionnaires mapped to a recognized framework for moderate tiers. Review of independent assurance reports and certifications for high and critical tiers (<a href="#sec_19_4_3">19.4.3</a>). Technical reviews, architecture walkthroughs and testing for critical tiers. External attack surface checks. Reassessment cycles per tier and on significant change. Findings tracked to remediation or risk acceptance.

Assessment effort grows with the tier, as the table summarizes.

<a id="tbl-19-1"></a>



Table 19.1: Third-party assessment effort by tier

| Tier | Assessment | Main evidence |
|:---|:---|:---|
| All third parties | Screening | Sanctions, financial stability, basic security posture |
| Moderate | Standard questionnaire mapped to a recognized framework | Questionnaire answers |
| High | Review of independent assurance | Assurance reports and certifications |
| Critical | Technical review, architecture walkthrough and testing | Assurance reports, test results, attack surface checks |



**Why it is needed.** Long questionnaires sent to every supplier produce volumes of unverified answers. Proportionate assessment produces fewer, more reliable conclusions where they matter.

Assessment should end in a decision, not a score. A critical supplier with weaknesses can still be used with compensating controls, such as restricted access or additional monitoring, and a time-limited acceptance by the business owner (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Recording that decision and its conditions turns assessment into risk management rather than paperwork.

<a id="sec_19_1_3"></a>

### 19.1.3 Third-Party Access Patterns

**Definition.** Third-party access patterns are the standard, approved ways in which external organizations connect to the organization’s systems and data.

**Purpose.** They replace bespoke links, each with its own weaknesses, with a few designs that are secure, monitored and easy to revoke.

**What it includes.** APIs through partner gateways with strong client authentication (<a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>). Interactive access for support staff through the zero trust supplier gateway with named accounts, approval and recording (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Data exchange through managed file transfer or data sharing services, with encryption and validation. Federation of supplier identities into supplier-facing applications (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>). Network-level connections only where unavoidable, terminated in connection zones (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Prohibition of shared accounts and supplier-installed remote access tools.

**Why it is needed.** Every supplier connection built differently is a separate risk to assess and monitor. Standard patterns make access visible, consistent and revocable.

The patterns also shape procurement. Telling suppliers in tenders which connection patterns are available, and that others will not be accepted, prevents the integrator who arrives with a site-to-site VPN requirement late in a project. Exceptions should be rare, time-limited and recorded with compensating controls.

<a id="sec_19_1_4"></a>

### 19.1.4 Third-Party Lifecycle

**Definition.** The third-party lifecycle covers the stages of a relationship, from selection and onboarding through operation and change to offboarding.

**Purpose.** It ensures that security is considered at each stage, and especially that access ends when the relationship does.

**What it includes.** Security requirements and tiering at selection. Onboarding that provisions access through standard patterns, with owners and expiry dates. Periodic reassessment and access review during operation. Change triggers, such as a new service, a merger of the supplier or a security incident. Offboarding that removes accounts, certificates, API credentials, network connections and data, with evidence. Integration with identity governance for external identities (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>).

**Why it is needed.** Supplier access often outlives the contract. Accounts of former suppliers are a common entry point for attackers.

Expiry dates are the most effective lifecycle control. Every supplier account, API credential and connection created with an expiry tied to the contract end date forces a decision when the date approaches. Without expiry, removal depends on someone remembering, which rarely happens.

<a id="sec_19_1_5"></a>

### 19.1.5 Software from Suppliers

**Definition.** Software supply chain security for supplied software assesses and controls the risks of commercial products, open-source components and updates delivered by suppliers.

**Purpose.** It protects the organization from vulnerable or compromised software entering its environment through trusted channels.

**What it includes.** Security requirements for software suppliers, including secure development practices, vulnerability handling and support periods. Software bills of materials for products in important services. Verification of update signatures and controlled update channels. Monitoring of supplier vulnerability disclosures. Obligations of manufacturers under the EU Cyber Resilience Act (<a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a>). Staged deployment of supplier updates for critical systems, where the supplier allows it.

**Why it is needed.** Trusted software updates are a powerful attack vector, and faulty updates can stop systems as effectively as attacks. Both have caused some of the most widespread incidents of recent years.

Staged deployment is the main architectural defence against bad updates. An endpoint agent or management tool that updates every device at once can stop every store if the update is faulty. Where products allow update rings, the organization should use them, with critical systems in later rings. *Secure Software Delivery* covers the organization’s own software supply chain in depth.

**Example.** The reference retailer reconciled procurement, contract and identity data into one inventory of about 2,400 active third parties. About 60 were tiered critical and 210 high, mostly because of system access or support of important business services. Questionnaires were limited to moderate tiers, while critical suppliers received architecture walkthroughs and reviews of independent reports. The access patterns from earlier chapters became mandatory for new contracts, and expiry dates were added to 3,900 external accounts, of which 1,240 were removed at their first expiry review (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> One questionnaire for every supplier. A long questionnaire is sent to thousands of suppliers, the answers are filed unread, and the critical managed service provider with administrative access receives no more scrutiny than a catering contractor. Tier suppliers by access and dependency and assess the critical few in depth.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a supplier’s support staff access internal systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Site-to-site VPN to the supplier | Legacy integrations with no alternative | Simple for the supplier; broad network access and weak visibility |
> | Zero trust supplier gateway with named accounts | Interactive support of specific systems | Narrow, approved and recorded access; supplier must adopt the gateway |
> | Supplier-managed service with no inbound access | Supplier can deliver the service from its own platform | No access to manage; dependency on the supplier’s own security |

<a id="sec-saas-security"></a>

## 19.2 SaaS Security and Integrations

SaaS services hold more of a retailer’s data and processes every year: email and collaboration, HR and payroll, marketing, customer service, finance and parts of commerce. Each is operated by its provider, but configured, connected and populated by the organization, which remains responsible for what happens to its data. <a href="#fig-19-2">Figure 19.2</a> shows controls around a high-tier SaaS application.



<a id="fig-19-2"></a>

![Controls around a high-tier SaaS application](../../assets/diagrams/rendered/ch19-saas-controls.png)

*Figure 19.2: Controls around a high-tier SaaS application*



<a id="sec_19_2_1"></a>

### 19.2.1 SaaS Discovery and Governance

**Definition.** SaaS discovery finds the SaaS services in use, sanctioned or not, and SaaS governance decides which may be used, by whom and under what conditions.

**Purpose.** They bring SaaS within the organization’s security architecture rather than leaving it outside.

**What it includes.** Discovery from single sign-on logs, expense reports, network and security service edge traffic, browser extensions and email domains. A catalogue of sanctioned services with owners, data classifications and conditions. A lightweight route for requesting new services, with tiering. Blocking or restricting unsanctioned services that handle sensitive data. Regular review of usage and owners.

**Why it is needed.** Business teams adopt SaaS faster than any approval process can follow. Shadow SaaS holds customer lists, supplier prices and employee data outside every control.

Governance works when the sanctioned route is fast. A request process that takes weeks pushes teams to use services anyway; one that tiers requests and approves low-risk services in days keeps most adoption visible. The aim is not to block SaaS but to know what is in use and to protect what matters.

<a id="sec_19_2_2"></a>

### 19.2.2 SaaS Security Posture Management

**Definition.** SaaS security posture management (SSPM) continuously checks the configuration of SaaS services against security baselines.

**Purpose.** It detects risky settings in services the organization configures but does not operate.

**What it includes.** Baselines per SaaS service for authentication, sharing, administrative roles, logging, data retention and integrations. Automated checks through provider APIs. Alerts for drift, such as external sharing enabled or new global administrators. Coverage of the largest services first. Integration with the posture management of <a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>. Remediation owners per service.

**Why it is needed.** SaaS services ship with defaults that favour collaboration over protection, and their settings change with every release. Misconfiguration is a leading cause of SaaS data exposure.

The shared responsibility model of <a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a> applies with particular force. The provider secures its platform; the organization decides who can sign in, what can be shared publicly, which administrators exist and which applications are connected. SSPM makes those decisions visible and keeps them from drifting.

<a id="sec_19_2_3"></a>

### 19.2.3 Integrations and Connected Applications

**Definition.** SaaS integrations are connections between SaaS services and other applications, often authorized through OAuth grants or API tokens, that allow data to flow without a person involved.

**Purpose.** Governing them prevents third-party applications from becoming invisible channels to sensitive data.

**What it includes.** An inventory of connected applications, grants and tokens per SaaS service. Restrictions on which users may approve integrations, and admin approval for those requesting broad scopes. Review of scopes against need. Expiry and rotation of tokens. Monitoring of integration activity, such as bulk data access. Revocation of unused or unknown integrations. Inclusion of integration providers as third parties in the inventory.

**Why it is needed.** Attackers who compromise an integration provider gain tokens to the data of all its customers. Several large SaaS data thefts have followed exactly that path.

Integrations are third parties with standing access to data. An integration approved by one user years ago, with read access to the whole mailbox or customer database, is a supplier relationship without a contract or review. Treating integrations with broad scopes as high-tier third parties, with owners and periodic review, closes the gap.

AI services and AI features inside SaaS deserve the same scrutiny. A model provider receives prompts that may contain customer data and internal documents; an assistant switched on inside a collaboration suite or a CRM can read everything its users can see; and an agent connected to several SaaS products becomes an integration with broad scopes. The retailer treats model providers as high-tier suppliers whose contracts state whether prompts and outputs may be retained or used for training, how long logs are kept, where processing happens and how incidents are notified, and it reviews AI features in existing SaaS before they are enabled rather than after. Shadow AI, staff pasting data into unapproved tools, is handled like shadow SaaS: discover it, then sanction, replace or block (<a href="#sec_19_2_1">Section 19.2.1</a>).

<a id="sec_19_2_4"></a>

### 19.2.4 Identity and Data Controls for SaaS

**Definition.** Identity and data controls for SaaS apply the organization’s identity, access and data protection architecture to SaaS services.

**Purpose.** They keep SaaS from becoming a weaker copy of the organization’s own controls.

**What it includes.** Single sign-on through the workforce identity provider, with phishing-resistant authentication (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Automated provisioning and deprovisioning through <span data-source="rfc-7643">SCIM</span> (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Disabled local accounts except break-glass. Conditional access based on device posture (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Data loss prevention and labelling for SaaS content (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Customer-managed keys where justified. Audit logs exported to the detection platform.

**Why it is needed.** A SaaS service with local passwords, no deprovisioning and no logs is outside the organization’s security model, whatever the provider’s own controls.

Single sign-on and deprovisioning should be contractual requirements for services above a low tier. Providers that charge extra for single sign-on, a practice sometimes called the “SSO tax”, should be weighed in selection on the full cost, including the risk of unmanaged accounts.

<a id="sec_19_2_5"></a>

### 19.2.5 SaaS Exit and Data Return

**Definition.** SaaS exit planning ensures that the organization can retrieve its data and move away from a service, and that the provider deletes data afterwards.

**Purpose.** It protects data and continuity when a SaaS relationship ends, voluntarily or not.

**What it includes.** Contract terms for data export in usable formats, assistance during transition and deletion with confirmation. Regular test exports for important services. Backups of critical SaaS data held independently of the provider where the risk justifies it. Exit plans for SaaS services that support important business services (<a href="#sec_19_3_5">19.3.5</a>). Rights under the EU <span data-source="eu-regulation-2023-2854">Data Act</span> to switch data processing services.

**Why it is needed.** Providers fail, are acquired, change terms or suffer prolonged outages. Data that cannot be retrieved is lost or held hostage.

Independent backup of SaaS data is often neglected because the provider is assumed to protect it. Providers protect their platform against their own failures, but generally not against the organization’s mistakes or malicious deletion by a compromised administrator. Backups held outside the provider, for the most important services, cover both.

**Example.** The reference retailer’s discovery found 63 shadow SaaS services in its first scan, in line with the enterprise portfolio review; 22 were sanctioned, 29 replaced by approved services and 12 blocked. SSPM covered its 12 largest SaaS services. A review of connected applications revoked 96 of 140 user-approved integrations (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>), and approval of integrations with broad scopes was restricted to administrators. Single sign-on and <span data-source="rfc-7643">SCIM</span> became mandatory for high-tier SaaS contracts, and independent backups were introduced for the collaboration suite and the HR platform.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming the provider protects the data. A SaaS service is sanctioned because the provider holds a certification, while external sharing is open, former employees keep local accounts and a forgotten integration reads every record. Configure, connect and monitor SaaS as part of the estate; certification covers the provider’s side only.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how new SaaS services are approved.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full security review for every service | Few new services; high data sensitivity across the board | Thorough; slow, and pushes teams to shadow adoption |
> | Tiered approval by data and integration | Most organizations | Fast for low risk, deep for high risk; depends on honest classification |
> | Allow by default, monitor and restrict | Low-sensitivity environments with strong discovery and DLP | Minimal friction; exposures found after the fact |

<a id="sec-concentration-fourth-party"></a>

## 19.3 Concentration and Fourth-Party Risk

Third parties have their own suppliers, and many organizations depend on the same few providers of cloud, identity, payments, content delivery and security tools. A failure at one of them can affect many services and many organizations at once. <a href="#fig-19-3">Figure 19.3</a> shows concentration of important business services on few providers.



<a id="fig-19-3"></a>

![Concentration of important business services on few providers](../../assets/diagrams/rendered/ch19-concentration.png)

*Figure 19.3: Concentration of important business services on few providers*



<a id="sec_19_3_1"></a>

### 19.3.1 Concentration Risk

**Definition.** Concentration risk is the exposure created when many important services depend on the same third party, technology or location.

**Purpose.** Recognizing it lets the organization decide where to accept dependency and where to diversify or prepare alternatives.

**What it includes.** Analysis of which providers support several important business services. Dependence on single regions or data centres. Common technology components, such as one endpoint agent on every device or one identity provider for all access. Market concentration, where few alternatives exist. Measures such as the share of important services depending on each provider. Decisions to accept, mitigate or diversify.

**Why it is needed.** Concentration is often invisible until a provider fails. Outages of large cloud, content delivery and security providers have shown how many organizations share the same dependencies.

Diversification is not always the answer. Using two cloud providers for every service doubles complexity and can reduce security. Often the better response is to accept the dependency, understand its failure modes and prepare fallbacks: offline store trading if the payment provider fails, cached access policies if the identity provider is unavailable (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>), and a second content delivery network for the shop’s public pages.

<a id="sec_19_3_2"></a>

### 19.3.2 Fourth-Party and Nth-Party Dependencies

**Definition.** Fourth-party dependencies are the suppliers of the organization’s suppliers; nth-party dependencies extend further down the chain.

**Purpose.** Understanding them reveals hidden concentration and indirect routes of compromise.

**What it includes.** Sub-processor lists from data processors (<a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a>). Hosting and key subcontractors of critical suppliers. Requirements that critical suppliers disclose material subcontractors and notify changes. Analysis of shared fourth parties across many suppliers, such as a common hosting provider or software component. Contract clauses that flow security obligations down the chain.

**Why it is needed.** An organization can diversify its direct suppliers and still find them all hosted on the same platform or using the same compromised component.

Complete mapping of nth parties is impossible. Practical effort focuses on critical suppliers and on fourth parties that appear repeatedly. When ten critical suppliers all rely on the same file transfer product or hosting provider, that shared fourth party deserves attention as if it were a direct supplier.

<a id="sec_19_3_3"></a>

### 19.3.3 Mapping Suppliers to Important Services

**Definition.** Supplier-to-service mapping links third parties and their dependencies to the important business services they support.

**Purpose.** It connects third-party risk to operational resilience, showing which supplier failures would breach impact tolerances.

**What it includes.** Important business services and their tolerances (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>). The applications, data and infrastructure of each service. The suppliers behind each component, including cloud, SaaS, payment, logistics and managed service providers. Single points of failure. Recovery options per supplier failure. Updates when services or suppliers change.

**Why it is needed.** Resilience planning that stops at the organization’s own systems misses the suppliers that those systems rely on.

The enterprise mapping of suppliers to important services, built for operational resilience, is the natural starting point. Security architecture adds the security view of each supplier: what access it has, what would happen if it were compromised rather than merely unavailable, and how quickly its access could be cut.

<a id="sec_19_3_4"></a>

### 19.3.4 Supplier Failure and Compromise Scenarios

**Definition.** Supplier failure and compromise scenarios describe how the failure or compromise of a third party would affect the organization, for use in risk analysis and exercises.

**Purpose.** They prepare the organization for supplier incidents, which are among the most likely high-impact events.

**What it includes.** Compromise of a managed service provider with administrative access. Compromise of a software supplier’s update channel. A faulty update that disables endpoints or servers. Prolonged outage of a cloud region, identity provider or payment provider. Data breach at a processor. Ransomware at a logistics partner. For each: detection, containment by revoking access, business fallback and communication. Inclusion in exercises (<a href="ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">Chapter 21</a>).

**Why it is needed.** Supplier incidents unfold differently from internal ones. The organization depends on the supplier’s information and response, and must act on partial facts.

Containment by revocation should be fast and rehearsed. If a managed service provider is compromised, the organization must be able to disable all of its accounts, tokens and connections within minutes, without breaking production. Standard access patterns (<a href="#sec_19_1_3">19.1.3</a>) make this possible; bespoke links make it a forensic exercise.

<a id="sec_19_3_5"></a>

### 19.3.5 Exit Plans and Substitutability

**Definition.** Exit plans describe how the organization would replace a critical supplier or bring its service in-house; substitutability is how readily an alternative could take over.

**Purpose.** They limit the damage of a supplier’s failure, compromise or unacceptable change of terms.

**What it includes.** Exit plans for suppliers supporting important services, with triggers, alternatives, data migration and timelines. Assessment of substitutability, from commodity services with many alternatives to specialized ones with none. Contract terms supporting exit, such as data return and transition assistance. Architecture choices that reduce lock-in, such as standard interfaces and portable data formats. Periodic review and, for the most critical, testing.

**Why it is needed.** Without an exit plan, a failing critical supplier leaves the organization with no options but to wait.

Exit plans are often written and never tested. Testing the full exit is usually impractical, but testing its components — exporting data and loading it elsewhere, running a fallback process for a day, switching traffic to a second content delivery network — shows whether the plan would work.

**Example.** The reference retailer mapped about 60 critical suppliers to its 6 important business services and found that 4 services depended on its primary cloud provider, all 6 on the workforce identity provider, and 3 on one managed network provider for store connectivity. It accepted the cloud and identity concentration with fallbacks — offline store trading, cached policies at store gateways, a second content delivery network for the shop — and added a second connectivity provider for stores (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Critical suppliers were required to disclose material subcontractors; analysis found that 11 of them used the same managed file transfer product. A rehearsed revocation removed all access of a test managed service provider within 9 minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Diversifying for its own sake. A second cloud provider is added for resilience, but security tooling, skills and controls lag on the second platform, and the organization ends up with two weaker estates. Understand failure modes first, and prefer tested fallbacks for specific services over blanket multi-sourcing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to respond to concentration on a critical provider.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Accept with fallbacks and exit plan | Few credible alternatives; fallbacks can sustain the service | Lower cost and complexity; residual risk during prolonged outages |
> | Second provider for the specific service | Service tolerance is short and the function is substitutable | Real redundancy; integration, testing and cost of a second provider |
> | Bring the function in-house | Strategic capability and sufficient skills | Full control; operating burden and loss of provider scale |

<a id="sec-contracts-assurance"></a>

## 19.4 Contracts, Audit Rights, Assurance Reports and Monitoring

Assessment at onboarding gives a snapshot. Contracts, audit rights, independent assurance reports and continuous monitoring give the organization ongoing leverage and visibility over its third parties. <a href="#fig-19-4">Figure 19.4</a> shows ongoing supplier assurance feeding the third-party inventory.



<a id="fig-19-4"></a>

![Ongoing supplier assurance feeding the third-party inventory](../../assets/diagrams/rendered/ch19-supplier-assurance.png)

*Figure 19.4: Ongoing supplier assurance feeding the third-party inventory*



<a id="sec_19_4_1"></a>

### 19.4.1 Security Clauses in Contracts

**Definition.** Security clauses are contractual obligations that define what a third party must do to protect the organization’s systems, data and services.

**Purpose.** They make security expectations enforceable and give the organization remedies when they are not met.

**What it includes.** Security requirements by tier, referencing standards rather than restating them. Incident notification within defined hours, with cooperation in investigation. Vulnerability notification and remediation timelines. Use of standard access patterns. Subcontractor disclosure and flow-down. Data location, return and deletion. Right to audit and to receive assurance reports. Personnel security for staff with access. Termination rights for material breaches. Data processing terms under Article 28 of the <span data-source="eu-regulation-2016-679">GDPR</span>.

**Why it is needed.** Without contractual obligations, a supplier that suffers an incident may notify late or not at all, and the organization has little leverage to require improvement.

Standard clause libraries per tier save negotiation time and ensure consistency. Legal teams can apply them without security involvement for lower tiers, while critical suppliers negotiate with security architects at the table. Notification times deserve particular attention: a supplier that may take a week to report a breach leaves the organization unable to meet its own regulatory notification deadlines.

<a id="sec_19_4_2"></a>

### 19.4.2 Audit Rights and Assessments

**Definition.** Audit rights allow the organization or its representatives to examine a third party’s controls; assessments are the reviews carried out under those rights.

**Purpose.** They provide direct evidence where independent reports are insufficient or concerns arise.

**What it includes.** Contractual rights to audit, with notice periods and scope. On-site or remote assessments for critical suppliers. Pooled audits shared among several customers of the same supplier. Technical testing of supplier-hosted systems where agreed. Follow-up of findings with remediation plans. Rights triggered by incidents.

**Why it is needed.** Independent reports may not cover the services the organization uses or the risks it cares about. Audit rights give a route to answers.

Audit rights are used rarely and should be. They are expensive for both parties and suppliers limit them. Their main value is as a backstop: a supplier that knows the customer can audit answers questions more completely, and after an incident, the right to investigate can be decisive.

<a id="sec_19_4_3"></a>

### 19.4.3 Assurance Reports and Certifications

**Definition.** Assurance reports and certifications are independent attestations of a third party’s controls, such as SOC 2 reports, <span data-source="iso-iec-27001">ISO/IEC 27001</span> certificates and <span data-source="pci-dss-4-0-1">PCI DSS</span> attestations of compliance.

**Purpose.** They let the organization rely on independent auditors instead of assessing every supplier itself.

**What it includes.** SOC 2 Type 2 reports against the AICPA Trust Services Criteria, covering a period of operation. ISO/IEC 27001 certificates with their scope and statement of applicability. PCI DSS attestations for service providers handling card data, as PCI DSS requirement 12.8 expects. Cloud-specific schemes. Review of scope, period, exceptions and complementary user entity controls. Tracking of report expiry.

Each kind of assurance report covers something different, and each needs its own checks before it is relied on.

<a id="tbl-19-2"></a>



Table 19.2: Assurance reports, what they cover and what to check before relying on them

| Report | Covers | Check before relying on it |
|:---|:---|:---|
| SOC 2 Type 2 | Operation of controls against the Trust Services Criteria over a period | Scope, period, exceptions, complementary user entity controls |
| ISO/IEC 27001 certificate | A management system for a stated scope | Scope and statement of applicability |
| PCI DSS attestation | Service providers handling card data | Services covered and date |
| Cloud-specific schemes | Cloud services | Services and regions covered |



**Why it is needed.** Reports are only useful if read. A certificate whose scope excludes the service in use, or a report with significant exceptions, provides little assurance.

Complementary user entity controls are the most overlooked part of a SOC 2 report. They list controls the provider expects the customer to operate, such as reviewing user access or securing integration credentials. The reference retailer’s review of its cloud and SaaS reports found such controls missing on its side (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>), which is common and invisible unless someone reads the report.

<a id="sec_19_4_4"></a>

### 19.4.4 Continuous Monitoring of Third Parties

**Definition.** Continuous monitoring of third parties tracks signals about their security posture and incidents between formal assessments.

**Purpose.** It detects deterioration and incidents at suppliers sooner than periodic reviews.

**What it includes.** External attack surface monitoring of critical suppliers. Security rating services, used as indicators rather than verdicts. Threat intelligence and breach notifications mentioning suppliers. Monitoring of supplier access activity in the organization’s own systems. Financial and ownership changes. Alerts routed to relationship owners and security architects. Triggers for reassessment.

**Why it is needed.** Annual reassessment misses events between cycles, such as a supplier breach or a sudden exposure of its systems.

The organization’s own telemetry is the most reliable monitoring signal. Supplier accounts that sign in at unusual hours, API clients that suddenly request much more data, or connections from new locations indicate a problem at the supplier, whatever its rating. Detection rules for third-party access, covered in [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch16-incident-playbooks.md#sec-playbook-supplier), are part of third-party risk architecture.

<a id="sec_19_4_5"></a>

### 19.4.5 Regulatory Requirements for Third Parties

**Definition.** Regulatory requirements for third parties are the obligations that laws and standards place on organizations to manage risks from their suppliers.

**Purpose.** They ensure that third-party risk architecture meets external expectations.

**What it includes.** <span data-source="eu-directive-2022-2555">NIS2</span> Article 21, which requires supply chain security measures, including the security of relationships with direct suppliers and service providers, and which applied to the reference retailer as an important entity (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). <span data-source="pci-dss-4-0-1">PCI DSS</span> requirement 12.8 on managing third-party service providers. <span data-source="eu-regulation-2016-679">GDPR</span> Article 28 on processors. DORA, <span data-source="eu-regulation-2022-2554">Regulation (EU) 2022/2554</span>, which applies to financial entities but offers a detailed model for registers of ICT third parties, contracts and exit strategies. Guidance such as NIST SP 800-161 and <span data-source="iso-iec-27036-series">ISO/IEC 27036</span>.

**Why it is needed.** Regulators increasingly hold organizations responsible for incidents at their suppliers. A documented, risk-based third-party programme is expected evidence.

DORA is worth studying even where it does not apply. Its requirements for a register of ICT third-party arrangements, minimum contract terms, exit strategies and concentration analysis describe a mature programme that retailers can adopt in proportion, and they align closely with the expectations of NIS2 supervisors.

**Example.** The reference retailer adopted a clause library with three tiers, requiring critical suppliers to notify incidents within 24 hours and to use standard access patterns. SOC 2 and ISO certificate reviews were tracked in the third-party inventory with expiry alerts. External attack surface monitoring covered its 60 critical suppliers, and detection rules watched supplier account and API activity. A register of ICT third-party arrangements, modelled on DORA’s, supported the NIS2 supervisory questionnaire.

> [!WARNING]
>
> ### Common Pitfall
>
> Filing assurance reports unread. A supplier’s SOC 2 report is collected, checked for existence and filed, while its scope excludes the service in use and its complementary controls are not operated. Read scope, exceptions and complementary user entity controls, and assign owners for the controls the report expects the organization to run.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main source of assurance for a critical supplier.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Independent reports and certifications | Supplier has relevant, current reports covering the service | Efficient; limited to the report’s scope and period |
> | Direct assessment and audit | Reports absent, insufficient or concerns raised | Targeted evidence; costly for both sides |
> | Continuous monitoring of access and exposure | Supplier has standing access to systems or data | Ongoing visibility; detects problems, does not prove controls |

<a id="sec-mergers-acquisitions"></a>

## 19.5 Mergers and Acquisitions

An acquisition brings an entire organization — its systems, identities, networks, suppliers, data and security debt — into the retailer at once. It is the largest third-party onboarding there is, under time pressure and with limited information before the deal closes.

<a id="sec_19_5_1"></a>

### 19.5.1 Cyber Due Diligence

**Definition.** Cyber due diligence assesses the security posture, incidents and liabilities of a target organization before an acquisition.

**Purpose.** It informs the deal — price, conditions and integration plan — and prepares the security plan for Day 1.

**What it includes.** Questionnaires and document reviews through the deal’s data room. Interviews with the target’s technology and security leaders. External attack surface assessment, which needs no access to the target. Searches for leaked credentials and evidence of past compromise. Review of regulatory status, such as <span data-source="pci-dss-4-0-1">PCI DSS</span> compliance and data protection incidents. Estimates of remediation cost and timeline. Findings that feed deal conditions and the Day-1 plan.

**Why it is needed.** An acquired organization may already be compromised, carry undisclosed incidents or require large investment to meet the acquirer’s standards.

Due diligence works under constraints. Access is limited before signing, competition law restricts sharing of some information, and the target may be reluctant to disclose weaknesses. External assessment and targeted questions about the issues that would change the deal — active compromise, regulatory breaches, end-of-life systems in critical processes — give the most value.

<a id="sec_19_5_2"></a>

### 19.5.2 Day-1 Security Baseline

**Definition.** A Day-1 security baseline is the minimum set of controls that must be in place, or applied immediately, when the acquisition closes and the organizations begin to connect.

**Purpose.** It protects both organizations from the moment of closing, before full integration.

**What it includes.** Critical standards from the acquirer’s baseline, selected for their impact (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Endpoint detection on all acquired endpoints and servers. Reset of privileged credentials. Multi-factor authentication on remote access and email. Removal of internet exposures. Log forwarding to the acquirer’s security operations. Incident response arrangements covering the acquired estate. A measured gap assessment within the first weeks, with bridging controls for gaps.

**Why it is needed.** The period around closing is risky. Attackers know acquisitions create confusion, and any compromise of the target can spread to the acquirer once networks connect.

The baseline should be short and enforceable. Eighteen critical standards that can be checked in weeks are worth more than the full catalogue, most of which will be met only through integration. Preparing the tooling, licences and teams before closing lets Day 1 start with deployment rather than procurement.

<a id="sec_19_5_3"></a>

### 19.5.3 Connecting the Estates

**Definition.** Connecting the estates is the design of network, identity and application links between the acquirer and the acquired organization during integration.

**Purpose.** It enables the business to work together quickly without creating paths for attacks to spread.

**What it includes.** Connection zones that terminate links between the estates and allow only required flows (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Identity federation or limited trusts, with one-way trusts preferred and two-way trusts avoided (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Application-level integration through APIs rather than network-level access. Monitoring of all cross-estate traffic. Criteria for widening connections as the acquired estate meets the baseline.

**Why it is needed.** Broad network connections and two-way directory trusts on Day 1 merge the attack surfaces of both organizations before either knows the other’s weaknesses.

Connections should grow with trust. Starting with a few flows through a connection zone, such as email, collaboration and finance reporting, and adding more as the acquired estate passes baseline checks, keeps the business moving while limiting exposure. Each connection widened should have a recorded justification and owner.

<a id="sec_19_5_4"></a>

### 19.5.4 Integration Tranches and Bridging Controls

**Definition.** Integration tranches are the phases in which the acquired estate is migrated into the acquirer’s platforms; bridging controls are temporary measures that reduce risk until migration completes.

**Purpose.** They align security work with the integration roadmap and keep risk acceptable during a multi-year process.

**What it includes.** Security work packages aligned with the integration tranches of the enterprise roadmap. Sequencing that puts identity, endpoint and network security early, because other migrations depend on them. Bridging controls such as additional monitoring, isolation of legacy systems, temporary trusts with expiry and compensating controls for unsupported systems. Tracking of security exceptions created by the acquisition, with end dates tied to tranches.

**Why it is needed.** Integration takes years. Without bridging controls and tracked exceptions, temporary arrangements become permanent.

Identity is usually on the critical path. Until the acquired directory is retired, every migration involves cross-directory access, and the acquired directory remains a route to both estates. The reference retailer’s identity consolidation, which retired the acquired directory in month 23 of the integration (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>), unlocked several later migrations.

<a id="sec_19_5_5"></a>

### 19.5.5 Divestitures and Transitional Services

**Definition.** Divestitures separate part of the organization for sale, and transitional service agreements (TSAs) let the buyer use the seller’s systems for a period after the sale.

**Purpose.** They let the organization separate systems, data and access securely, without leaving the divested business with standing access.

**What it includes.** Identification of systems, data and identities belonging to the divested business. Logical separation before closing, such as dedicated tenants or segments. Access for the divested business during the TSA through controlled patterns, with expiry at TSA end. Data extraction and transfer under contract. Removal of all cross-access at the end of the TSA, with evidence. Treatment of the buyer as a third party during the TSA.

**Why it is needed.** Divested businesses often keep access to the seller’s systems long after the sale, because nobody planned its removal.

The TSA turns a former part of the organization into a third party with privileged access. Treating it as such from closing — named accounts, limited scope, monitoring and a fixed end date — avoids the common pattern of a former subsidiary still connected years later. The reference retailer’s divestment of the acquired wholesale unit, with a nine-month TSA, followed this approach.

**Example.** The reference retailer’s acquisition of a regional competitor with 40 stores and about 46 applications brought a 3-person security team, one directory, a webshop with 1.4 million customer accounts and flat store networks. Its 18 critical standards formed the Day-1 baseline, and the gap assessment within 30 days found 11 items, 3 of which needed bridging controls (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Integration followed the three tranches of the enterprise roadmap over 24 months, with identity consolidation on the critical path. A year after closing, the acquired wholesale unit was divested with a nine-month TSA, at the end of which all its access was removed.

> [!WARNING]
>
> ### Common Pitfall
>
> Connecting first and securing later. Under pressure to show synergies, the networks are joined and a two-way trust is created on Day 1, before anyone knows whether the acquired estate is compromised. Connect through a connection zone with minimal flows, deploy detection first, and widen access as the baseline is met.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how identities are connected after an acquisition.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Two-way directory trust | Rarely justified; deep mutual access needed immediately | Fast collaboration; merges attack surfaces of both directories |
> | Federation or one-way trust for selected applications | Most Day-1 needs, such as email, collaboration and finance | Controlled access; some friction until consolidation |
> | Immediate migration into the acquirer’s directory | Small acquired estate with simple applications | Single identity quickly; disruption and risk of rushed migration |

<a id="sec-third-party-worked-example"></a>

## 19.6 Worked Example — Day-1 Security for the Acquired Chain

**Context and constraints.** The deal to acquire the regional competitor was signed four months before closing. Due diligence had been limited to data-room documents, interviews and an external assessment. The acquired chain had 40 stores, about 46 applications, one directory, a webshop with 1.4 million customer accounts, a supplier portal, flat store networks, endpoint detection on about 61% of its devices and a 3-person security team. The board required the stores and the webshop to keep trading without interruption through closing, and the integration plan expected email, collaboration and finance reporting to work across both organizations from the first week. The acquirer’s security team had to protect both estates from Day 1 without access to the target’s systems before closing.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-19-3"></a>



Table 19.3: Options considered for Day-1 security of the acquired chain

| Option | Description | Main drawback |
|:---|:---|:---|
| Full connection on Day 1 | Join networks and create a two-way directory trust at closing | Any compromise of the acquired estate spreads immediately |
| No connection until tranche 2 | Keep the estates separate for six months | Blocks collaboration and finance reporting the business needs |
| Day-1 baseline with a connection zone | Pre-staged baseline controls, detection first, minimal flows through a connection zone, widened as checks pass | Requires pre-closing preparation and a dedicated Day-1 team |



**Outcome.** The acquirer chose the Day-1 baseline with a connection zone. Before closing, it pre-staged endpoint detection licences and packages, a log collector for the acquired estate, an incident response retainer covering both organizations and a Day-1 runbook agreed with the target’s security team under the deal’s clean-team rules. The external assessment had found 14 internet-exposed services, including 2 remote desktop services, and leaked credentials for 9 acquired accounts; the target closed these before closing as a deal condition. On Day 1, endpoint detection was deployed to all acquired endpoints and servers, privileged credentials were reset, multi-factor authentication was enforced on remote access and email, and logs flowed to the acquirer’s security operations centre. The connection zone allowed nine flows: email routing, collaboration federation, finance reporting and six application integrations. A one-way trust let acquired users reach three acquirer applications. Within 30 days, the gap assessment against the 18 critical standards produced the 11 items and 3 bridging controls that fed the integration tranches. <a href="#fig-19-5">Figure 19.5</a> shows day-1 security for the acquired chain.



<a id="fig-19-5"></a>

![Day-1 security for the acquired chain](../../assets/diagrams/rendered/ch19-day1.png)

*Figure 19.5: Day-1 security for the acquired chain*



**Costs and measures.** The Day-1 programme cost about 1.3 million euros over its first six months, including licences, the retainer and a temporary team of eight. Endpoint detection coverage of the acquired estate rose from 61% to 99% within three weeks. Internet-exposed services fell from 14 to none before closing. No security incident crossed between the estates during the first year, and the connection zone was widened in steps as tranche milestones passed. Detection on the acquired estate found one dormant remote access tool installed by a former supplier, which was removed in the first week.

**Failure scenario.** On the third day after closing, the reset of privileged credentials in the acquired directory included a service account that distributed nightly price and promotion files to the 40 acquired stores. Nobody had recorded it as a dependency. The next morning, the acquired stores opened with the previous day’s prices and without that week’s promotions, and staff applied discounts manually at the tills for about four hours until the account was restored and the files resent. The team added a discovery step for service accounts, using sign-in logs and scheduled task inventories, before any credential reset, staged resets with named application owners, and added the price distribution flow to the Day-1 runbook’s critical path.

> [!NOTE]
>
> ### Review Checklist — Third-Party and Ecosystem Security
>
> - □ Third parties are inventoried from observable data and tiered by access, data and dependency, with assessment proportionate to tier.
> - □ Suppliers connect through standard access patterns with named accounts, expiry dates and rapid revocation.
> - □ SaaS services and their integrations are discovered, configured against baselines and governed as third parties.
> - □ Suppliers and material fourth parties are mapped to important business services, with fallbacks and exit plans for concentration.
> - □ Contracts, assurance reports and continuous monitoring work together, and complementary user entity controls are operated.
> - □ Acquisitions have a Day-1 baseline, pre-staged tooling and a connection zone that widens as checks pass.
> - □ Divestitures and transitional services end with all cross-access removed and evidenced.

*Developed as a case:* [Day-1 security for the acquired chain](https://cesarcastrocuba.github.io/docforge-security-architecture/site/acquired-chain-day-one/index.html).

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- Third-party risk architecture adds the technical view to procurement: what each third party can reach, how it connects and what software it supplies.
- SaaS services hold more data and processes every year, so approval, configuration and integrations need a tiered, data-driven approach.
- Many organizations depend on the same few providers, so concentration and fourth-party risk need fallbacks and exit plans.
- Contracts, audit rights, independent assurance reports and continuous monitoring give ongoing leverage and visibility after onboarding.
- An acquisition is the largest third-party onboarding there is, bringing systems, identities, suppliers and security debt at once under time pressure.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  Why is a zero trust supplier gateway with named accounts preferred to a site-to-site VPN for supplier support staff (<a href="#sec-third-party-risk-architecture">Section 19.1</a>)?
2.  How does tiered approval by data and integration balance speed and risk for new SaaS services (<a href="#sec-saas-security">Section 19.2</a>)?
3.  What are the options for responding to concentration on a critical provider (<a href="#sec-concentration-fourth-party">Section 19.3</a>)?
4.  What does each source of assurance for a critical supplier provide, and why might they be combined (<a href="#sec-contracts-assurance">Section 19.4</a>)?
5.  In the Day-1 security work for the acquired chain, why did stores open with old prices, and what step was added before any credential reset (<a href="#sec-third-party-worked-example">Section 19.6</a>)?

<a id="sec_19_8"></a>

## 19.8 Further Reading

<!-- library:further-reading ch19 -->

- Boyens, J. et al. *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*. NIST SP 800-161 Revision 1, 2022.
- ISO/IEC 27036 series. *Cybersecurity — Supplier Relationships*.
- AICPA. *Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality, and Privacy*. 2017, revised points of focus 2022.
- Regulation (EU) 2022/2554 on digital operational resilience for the financial sector (DORA).
- Directive (EU) 2022/2555 on measures for a high common level of cybersecurity across the Union (NIS2).
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.

<!-- /library -->

---

← [18. Operational Technology, Stores and IoT](ch18-ot-stores-and-iot.md) · [Contents](../../README.md) · [20. Security Architecture for AI Systems](ch20-security-architecture-for-ai-systems.md) →
