← [21. Cyber Resilience Architecture](ch21-cyber-resilience-architecture.md) · [Contents](../../README.md) · [23. Measuring and Evolving Security Architecture](ch23-measuring-and-evolving-security-architecture.md) →

<a id="sec-governance-compliance-regulation"></a>

# 22. Security Governance, Compliance and Regulation

Security architecture does not stand alone. It operates under policies the organization sets, regulations it must obey, auditors and supervisors who examine it, and a board that is accountable for its outcome. Governance turns intentions into rules, compliance shows that rules are followed, and reporting tells the people accountable whether the organization is as secure as it needs to be. Done badly, these activities produce paperwork that consumes the security team’s time and tells nobody anything. Done well, they are built into the architecture: policies written as testable standards, controls expressed as data, evidence collected automatically, exceptions managed as risk decisions, and reports that show the board where risk sits and what it costs to change. This chapter covers policy architecture and personnel security, the regulatory landscape that applies to a European retailer, compliance as code and continuous control monitoring, exceptions and risk acceptance, and reporting to the board. The *Enterprise Architecture Handbook* covers enterprise principles, policies and standards in [Chapter 6](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards), control frameworks and compliance mapping in [Section 15.5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks) and architecture governance in [Chapter 18](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance). <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a> built the control framework; this chapter covers how it is governed, evidenced and reported.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Policies are long documents that nobody reads and that no system can check.
> - Each audit or supervisory request triggers weeks of evidence gathering by engineers.
> - New regulations arrive faster than the organization can work out what they require.
> - Exceptions to standards are granted informally and never revisited.
> - The board receives security reports full of numbers but cannot tell whether risk is rising or falling.

> [!TIP]
>
> ### Key Takeaway
>
> Write short policies and testable standards with owners; map regulations once into the control framework and track their incident reporting duties; express controls and policies as code and monitor them continuously, with evidence collected automatically and checked for coverage and freshness; treat every exception as a time-limited risk decision; and report to the board in terms of risk, tolerance and decisions, not activity.

<a id="sec-policy-architecture"></a>

## 22.1 Policy Architecture and Personnel Security

Policies state what the organization requires; standards say how; procedures say who does what. Personnel security applies those rules to the people who hold access, from hiring to departure. <a href="#fig-22-1">Figure 22.1</a> shows the path from policy to tested controls.



<a id="fig-22-1"></a>

![From policy to tested controls](../../assets/diagrams/rendered/ch22-policy-architecture.png)

*Figure 22.1: From policy to tested controls*



<a id="sec_22_1_1"></a>

### 22.1.1 The Policy Hierarchy

**Definition.** The policy hierarchy is the structure of governing documents — policies, standards, procedures and guidelines — each with a different purpose, audience and level of detail.

**Purpose.** It keeps high-level commitments stable while allowing technical requirements to change quickly.

**What it includes.** A small number of policies, approved by senior management or the board, stating principles and responsibilities. Standards, approved by the security architecture practice, stating specific, testable requirements, such as the cryptographic standards of <a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>. Procedures owned by operating teams, describing how tasks are performed. Guidelines and patterns offering recommended practice (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). Links from each standard to the controls it implements and the regulations it satisfies.

**Why it is needed.** Organizations that mix principles, requirements and procedures in long documents cannot change one without re-approving everything, and nobody can find what applies to them.

The hierarchy should be thin at the top and rich at the bottom. A security policy of a few pages, approved by the board, changes rarely; dozens of standards change as technology does, under delegated authority. That separation lets architects update a TLS profile or a key length without a board meeting, while keeping the board’s commitment visible.

<a id="sec_22_1_2"></a>

### 22.1.2 Writing Enforceable Standards

**Definition.** An enforceable standard states requirements precisely enough that compliance can be tested, preferably automatically.

**Purpose.** It turns policy into something that reviews, pipelines and monitoring can check.

**What it includes.** Requirements written as observable conditions, such as “storage accounts deny public access” or “privileged roles require phishing-resistant authentication”. Scope stating which systems each requirement applies to. Rationale and links to risks and controls. Machine-readable checks where possible (<a href="#sec_22_3_2">22.3.2</a>). Exception route (<a href="#sec-exceptions-risk-acceptance">22.4</a>). Version and effective dates. Review cycles.

**Why it is needed.** Vague requirements such as “use strong security” or “protect sensitive data appropriately” cannot be verified and invite arbitrary interpretation.

A useful test for every requirement is whether two reviewers would reach the same conclusion. If not, the requirement needs rewriting. Standards that pass this test can usually be translated into automated checks, and those that cannot often reveal a requirement that is really a guideline.

<a id="sec_22_1_3"></a>

### 22.1.3 Policy Lifecycle and Ownership

**Definition.** The policy lifecycle covers how governing documents are proposed, reviewed, approved, published, communicated, reviewed again and retired, and who owns each.

**Purpose.** It keeps policies and standards current, owned and known to the people they affect.

**What it includes.** An owner for each document. Review at least yearly and on triggers such as new regulation, incidents or major technology change. Consultation with affected teams. Approval authorities by document type. Publication in a searchable location, ideally alongside the code and patterns that implement them. Communication of changes, with transition periods. Retirement of obsolete documents.

**Why it is needed.** Out-of-date policies are worse than none: they create false assurance and train people to ignore governance.

Storing standards as text in a repository, alongside the control framework (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>), brings the practices of software delivery to governance: version history, review through pull requests, and links from standards to automated checks. Teams can then see exactly what changed and why.

<a id="sec_22_1_4"></a>

### 22.1.4 Personnel Security

**Definition.** Personnel security manages the risks associated with people who have access to the organization’s systems, data and premises, across the employment lifecycle.

**Purpose.** It reduces insider risk and ensures that access matches each person’s current role.

**What it includes.** Screening proportionate to role, within the limits of employment and data protection law. Confidentiality and acceptable use agreements. Role-based access at joining, adjusted at moves and removed at leaving, through identity governance (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Additional measures for privileged and sensitive roles, such as administrators, payment staff and security staff. Disciplinary processes. Requirements for contractors and supplier staff equivalent to employees. Return of equipment and immediate revocation on departure.

**Why it is needed.** People with legitimate access cause many incidents, through error or intent. Leavers who keep access and movers who accumulate it are common findings in audits and investigations.

Leaver revocation is the most measurable personnel control. The reference retailer’s identity programme reduced the time from a leaver’s last day to full revocation from 3 days to 22 minutes (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>), which turned a frequent audit finding into a monitored control. Screening and agreements matter, but timely revocation removes the largest share of insider access risk.

<a id="sec_22_1_5"></a>

### 22.1.5 Security Awareness and Culture

**Definition.** Security awareness and culture are the knowledge, attitudes and behaviours of staff that affect security, and the programmes that shape them.

**Purpose.** They help people recognize threats, follow secure practices and report problems without fear.

**What it includes.** Role-based training, from store staff to developers to executives. Phishing simulations used for learning rather than blame, with phishing-resistant authentication reducing what is at stake (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Easy reporting of suspicious messages and mistakes. Champions in teams (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Insider risk awareness for managers. Measures of behaviour, such as reporting rates, rather than training completion alone.

**Why it is needed.** Architecture can remove many risks but not all. People who understand why controls exist work with them rather than around them.

Culture is visible in how mistakes are treated. An organization that punishes staff who report clicking a phishing link will receive fewer reports and detect incidents later. Architecture helps here too: when authentication cannot be phished and payment changes require verification, a single human mistake no longer leads to a breach, and reporting it becomes easy.

**Example.** The reference retailer reduced its security policy to six pages approved by the board risk committee, supported by 31 standards owned by the security architects and stored in the same repository as the control framework. Each standard requirement was tagged with its controls and, where possible, its automated check. Personnel security requirements for privileged roles and supplier staff were aligned with the identity governance programme. Phishing simulation reporting rates rose from 18% to 47% over two years, while the click rate became a secondary measure.

> [!WARNING]
>
> ### Common Pitfall
>
> Policies written for auditors. A long policy document restates every framework requirement, is approved once, and is never read by the engineers who must follow it. Keep policies short, write standards as testable requirements, and publish them where engineers work.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where security standards are published and maintained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Document management system | Audiences are mainly non-technical; formal approval workflows | Familiar for governance teams; disconnected from code and checks |
> | Repository with versioned text and checks | Engineering teams consume standards; automation is a goal | Traceable and automatable; governance staff need to adopt new tools |
> | Governance, risk and compliance platform | Large compliance programmes need workflow and reporting | Integrated workflow; standards can become remote from engineers |

<a id="sec-regulatory-landscape"></a>

## 22.2 The Regulatory Landscape

A European retailer faces a growing body of cybersecurity regulation, some aimed at it as an operator, some at the products it sells, and some at the data it processes. Mapping that landscape once into the control framework is the foundation of efficient compliance. <a href="#fig-22-2">Figure 22.2</a> shows the retailer’s regulatory landscape mapped once into the control framework.



<a id="fig-22-2"></a>

![The retailer’s regulatory landscape mapped once into the control framework](../../assets/diagrams/rendered/ch22-regulatory-map.png)

*Figure 22.2: The retailer’s regulatory landscape mapped once into the control framework*



<a id="sec_22_2_1"></a>

### 22.2.1 NIS2

**Definition.** The NIS2 Directive, <span data-source="eu-directive-2022-2555">Directive (EU) 2022/2555</span>, sets cybersecurity obligations for essential and important entities in specified sectors, transposed into national law by each member state.

**Purpose.** Understanding its requirements lets the organization design governance, controls and reporting that satisfy supervisors.

**What it includes.** Article 20, making management bodies responsible for approving and overseeing cybersecurity risk-management measures, with training duties. Article 21, requiring risk-management measures including policies, incident handling, business continuity, supply chain security, secure development, effectiveness assessment, cyber hygiene, cryptography, personnel security, access control and multi-factor authentication. Article 23, setting incident reporting stages. Supervision and penalties, which differ between essential and important entities. National variations in transposition.

**Why it is needed.** NIS2 reaches retailers mainly as digital providers, such as online marketplaces (Annex II). For food, it covers only wholesale distribution and industrial production (Annex II); retail sale alone is out of scope. It makes management personally accountable.

The reference retailer was an important entity because it provides an online marketplace (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). Commission <span data-source="eu-implementing-regulation-2024-2690">Implementing Regulation (EU) 2024/2690</span> details the Article 21 measures for digital providers and defines when an incident at an online marketplace is significant; the retailer’s reporting decision tree uses its thresholds (<a href="#sec_22_2_5">Section 22.2.5</a>). The Article 21 measures map closely to the architecture of this book; the main new work was in governance — board approval and training — and in incident reporting timelines. Mapping each measure to existing controls showed that most requirements were already met and evidenced.

<a id="sec_22_2_2"></a>

### 22.2.2 Data Protection and Payment Obligations

**Definition.** Data protection and payment obligations are the requirements of the <span data-source="eu-regulation-2016-679">GDPR</span> and of <span data-source="pci-dss-4-0-1">PCI DSS</span> that govern the security of personal data and payment card data.

**Purpose.** They are long-standing obligations that the control framework must satisfy alongside newer regulation.

**What it includes.** GDPR Article 32 on security of processing, Articles 33 and 34 on breach notification, and Article 25 on data protection by design (<a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a>). PCI DSS v4.0.1, a contractual standard enforced through card brands and acquirers, with its requirements for the cardholder data environment, scope reduction and validation (Chapters <a href="ch11-network-security-architecture.md#sec-network-security-architecture">11</a> and <a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">18</a>). The interaction between them, such as payment data that is also personal data. Supervisory authorities and assessors as different audiences for overlapping evidence.

**Why it is needed.** These obligations carry significant penalties and contractual consequences and apply to every retailer that takes card payments and serves customers.

PCI DSS is the most prescriptive of the retailer’s obligations and often the most useful source of concrete requirements. Mapping it into the common control framework, rather than running it as a separate programme, lets controls built for PCI DSS also serve <span data-source="eu-directive-2022-2555">NIS2</span> and the GDPR, and vice versa.

<a id="sec_22_2_3"></a>

### 22.2.3 Product Regulation: the Cyber Resilience Act and the AI Act

**Definition.** Product regulation sets security requirements for products placed on the EU market, notably the Cyber Resilience Act (CRA), Regulation (EU) 2024/2847, for products with digital elements, and the AI Act, <span data-source="eu-regulation-2024-1689">Regulation (EU) 2024/1689</span>, for AI systems.

**Purpose.** Understanding them clarifies the organization’s obligations as a buyer, seller and, sometimes, manufacturer of digital products.

**What it includes.** CRA obligations for manufacturers on secure design, vulnerability handling and security updates, with reporting of actively exploited vulnerabilities since 11 September 2026 and full application from December 2027. Obligations for importers and distributors to check conformity before selling products. Own-brand connected products, for which a retailer may be treated as the manufacturer. Procurement benefits as suppliers’ products must comply (Chapter 18). AI Act obligations as deployer and, where relevant, provider of AI systems (<a href="ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">Chapter 20</a>).

Each regulation reaches the retailer in a different role, as the table summarizes.

<a id="tbl-22-1"></a>



Table 22.1: Regulations that reach the retailer, its role and main duties

| Regulation | Retailer’s role | Main security duties |
|:---|:---|:---|
| <span data-source="eu-directive-2022-2555">NIS2</span> | Important entity | Risk-management measures, management accountability, incident reporting |
| <span data-source="eu-regulation-2016-679">GDPR</span> | Controller of personal data | Security of processing, breach notification, data protection by design |
| <span data-source="pci-dss-4-0-1">PCI DSS</span> v4.0.1 | Merchant, by contract | Protection of card data and the systems in scope |
| Cyber Resilience Act | Manufacturer of own-brand connected products; importer or distributor of others | Secure design, vulnerability handling, updates, conformity checks |
| AI Act | Deployer and sometimes provider of AI systems | Duties by risk tier, including robustness and cybersecurity for high-risk systems |



**Why it is needed.** Retailers sell connected products, sometimes under their own brands, and use AI systems. Product regulation creates obligations in roles that security teams may not have considered.

Own-brand products are the surprise for many retailers. A smart kitchen scale or connected toy sold under the retailer’s brand can make the retailer the manufacturer under the CRA, with obligations for vulnerability handling and updates throughout the support period. Identifying such products, and contracting with the actual producers to meet those obligations, is a governance task that falls between product, legal and security teams.

The AI Act’s timetable changed in 2026: the amendments adopted through the digital omnibus moved the obligations for Annex III high-risk systems to 2 December 2027, while the prohibitions and the obligations for general-purpose AI models already apply (<a href="ch20-security-architecture-for-ai-systems.md#sec_20_4_5">Section 20.4.5</a>). The retailer manages both acts through one structure. Its AI management system, built on <span data-source="iso-iec-42001">ISO/IEC 42001</span> alongside the ISMS, holds the AI inventory and records for each system whether the retailer is provider, deployer or neither, and the control framework maps the AI Act’s cybersecurity and logging duties to the same controls that serve the CRA and NIS2, so that one piece of evidence answers all three.

<a id="sec_22_2_4"></a>

### 22.2.4 Contractual and Sector Requirements

**Definition.** Contractual and sector requirements are security obligations imposed through contracts with partners and customers, or through sector rules that apply to parts of the business.

**Purpose.** They complete the picture of external obligations beyond law.

**What it includes.** Requirements from marketplace partners, such as <span data-source="iso-iec-27001">ISO/IEC 27001</span> certification for the scope that serves them (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>). Requirements from financial partners for co-branded cards or consumer credit, which may pass on expectations derived from <span data-source="eu-regulation-2022-2554">DORA</span>. Cyber insurance conditions. Requirements from business customers and public-sector buyers. Data sharing agreements with loyalty and advertising partners. Tracking of each requirement in the control framework.

**Why it is needed.** Contractual requirements are easy to agree and hard to track. Failing them can end commercial relationships or void insurance.

Insurance conditions deserve particular attention. Insurers increasingly require specific controls, such as multi-factor authentication, immutable backups and endpoint detection, and may refuse claims if they were not in place. Recording these conditions as requirements in the framework, with evidence, protects the organization when it most needs the cover.

<a id="sec_22_2_5"></a>

### 22.2.5 Incident Reporting Obligations

**Definition.** Incident reporting obligations are the legal and contractual duties to notify authorities, partners and individuals of security incidents within set timelines.

**Purpose.** Mapping them in advance ensures that the organization can notify correctly and on time during an incident.

**What it includes.** <span data-source="eu-directive-2022-2555">NIS2</span> early warning within 24 hours of becoming aware of a significant incident, incident notification within 72 hours and a final report within one month. <span data-source="eu-regulation-2016-679">GDPR</span> notification to the supervisory authority within 72 hours of becoming aware of a personal data breach, and to individuals without undue delay where risk is high. Card brand and acquirer notification under <span data-source="pci-dss-4-0-1">PCI DSS</span> obligations. CRA reporting for manufacturers since 11 September 2026, through ENISA’s single reporting platform. Contractual notifications to partners. A single decision tree that identifies which obligations an incident triggers.

The main reporting obligations differ in trigger, deadline and recipient, as the table summarizes.

<a id="tbl-22-2"></a>



Table 22.2: Incident reporting obligations: trigger, deadline and recipient

| Obligation | Trigger | Deadline | Recipient |
|:---|:---|:---|:---|
| NIS2 early warning | Significant incident | 24 hours from awareness | Competent authority or CSIRT |
| NIS2 incident notification | Significant incident | 72 hours from awareness | Competent authority or CSIRT |
| NIS2 final report | Significant incident | One month after notification | Competent authority or CSIRT |
| GDPR notification | Personal data breach | 72 hours from awareness | Supervisory authority |
| GDPR communication | Breach with high risk to individuals | Without undue delay | Affected individuals |
| PCI DSS obligations | Suspected compromise of card data | As card brands and acquirer require | Card brands and acquirer |
| CRA early warning | Actively exploited vulnerability or severe incident in an own-brand product | 24 hours from awareness | CSIRT coordinator and ENISA, through the single reporting platform |
| CRA notification | Same | 72 hours from awareness | Same |
| CRA final report | Same | 14 days after a corrective measure is available (vulnerability); one month after notification (incident) | Same |
| CRA importer or distributor | Vulnerability in a product it sells | Without undue delay | Manufacturer |
| CRA importer or distributor | Product presents a significant cybersecurity risk | Immediately | Market surveillance authorities, and the manufacturer |



**Why it is needed.** A single incident can trigger several obligations with different timelines, authorities and thresholds. Working them out during the incident wastes the hours that the timelines allow.

The decision tree belongs in the incident response playbooks of [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch18-regulatory-notification.md#sec-notification-map), but its inputs come from architecture: knowing which data a system holds, which services it supports and which suppliers are involved. The data inventory, service mapping and supplier mapping of earlier chapters are what let responders decide within hours whether a 24-hour early warning is due.

**Example.** The reference retailer mapped NIS2, the GDPR, PCI DSS, the CRA, the <span data-source="eu-regulation-2024-1689">AI Act</span> and 14 contractual and insurance requirements into its control framework. The CRA analysis found 23 own-brand products with digital elements, mostly small appliances and toys, for which contracts with producers were updated to cover vulnerability handling and support periods. A single reporting decision tree, owned by the security operations centre and the data protection officer, covered NIS2, GDPR, CRA (for the own-brand products), card brand, insurer and partner notifications.

> [!WARNING]
>
> ### Common Pitfall
>
> A separate compliance programme for each regulation. NIS2, PCI DSS and the GDPR each get a project, a spreadsheet and an evidence request, and engineering teams answer the same questions three times. Map every regulation into one control framework, and collect evidence once for all of them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how new regulation is absorbed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Dedicated programme per regulation | Regulation is very different from existing obligations | Focused; duplicated controls and evidence |
> | Mapping into the common control framework | Regulation overlaps existing frameworks, as most do | Reuses controls and evidence; requires maintained mappings |
> | Wait for guidance and supervisory practice | Requirements unclear and dates distant | Avoids rework; risk of late, rushed compliance |

<a id="sec-compliance-as-code"></a>

## 22.3 Compliance as Code and Continuous Control Monitoring

Compliance traditionally means periodic audits, sampling and manual evidence. Compliance as code expresses controls and policies in machine-readable form, checks them continuously and collects evidence automatically, so that the organization knows its compliance state at any time. <a href="#fig-22-3">Figure 22.3</a> shows compliance as code from catalogue to evidence.



<a id="fig-22-3"></a>

![Compliance as code from catalogue to evidence](../../assets/diagrams/rendered/ch22-compliance-as-code.png)

*Figure 22.3: Compliance as code from catalogue to evidence*



<a id="sec_22_3_1"></a>

### 22.3.1 Controls as Data with OSCAL

**Definition.** The Open Security Controls Assessment Language (<span data-source="nist-oscal">OSCAL</span>), developed by NIST, is a set of machine-readable formats for control catalogues, baselines, system security plans, assessment plans and results.

**Purpose.** It lets controls, their implementations and their assessments be exchanged and processed by tools instead of documents.

**What it includes.** Catalogues of controls, such as the organization’s own catalogue or published frameworks. Profiles that select and tailor controls into baselines. Component definitions describing how a platform or service implements controls. System security plans assembled from components. Assessment plans, results and remediation plans. Tooling to validate, convert and render these formats.

**Why it is needed.** Controls kept in spreadsheets and documents cannot be reused across systems or checked by tools. Machine-readable formats make the control framework of <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a> executable.

Component definitions are the most useful part for architecture. When the landing zone, the identity platform or the service template declares which controls it implements and how, every system built on them inherits those implementations. A system’s security plan then lists only what it adds, and assessors can trace each control to the component that provides it.

<a id="sec_22_3_2"></a>

### 22.3.2 Policy as Code

**Definition.** Policy as code expresses rules as code that tools evaluate automatically against infrastructure, configuration, deployments and requests.

**Purpose.** It enforces standards consistently and early, before non-compliant changes reach production.

**What it includes.** Policies for infrastructure as code checked in pipelines. Admission policies for containers (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>). Cloud organization policies and posture rules (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>). Authorization policies (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Policies stored in repositories with tests, review and versioning. Modes from audit to enforcement. Links from each policy to the standard requirement and control it implements.

**Why it is needed.** Manual review cannot keep pace with hundreds of changes a day. Policy as code applies the same rule to every change.

The same policy should run at every stage. A rule checked in the pipeline in warning mode and enforced at admission, with different versions, produces the failure described in <a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>. Publishing policies as versioned packages consumed by pipelines, admission controllers and posture tools keeps them aligned.

<a id="sec_22_3_3"></a>

### 22.3.3 Continuous Control Monitoring

**Definition.** Continuous control monitoring tests controls automatically and frequently, reporting failures as they occur rather than at the next audit.

**Purpose.** It reduces the time between a control failure and its correction.

**What it includes.** Automated tests per control, such as checking that every privileged account requires phishing-resistant authentication or that every storage location in scope has logging enabled. Test frequency matched to risk, from real time to weekly. Results linked to control owners with service levels for remediation. Dashboards per control, system and regulation. Tests of population completeness, not only configuration (<a href="#sec-governance-worked-example">22.6</a>). Escalation of persistent failures.

**Why it is needed.** Periodic audits find failures months after they start. Continuous monitoring finds them in hours or days.

Coverage is the hidden weakness of automated tests. A test that checks multi-factor authentication settings in the identity provider says nothing about applications that do not use the identity provider. Each automated test should state its population and check that the population is complete, by comparing it with the inventory.

<a id="sec_22_3_4"></a>

### 22.3.4 Evidence Architecture

**Definition.** Evidence architecture defines how evidence of control operation is collected, stored, linked to controls and presented to auditors, assessors and supervisors.

**Purpose.** It lets the organization answer evidence requests from a single store, without asking engineers to gather material repeatedly.

**What it includes.** An evidence store holding automated test results, configuration snapshots, logs, reports and attestations. Links from each evidence item to controls, systems, regulations and periods. Retention aligned with audit cycles. Integrity protection, so evidence cannot be altered after collection. Freshness indicators. Views per audience, such as a <span data-source="pci-dss-4-0-1">PCI DSS</span> assessor or an <span data-source="eu-directive-2022-2555">NIS2</span> supervisor. Access controls, since evidence can reveal weaknesses.

**Why it is needed.** Evidence gathered manually for each audit consumes engineering time and differs between audits, undermining confidence.

Freshness and integrity make automated evidence credible. An assessor who can see that a test result was produced yesterday by an automated job, stored immutably and linked to the control and system it covers, can rely on it more than on a screenshot. Evidence that has not been refreshed within its expected interval should count as missing.

<a id="sec_22_3_5"></a>

### 22.3.5 Assurance Lines and Audit

**Definition.** Assurance lines distinguish the roles of management, which owns and operates controls; risk and compliance functions, which oversee them; and internal audit, which independently assesses them.

**Purpose.** They clarify who does what in assurance and avoid gaps and duplication.

**What it includes.** First line: product, platform and operations teams that implement and operate controls, with continuous monitoring. Second line: security risk and compliance functions that set standards, monitor and challenge. Third line: internal audit that provides independent assurance to the board. External auditors, assessors and supervisors. Shared use of evidence across lines, with independence preserved.

**Why it is needed.** Without clear roles, teams receive overlapping requests from compliance, audit and security, and nobody provides independent assurance.

Continuous monitoring changes the work of each line. The first line sees failures directly and fixes them; the second line focuses on standards, trends and challenge; internal audit tests whether the monitoring itself is complete and reliable. That last role is crucial, because an organization that trusts its automated tests without checking them can be confidently wrong.

**Example.** The reference retailer expressed its control catalogue and baselines in <span data-source="nist-oscal">OSCAL</span>, and the landing zone, identity platform and service templates published component definitions. Policies as code covered infrastructure pipelines, container admission and cloud posture, sharing versioned packages. Continuous control monitoring tested 155 of its 180 controls automatically, at frequencies from hourly to weekly. Evidence flowed into an immutable evidence store with freshness indicators and views for the <span data-source="pci-dss-4-0-1">PCI DSS</span> assessor, the <span data-source="iso-iec-27001">ISO/IEC 27001</span> auditor and the <span data-source="eu-directive-2022-2555">NIS2</span> supervisor.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting green dashboards. Automated tests report all controls passing, but some tests check only a subset of systems, and others have stopped receiving data. Test population completeness against the inventory, treat stale evidence as a failure, and have internal audit review the monitoring itself.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a control’s operation is evidenced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Periodic manual evidence | Controls that are procedural or rarely exercised | Simple; point-in-time and labour-intensive |
> | Automated tests with stored results | Technical controls with machine-readable state | Continuous and cheap per test; coverage must be checked |
> | Attestation by control owners with sampling | Controls involving judgement, such as access reviews | Captures human controls; relies on owner diligence |

<a id="sec-exceptions-risk-acceptance"></a>

## 22.4 Exceptions and Risk Acceptance

No organization meets every standard everywhere. Exceptions acknowledge that reality; risk acceptance makes it a deliberate decision by someone with the authority to take the risk. <a href="#fig-22-4">Figure 22.4</a> shows the exception and risk acceptance path.



<a id="fig-22-4"></a>

![The exception and risk acceptance path](../../assets/diagrams/rendered/ch22-exceptions.png)

*Figure 22.4: The exception and risk acceptance path*



<a id="sec_22_4_1"></a>

### 22.4.1 The Exception Process

**Definition.** The exception process handles requests to deviate from a standard, assessing the risk, deciding on approval and tracking the exception until it closes.

**Purpose.** It keeps deviations visible, justified and temporary.

**What it includes.** A request stating the standard, the scope, the reason, the risk and proposed compensating controls. Assessment by security architects within a defined time, such as two working days for routine requests (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Approval by an authority matched to the risk. An end date and owner. Registration in an exception register linked to the risk register and the control framework. Reminders and review before expiry.

**Why it is needed.** Without a process, deviations are granted informally or simply happen, and nobody knows how far the estate departs from its standards.

Speed makes the process work. If an exception takes weeks, teams deviate without asking. A fast, predictable process with clear criteria brings deviations into the open, where they can be managed. The reference retailer’s practice set a two-day target for routine exceptions, which most teams found acceptable.

<a id="sec_22_4_2"></a>

### 22.4.2 Compensating Controls

**Definition.** Compensating controls are alternative measures that reduce the risk of a deviation from a standard to an acceptable level.

**Purpose.** They allow necessary exceptions while limiting their risk.

**What it includes.** Controls that address the same risk as the requirement they replace, such as network isolation for a system that cannot be patched or additional monitoring for a system without multi-factor authentication. Evidence that the compensating control operates. <span data-source="pci-dss-4-0-1">PCI DSS</span>’s defined approach to compensating controls and its customized approach for meeting requirement objectives differently. Review of compensating controls as conditions of the exception.

**Why it is needed.** An exception without compensating controls simply accepts the full risk. Compensating controls make most exceptions tolerable.

Compensating controls should be specified as precisely as the requirements they replace, and monitored the same way. An exception approved on condition of “enhanced monitoring” that nobody defines or checks provides no compensation. The best compensating controls are patterns, such as the legacy protocol wrapping of <a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a> or the device isolation of <a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a>, reused across many exceptions.

<a id="sec_22_4_3"></a>

### 22.4.3 Risk Acceptance Authority

**Definition.** Risk acceptance authority defines who may accept which levels of risk, usually tied to roles and to the risk appetite set by the board.

**Purpose.** It ensures that risks are accepted by people accountable for the business consequences, not by those who would bear none.

**What it includes.** Authority levels by risk rating, from team leads for low risks to executives for high risks and the board for risks beyond appetite. Business owners, not security staff, as acceptors of business risk. Time limits on acceptance, such as twelve months at most. Conditions that end the acceptance if they lapse, such as a monitored control falling below a threshold (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>). Records of each acceptance with its rationale.

**Why it is needed.** Security teams that accept risks on behalf of the business become accountable for decisions they do not control. Business owners who accept risks understand their trade-offs.

The reference retailer’s rule that acceptances are made by a business director, for at most twelve months, with a monitored condition (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>), illustrates the pattern. The CFO’s acceptance of a store payment risk that lapsed automatically if endpoint detection coverage in stores fell below 98% (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>) tied the decision to an observable fact.

<a id="sec_22_4_4"></a>

### 22.4.4 Managing the Exception Portfolio

**Definition.** Exception portfolio management treats the set of open exceptions as a whole, analysing trends, concentrations and ageing.

**Purpose.** It shows where standards are failing systematically and where risk is accumulating.

**What it includes.** Reports of open exceptions by standard, system, business service, owner and age. Overdue exceptions and repeated renewals. Concentrations, such as many exceptions on one platform or for one standard. Exceptions linked to the important business services they affect. Reporting to the design authority and risk committee. Targets for reducing long-standing exceptions.

**Why it is needed.** Individual exceptions may each be reasonable, but together they can leave an important service far from its standards.

Renewal counts are revealing. An exception renewed four times is not temporary; it is either a standard that does not fit or a system that needs investment. Reporting repeated renewals to the people who can fund replacement or change standards moves the problem from the exception register to a decision.

<a id="sec_22_4_5"></a>

### 22.4.5 Learning from Exceptions

**Definition.** Learning from exceptions uses patterns in exception requests to improve standards, patterns and platforms.

**Purpose.** It reduces future exceptions by fixing their causes.

**What it includes.** Periodic review of exception reasons. Standards revised where they are unrealistic or unclear. New patterns or platform features where many teams need the same deviation. Investment proposals where legacy systems drive exceptions. Communication of changes to teams. Measures of exceptions per standard over time.

**Why it is needed.** Exceptions are feedback. A standard that generates many exceptions is telling the practice something.

Many exceptions come from missing capabilities rather than resistant teams. When ten teams ask for exceptions to the logging standard because their SaaS services cannot forward logs, the answer may be a log collection pattern for SaaS rather than ten exceptions. Treating the exception register as a backlog for the practice turns governance into improvement.

**Example.** The reference retailer’s exception register held about 140 open exceptions at the end of the first year, 61% with compensating controls defined as patterns. Analysis found that 22 concerned logging for SaaS services, which led to a SaaS log collection pattern that closed 17 of them. Exceptions renewed more than twice were reported to the design authority, which funded replacement of two legacy systems that accounted for 14 exceptions. Risk acceptances above the executive threshold were reported to the board risk committee every six months.

> [!WARNING]
>
> ### Common Pitfall
>
> Exceptions without end dates. An exception is approved “until the system is replaced”, the replacement slips for years, and the register fills with permanent deviations nobody reviews. Give every exception an end date and owner, and escalate renewals to people who can fund the fix.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who accepts a residual security risk.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Security team | Low risks with no business trade-off | Fast; security becomes accountable for business decisions |
> | Business owner with security advice | Most risks affecting a service or process | Accountability matches consequences; requires clear risk explanation |
> | Executive committee or board | Risks beyond appetite or affecting several services | Highest authority; slower, reserved for significant decisions |

<a id="sec-board-reporting"></a>

## 22.5 Reporting to the Board

The board is accountable for the organization’s cybersecurity risk, and under <span data-source="eu-directive-2022-2555">NIS2</span> its members can be held personally responsible. Board reporting must help directors understand risk, make decisions and oversee management, in the limited time they have. <a href="#fig-22-5">Figure 22.5</a> shows reporting security risk to the board.



<a id="fig-22-5"></a>

![Reporting security risk to the board](../../assets/diagrams/rendered/ch22-board-reporting.png)

*Figure 22.5: Reporting security risk to the board*



<a id="sec_22_5_1"></a>

### 22.5.1 Board Responsibilities

**Definition.** Board responsibilities for cybersecurity are the duties of directors to set risk appetite, approve key measures, oversee management and ensure their own competence.

**Purpose.** Understanding them shapes what the board needs from security architecture and reporting.

**What it includes.** Setting cybersecurity risk appetite and tolerances (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Approving the security strategy, policy and major investments. Overseeing implementation of risk-management measures, as <span data-source="eu-directive-2022-2555">NIS2</span> Article 20 requires of management bodies. Receiving reports on incidents, risks and compliance. Training to gain sufficient knowledge to identify risks and assess practices. Delegation to a committee, such as a risk or audit committee, with reporting to the full board.

**Why it is needed.** Directors who do not understand their responsibilities either disengage or micromanage. Both weaken governance.

NIS2 makes training an explicit duty. The reference retailer’s board received annual cybersecurity training, combined with an exercise on a ransomware scenario (Chapter 21), which proved more effective than presentations alone. Directors who have faced the decisions of a simulated crisis ask better questions of management.

<a id="sec_22_5_2"></a>

### 22.5.2 Risk-Based Reporting

**Definition.** Risk-based reporting presents cybersecurity to the board in terms of risks to the business, their trends against appetite and the decisions required.

**Purpose.** It connects security to the outcomes directors care about: revenue, customers, compliance and reputation.

**What it includes.** Top risk scenarios with their estimated exposure and trend (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Position against risk appetite and tolerances. Important business services and their resilience. Major incidents and near misses. Significant risk acceptances and exceptions. Investment decisions needed, with options and expected risk reduction. Regulatory and audit status.

**Why it is needed.** Reports full of operational metrics, such as numbers of blocked attacks or patched systems, do not tell directors whether the organization is safe enough or what to decide.

Quantified scenarios help. Telling the board that the store ransomware scenario’s 90th-percentile loss fell from 21 million euros to a modelled 5 million, for an investment of 2.3 million, speaks the language of business decisions. After delivery, the loss was re-estimated at about 6 million (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Even where full quantification is not possible, ranges and trends against agreed tolerances are more useful than colour ratings.

<a id="sec_22_5_3"></a>

### 22.5.3 Board Metrics and Narratives

**Definition.** Board metrics are a small set of measures selected to show the state and trend of cybersecurity risk; narratives explain what they mean and what is being done.

**Purpose.** They give the board a consistent, comparable view over time without overwhelming detail.

**What it includes.** A handful of key risk indicators linked to top scenarios, such as identities with paths to domain administration, critical vulnerabilities beyond service levels on internet-facing systems, phishing-resistant authentication coverage, immutable backup coverage of important services and measured recovery time. Targets and thresholds. Trends over several periods. A short narrative per report highlighting changes, risks and decisions. Consistency between reports, with changes to metrics explained. <a href="ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">Chapter 23</a> covers metric design in depth.

**Why it is needed.** Directors need to see change over time. Metrics that vary between reports, or narratives without data, prevent oversight.

The narrative matters as much as the numbers. One page that says what changed, why, what risk remains and what the board must decide, supported by a few metrics with trends, is read. Thirty slides of charts are not. The reference retailer’s board pack followed the one-page scorecard format used by its enterprise architecture function.

<a id="sec_22_5_4"></a>

### 22.5.4 Regulatory and Audit Reporting

**Definition.** Regulatory and audit reporting covers the formal reports the organization provides to supervisors, assessors, auditors and certification bodies, and the board’s oversight of them.

**Purpose.** It ensures that external reporting is accurate, consistent and overseen.

**What it includes.** <span data-source="eu-directive-2022-2555">NIS2</span> supervisory questionnaires, inspections and incident reports. <span data-source="pci-dss-4-0-1">PCI DSS</span> reports on compliance and attestations. <span data-source="iso-iec-27001">ISO/IEC 27001</span> certification audits. Internal audit reports to the audit committee. Data protection authority interactions. Consistency between what the organization tells regulators and what it tells the board. Tracking of findings and commitments.

**Why it is needed.** Inconsistent statements to different audiences undermine credibility and can create legal exposure.

The evidence architecture (<a href="#sec_22_3_4">22.3.4</a>) is what keeps external reporting consistent. When the NIS2 questionnaire, the PCI DSS assessment and the board report draw on the same control results, the organization tells one story. Commitments made to regulators, such as remediation dates, should be tracked in the same register as other findings, with the board informed of any at risk.

<a id="sec_22_5_5"></a>

### 22.5.5 Board Engagement and Exercises

**Definition.** Board engagement covers the ways directors interact with cybersecurity beyond receiving reports, including deep dives, site visits and crisis exercises.

**Purpose.** It builds directors’ understanding and prepares them for their role in a crisis.

**What it includes.** Annual deep dives on top risks or important services. Briefings on threat landscape and regulation. Participation in crisis exercises (<a href="ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">Chapter 21</a>). Meetings with external experts or assessors. Clear roles for directors during incidents, such as approving disclosures or ransom decisions. Evaluation of the board’s own effectiveness on cybersecurity.

**Why it is needed.** Directors who have only read reports are unprepared for the decisions a severe incident demands.

Exercises reveal governance gaps that reports hide. In the reference retailer’s first board exercise, directors discovered that nobody had defined who could authorize the isolation of all stores, or who would speak to the press. Both were resolved before they were needed.

**Example.** The reference retailer’s board risk committee received a security report every six months (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>), with a one-page scorecard of eight key risk indicators, top scenarios with quantified exposure, significant acceptances and decisions requested. The full board received annual training combined with a ransomware exercise. <span data-source="eu-directive-2022-2555">NIS2</span>, <span data-source="pci-dss-4-0-1">PCI DSS</span> and <span data-source="iso-iec-27001">ISO/IEC 27001</span> reporting drew on the shared evidence store, and commitments to supervisors were tracked in the findings register. The chief information security officer and chief architect presented jointly, linking risk to architecture decisions.

> [!WARNING]
>
> ### Common Pitfall
>
> Reporting activity instead of risk. The board receives counts of blocked emails, training completions and patched servers, and cannot tell whether the organization is more or less exposed than last year. Report top risks against appetite, trends of a few key indicators and the decisions needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how security risk is presented to the board.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Qualitative heat maps | Early maturity; little data for quantification | Easy to produce; subjective and hard to compare over time |
> | Key risk indicators with targets and trends | Most organizations with monitored controls | Objective and comparable; indicators must be well chosen |
> | Quantified scenarios with financial ranges | Large decisions and mature risk practice | Speaks business language; requires calibrated estimates and explanation |

<a id="sec-governance-worked-example"></a>

## 22.6 Worked Example — One Evidence Model for NIS2, DORA-Style Suppliers and PCI DSS

**Context and constraints.** The common control framework of <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a> had reduced duplicated controls, but evidence was still assembled largely by hand. Automated evidence covered 74% of controls, yet each request — the annual <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment, the <span data-source="iso-iec-27001">ISO/IEC 27001</span> surveillance audit, the first <span data-source="eu-directive-2022-2555">NIS2</span> supervisory questionnaire and the supplier register modelled on <span data-source="eu-regulation-2022-2554">DORA</span> (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>) — still needed weeks of coordination. Preparing for the PCI DSS assessment took about nine weeks, and answering the NIS2 questionnaire took about six. Evidence was spread across tools, spreadsheets and shared folders, with no consistent link to controls or periods. The compliance lead wanted one evidence model that served all audiences, within a year, without adding work for engineering teams.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-22-3"></a>



Table 22.3: Options considered for one evidence model across NIS2, suppliers and PCI DSS

| Option | Description | Main drawback |
|:---|:---|:---|
| Governance, risk and compliance platform with manual uploads | Central platform where owners upload evidence per request | Centralizes storage but keeps manual collection |
| Separate automation per regulation | Automate evidence for PCI DSS first, then NIS2 and others separately | Duplicated pipelines and inconsistent results across audiences |
| One evidence model on controls as data | <span data-source="nist-oscal">OSCAL</span> catalogue and component definitions, continuous tests, immutable evidence store, audience views | Initial modelling effort and dependence on inventory quality |



**Outcome.** The compliance lead chose one evidence model on controls as data. The control catalogue, with mappings to PCI DSS, NIS2 Article 21, ISO/IEC 27001 Annex A and the supplier register requirements, was expressed in OSCAL. The landing zone, identity platform, service templates, endpoint platform and store site template published component definitions declaring the controls they implemented. Continuous tests were written for each technical control, each stating its population and comparing it with the inventory. Results, configuration snapshots and attestations flowed into an immutable evidence store, tagged by control, component, system, regulation and period, with freshness rules under which stale evidence counted as failed. Views were built for the PCI DSS assessor, the ISO auditor, the NIS2 supervisor and the board scorecard. Supplier evidence from the third-party inventory (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>) was linked to the same controls.

**Costs and measures.** The work took about ten months and cost about 600,000 euros, mostly in modelling, test development and integration. Automated evidence rose from 74% to 86% of controls. Preparation for the PCI DSS assessment fell from about nine weeks to four, and the second NIS2 questionnaire was answered in eight working days instead of six weeks. Control failures were detected within a day in most cases instead of at the next audit. Evidence requests to engineering teams fell by a further 50% compared with the year after the control framework was introduced.

**Failure scenario.** Four months after go-live, an internal audit review of the monitoring found that the multi-factor authentication control had shown green throughout, while 11 administrator accounts in a legacy finance application outside single sign-on had used passwords alone. The automated test checked policies in the identity provider, and its population was the set of applications federated with it, not the inventory of applications with administrator accounts. No compromise was found, but the control had been reported as effective to the board and in the NIS2 questionnaire. The team corrected the statement to the supervisor, added the application to single sign-on, and changed every automated test to compare its population with the full inventory, flagging systems outside the population as failures. Internal audit added a yearly review of test populations to its plan.

> [!NOTE]
>
> ### Review Checklist — Security Governance, Compliance and Regulation
>
> - □ Policies are short and board-approved; standards are testable, owned, versioned and linked to controls and checks.
> - □ Personnel security covers screening, role changes and timely revocation, and awareness measures behaviour and reporting.
> - □ NIS2, the <span data-source="eu-regulation-2016-679">GDPR</span>, PCI DSS, the CRA, the <span data-source="eu-regulation-2024-1689">AI Act</span> and contractual requirements are mapped into one control framework.
> - □ A single decision tree covers all incident reporting obligations and their timelines.
> - □ Controls are expressed as data, policies as code, and evidence is collected automatically with coverage and freshness checks.
> - □ Exceptions have owners, end dates, compensating controls and acceptance by accountable business owners.
> - □ Board reporting shows top risks against appetite, a few key indicators with trends, and the decisions required.

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- Policies state what is required, standards say how and procedures say who does what; personnel security applies them to people from hiring to departure.
- A European retailer faces regulation as operator, as seller of products and as processor of data, and mapping it once into the control framework avoids parallel programmes.
- Compliance as code expresses controls in machine-readable form, checks them continuously and produces evidence as a by-product.
- Exceptions acknowledge that no organization meets every standard everywhere; risk acceptance makes them deliberate decisions by someone with authority.
- Board reporting must help directors understand risk, decide and oversee, and under <span data-source="eu-directive-2022-2555">NIS2</span> they can be held personally responsible.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  What are the trade-offs of publishing security standards in a document system, a repository with checks or a GRC platform (<a href="#sec-policy-architecture">Section 22.1</a>)?
2.  Why does mapping new regulation into the common control framework scale better than a programme per regulation (<a href="#sec-regulatory-landscape">Section 22.2</a>)?
3.  When should a control’s operation be evidenced by automated tests rather than periodic manual evidence or attestation (<a href="#sec-compliance-as-code">Section 22.3</a>)?
4.  Who should accept a residual security risk, and why do most risks belong with the business owner (<a href="#sec-exceptions-risk-acceptance">Section 22.4</a>)?
5.  In the evidence model example, why did the MFA control show green while some administrators used passwords alone, and how were automated tests changed (<a href="#sec-governance-worked-example">Section 22.6</a>)?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- Directive (EU) 2022/2555 on measures for a high common level of cybersecurity across the Union (NIS2).
- Commission Implementing Regulation (EU) 2024/2690 laying down rules for the application of Directive (EU) 2022/2555, 2024.
- Regulation (EU) 2022/2554 on digital operational resilience for the financial sector (DORA).
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act).
- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- National Institute of Standards and Technology. *Open Security Controls Assessment Language (OSCAL)*. NIST, current version.
- Ray, J. *Policy as Code: Improving Cloud Native Security*. O’Reilly, 2024.

<!-- /library -->

---

← [21. Cyber Resilience Architecture](ch21-cyber-resilience-architecture.md) · [Contents](../../README.md) · [23. Measuring and Evolving Security Architecture](ch23-measuring-and-evolving-security-architecture.md) →
