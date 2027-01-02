← [2. The Security Architecture Practice](ch02-security-architecture-practice.md) · [Contents](../../README.md) · [4. Security Risk Engineering](ch04-security-risk-engineering.md) →

<a id="sec-security-frameworks"></a>

# 3. Security Frameworks and Reference Architectures

No security architect starts from a blank page. Decades of practice have been distilled into methods, outcome frameworks, management-system standards, prioritized control sets and published reference architectures. Each answers a different question. SABSA answers *how do we derive security from business needs and trace it back?* The <span data-source="nist-csf-2">NIST Cybersecurity Framework</span> answers *which outcomes should a cybersecurity programme achieve, and how far along are we?* <span data-source="iso-iec-27001">ISO/IEC 27001</span> answers *how do we run information security as a managed, auditable system?* The <span data-source="cis-controls-8-1">CIS Controls</span> answer *which technical safeguards come first?* Reference architectures answer *what does a good design for this kind of problem look like?* Used together, with clear roles, they save effort and give the organization a shared language with auditors, regulators and suppliers. Used as competing checklists, they multiply work and hide the business. The *Enterprise Architecture Handbook* introduces SABSA in [Section 15.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-sabsa) and the main control frameworks in [Section 15.5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks); the *Solutions Architecture Handbook* shows how one solution derives its requirements from them in [Section 13.1.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_1_2). This chapter goes deeper: how each framework is structured, what it is good and bad at, and how to combine them into one target profile that drives design.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The organization has adopted several frameworks and teams answer the same questions for each.
> - Management asks “how mature are we?” and the answer is a list of audit findings.
> - A certification or a customer requires ISO/IEC 27001 and nobody knows what scope to choose.
> - Engineers ask which hardening standard applies to a new platform.
> - A new initiative needs a reference architecture and the team is about to copy a vendor diagram.

> [!TIP]
>
> ### Key Takeaway
>
> Give each framework one job: SABSA to derive and trace security from business attributes, NIST CSF 2.0 to express current and target outcomes, ISO/IEC 27001 to run the management system, the CIS Controls and Benchmarks to prioritize and harden, and reference architectures to reuse proven designs. Anchor them in one common control framework and one target profile per important business service.

<a id="sec-sabsa-in-depth"></a>

## 3.1 SABSA in Depth

SABSA is the most complete method for building a security architecture from business requirements. Its value lies less in its well-known matrix than in three disciplines: describing business needs as measurable attributes, deriving controls layer by layer, and keeping traceability in both directions so that every control can be justified and every requirement can be shown to be met. <a href="#fig-3-1">Figure 3.1</a> shows the SABSA layers.



<a id="fig-3-1"></a>

![The SABSA layers](../../assets/diagrams/rendered/ch03-sabsa-layers.png)

*Figure 3.1: The SABSA layers*



<a id="sec_3_1_1"></a>

### 3.1.1 Layers, Views and the Matrix

**Definition.** The SABSA matrix arranges security architecture into layers, each representing the view of a stakeholder, crossed with six questions: what (assets), why (motivation and risk), how (process), who (people and organization), where (location) and when (time).

**Purpose.** It ensures that each layer answers all six questions and that each decision at one layer is realized at the layer below.

**What it includes.** The contextual layer (the business view: business assets, goals, risks, roles, geography and time dependencies). The conceptual layer (the architect’s view: business attributes profile, control objectives, security strategies, trust framework, domain model, time management concepts). The logical layer (the designer’s view: information assets, policies, security services, entity schema and privilege profiles, security domain definitions, security processing cycles). The physical layer (the builder’s view: data assets, rules and practices, mechanisms, users and interfaces, platform and network infrastructure, control structure execution). The component layer (the tradesman’s view: products, tools, standards, identities and functions, locators and step timing). The service management layer, which runs alongside the other five with its own matrix for operating and measuring the architecture.

**Why it is needed.** Most security architectures are strong at one layer and absent at others: a rich product inventory without control objectives, or a policy set without mechanisms. The matrix makes the gaps visible cell by cell.

In practice, few organizations fill all thirty-six cells formally. The useful habit is to ask, for each design, which layer a statement belongs to and whether the layers above and below it exist. A firewall rule (component) with no security domain definition (logical) and no trust framework (conceptual) is a rule nobody can justify or safely remove.

<a id="sec_3_1_2"></a>

### 3.1.2 Business Attribute Profiling in Practice

**Definition.** A business attribute profile selects, from SABSA’s taxonomy, the attributes that matter for a business service, defines each in the service’s own terms and attaches a metric and a target.

**Purpose.** It converts vague demands such as “secure” or “compliant” into requirements that can be designed, tested and reported.

**What it includes.** Attribute selection with the business owner, typically eight to fifteen attributes per service. A definition for each, such as *accurate: prices charged at the till match the published price*. A measurement approach, such as a daily reconciliation of till prices with the pricing service. A target and a tolerance, such as zero unexplained differences per store per day. Priorities that resolve conflicts, for example *available* above *access-controlled* for stock lookup in stores, the reverse for refunds.

**Why it is needed.** Attributes are the only part of a security architecture that business owners can read, challenge and own. Without them, control decisions are made by technologists on assumptions about business priorities that nobody has checked.

Profiles should be reused. Most organizations find that their important business services cluster into a handful of profiles — customer-facing transactional, internal operational, analytical, safety-related — with small variations. Starting from a shared profile and recording only the differences keeps the exercise short and the results comparable across services.

<a id="sec_3_1_3"></a>

### 3.1.3 Two-Way Traceability

**Definition.** Two-way traceability links every element of the security architecture upwards to the business requirement it serves and downwards to the mechanisms and components that realize it.

**Purpose.** Upward traces justify controls; downward traces prove that requirements are met.

**What it includes.** A chain from business attribute to control objective, from control objective to security service, from service to mechanism, and from mechanism to component and its configuration. Completeness checks: every attribute has at least one control objective, every component traces to a service. Orphan detection: components or rules with no upward trace are candidates for removal. Tooling, usually the architecture repository or the common control framework, rather than documents.

**Why it is needed.** Without upward traces, controls accumulate and nobody dares remove them. Without downward traces, an auditor’s question such as “how do you ensure price integrity in stores?” triggers weeks of research. Traceability turns both into queries.

Traceability is expensive if done by hand for everything. The pragmatic approach is to trace fully for the important business services and their supporting assets, and to rely on standards and paved roads, traced once, for the rest of the estate. The control framework of <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a> is where these traces live.

<a id="sec_3_1_4"></a>

### 3.1.4 Strategy, Lifecycle and Multi-Tiered Controls

**Definition.** SABSA’s lifecycle — strategy and planning, design, implementation, and management and measurement — and its multi-tiered control strategy together describe how the architecture is built, operated and improved.

**Purpose.** They keep the architecture alive after design and ensure controls are layered rather than singular.

**What it includes.** Strategy and planning covering the contextual and conceptual layers. Design covering the logical, physical and component layers. Implementation through projects and platforms. Management and measurement through the service management layer, with performance targets derived from the attribute profile. A multi-tiered control strategy that combines deterrent, preventive, containment, detective and recovery controls for each significant risk, so that the failure of one tier does not mean the failure of the defence.

**Why it is needed.** Many architectures stop at prevention. The multi-tiered view asks, for each risk, what happens when the preventive control fails: what contains the damage, how fast it is detected and how service is recovered. That question connects security architecture to the resilience work of Part V.

The lifecycle also gives measurement a home. The metrics chosen during attribute profiling become the service management targets, so the same numbers that justified the design are the ones reported in operation, and a drift in them signals that the design needs attention.

<a id="sec_3_1_5"></a>

### 3.1.5 Using SABSA Pragmatically

**Definition.** Pragmatic use of SABSA applies its disciplines in proportion to risk and combines them with outcome frameworks and control catalogues rather than replacing them.

**Purpose.** It captures SABSA’s benefits without turning security architecture into a documentation programme.

**What it includes.** Attribute profiles for important business services only. Full traceability for those services, light traceability through standards for the rest. Use of the matrix as a review aid rather than a template to fill. Mapping of SABSA control objectives to the common control framework so that one control catalogue serves both SABSA traces and external frameworks. Training for architects in the method; awareness, not certification, for delivery teams.

**Why it is needed.** SABSA’s reputation for heaviness comes from attempts to apply all of it everywhere. Its core ideas — start from the business, measure attributes, trace both ways, layer controls — are cheap and powerful when applied where the risk is concentrated.

A useful sign that SABSA is applied well is that business owners quote their own attribute targets in steering meetings. A sign that it is applied badly is a repository of completed matrices that nobody opens after the review.

**Example.** The reference retailer used SABSA only for its six important business services. Each service received an attribute profile of nine to thirteen attributes, built in one workshop with the business owner from two shared starting profiles: customer-facing transactional and store operational. Traceability from attribute to component was kept in the common control framework, and the architecture repository linked each component to its controls. Orphan analysis of store network rules against the store sales profile found 37 rules with no upward trace, of which 31 were removed after testing.

> [!WARNING]
>
> ### Common Pitfall
>
> Filling the matrix instead of using it. Teams complete every cell for every system, the documents are approved and filed, and controls are still chosen from vendor catalogues. Profile the important services, trace their controls, and use the matrix as a question list in reviews.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how widely to apply SABSA traceability.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full traceability for the whole estate | Small estate; strong regulatory demand for traceability | Complete justification; high effort to build and maintain |
> | Full for important services, standards for the rest | Most enterprises | Effort where risk is concentrated; relies on standards being traced once |
> | Attribute profiles only, no traces | Early-stage practice | Quick business alignment; controls remain hard to justify or remove |

<a id="sec-nist-csf"></a>

## 3.2 NIST Cybersecurity Framework 2.0 and Profiles

The <span data-source="nist-csf-2">NIST Cybersecurity Framework</span> (CSF) 2.0, published in February 2024, is an outcome framework: it states what a cybersecurity programme should achieve, not how. Its strength is a structure that boards, regulators and suppliers understand, and a profile mechanism that expresses where the organization is and where it wants to be. Its weakness, if used alone, is that outcomes do not design anything. <a href="#fig-3-2">Figure 3.2</a> shows NIST CSF 2.0 functions, with Govern around the others.



<a id="fig-3-2"></a>

![NIST CSF 2.0 functions, with Govern around the others](../../assets/diagrams/rendered/ch03-csf-functions.png)

*Figure 3.2: NIST CSF 2.0 functions, with Govern around the others*



<a id="sec_3_2_1"></a>

### 3.2.1 Functions, Categories and Subcategories

**Definition.** The CSF Core organizes cybersecurity outcomes into six functions — Govern, Identify, Protect, Detect, Respond and Recover — divided into 22 categories and 106 subcategories.

**Purpose.** It gives a technology-neutral, hierarchical vocabulary for what cybersecurity must achieve.

**What it includes.** Govern (GV) for context, risk strategy, roles, policy, oversight and supply chain. Identify (ID) for asset management, risk assessment and improvement. Protect (PR) for identity management and access control, awareness and training, data security, platform security and technology infrastructure resilience. Detect (DE) for continuous monitoring and adverse event analysis. Respond (RS) for incident management, analysis, reporting and communication, and mitigation. Recover (RC) for incident recovery plan execution and communication. Each subcategory is a short outcome statement, such as the one requiring that the confidentiality, integrity and availability of data at rest are protected.

The six functions divide the outcomes of the framework as the table shows; Govern frames the other five.

<a id="tbl-3-1"></a>



Table 3.1: The six functions of NIST CSF 2.0 and example categories

| Function | Focus | Example categories |
|:---|:---|:---|
| Govern (GV) | Direction and oversight | Organizational context, risk strategy, roles, policy, supply chain |
| Identify (ID) | Understanding what must be protected | Asset management, risk assessment, improvement |
| Protect (PR) | Safeguards | Identity and access control, awareness, data security, platform security |
| Detect (DE) | Finding attacks and anomalies | Continuous monitoring, adverse event analysis |
| Respond (RS) | Acting on a detected incident | Incident management, analysis, reporting, mitigation |
| Recover (RC) | Restoring assets and operations | Recovery plan execution, communication |



**Why it is needed.** Outcome statements are stable across technologies. A subcategory written in 2024 applies equally to a store network and a serverless platform, which makes the CSF a durable backbone for reporting even as the architecture changes underneath.

Version 2.0 consolidated version 1.1’s 108 subcategories into 106 outcomes and reorganized several categories; programmes built on 1.1 need a mapping exercise, which NIST supports with published crosswalks. The stability of the six functions makes this a relabelling more than a redesign.

<a id="sec_3_2_2"></a>

### 3.2.2 The Govern Function

**Definition.** Govern, new in <span data-source="nist-csf-2">CSF 2.0</span>, establishes and monitors the organization’s cybersecurity risk management strategy, expectations and policy.

**Purpose.** It places cybersecurity within enterprise risk management and makes governance an explicit outcome rather than an assumption.

**What it includes.** Six categories: organizational context (mission, stakeholders, legal and regulatory requirements, dependencies), risk management strategy (objectives, appetite and tolerance, integration with enterprise risk), roles, responsibilities and authorities, policy, oversight (review and adjustment of the strategy), and cybersecurity supply chain risk management. Outcomes such as a documented risk appetite and the integration of cybersecurity risk into enterprise risk processes.

**Why it is needed.** Version 1.1 assumed governance existed; many programmes discovered it did not. Govern gives the security architect a place to anchor the mandate (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>), the risk appetite that drives design (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>) and supplier security (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>), and it gives the board the outcomes it is accountable for.

For architects, Govern is also where architecture governance meets cybersecurity governance. The design authority, the exception process and the security architecture debt register are concrete mechanisms that demonstrate several Govern outcomes, and they should be referenced as evidence rather than duplicated by a separate governance programme.

<a id="sec_3_2_3"></a>

### 3.2.3 Organizational and Community Profiles

**Definition.** A CSF Organizational Profile describes an organization’s current or target cybersecurity posture in terms of the Core’s outcomes; a Community Profile is a baseline of target outcomes published for a sector, technology or threat.

**Purpose.** Profiles turn the framework into a gap analysis and a roadmap.

**What it includes.** A scope, such as the whole organization, a business unit or one important business service. A Current Profile recording, for each selected subcategory, what is achieved today and the evidence. A Target Profile recording the desired outcome, its priority and the rationale. Optionally a Community Profile adopted as a starting point. A gap analysis and an action plan, which NIST’s guidance describes as a five-step cycle: scope, gather information, create the profiles, analyse gaps and create an action plan, implement and update.

**Why it is needed.** “Are we secure enough?” has no answer; “which of the outcomes we chose as targets for online ordering are not yet achieved, and what is the plan?” does. Profiles give management a stable, comparable view of progress.

Profiles are most useful when scoped to business services rather than to the whole organization. A single enterprise-wide target hides the fact that store payments and the staff intranet need very different outcomes; a profile per important business service, with a lighter shared profile for the rest, keeps targets proportionate.

<a id="sec_3_2_4"></a>

### 3.2.4 Tiers

**Definition.** CSF Tiers characterize the rigour of an organization’s cybersecurity risk governance and management practices on four levels: Partial (Tier 1), Risk Informed (Tier 2), Repeatable (Tier 3) and Adaptive (Tier 4).

**Purpose.** They describe how risk is managed, complementing profiles, which describe which outcomes are achieved.

**What it includes.** Characteristics of each tier for governance and for risk management, such as whether practices are approved and documented, applied consistently across the organization, and adjusted based on lessons learned and predictive indicators. A selection of target tiers, possibly different for different parts of the organization.

**Why it is needed.** Two organizations can achieve the same outcomes, one through heroic individual effort and one through repeatable, measured processes. Tiers distinguish them. NIST is explicit that tiers are not a maturity model to be maximized: the target tier should match risk and resources.

Architects should resist pressure to target Tier 4 everywhere. Adaptive practices — real-time risk information, continuous adjustment to predictive indicators — are expensive and justified for a few critical areas. Tier 3, repeatable and consistently applied, is a demanding and adequate target for most of the estate.

<a id="sec_3_2_5"></a>

### 3.2.5 Informative References and Implementation Examples

**Definition.** Informative references map CSF outcomes to specific standards, guidelines and control catalogues; implementation examples are short, illustrative actions that achieve an outcome.

**Purpose.** They bridge from outcomes to controls and practices.

**What it includes.** Online, machine-readable references maintained through NIST’s Online Informative References programme and its Cybersecurity and Privacy Reference Tool, linking subcategories to NIST SP 800-53, ISO/IEC 27001, the CIS Controls and others. Implementation examples for each subcategory. Quick-start guides for small organizations, profiles and supply chain topics, and guidance connecting the CSF to enterprise risk management.

**Why it is needed.** Outcomes need controls to be achieved and evidence to be verified. Informative references let the common control framework map once to the CSF and inherit mappings to other standards, reducing the work of multi-framework compliance.

Published mappings are a starting point, not a conclusion. They state that two items address related topics, not that implementing one satisfies the other. The architect still decides, control by control, whether the organization’s implementation meets the outcome, and records the evidence.

**Example.** The reference retailer adopted CSF 2.0 as its reporting framework to the board risk committee. It created a Current and a Target Profile for each of its six important business services and one shared profile for the rest of the estate. Target tiers were Tier 3 for the shared profile and for four services, and Tier 4 only for the governance and detection outcomes of store payments and online ordering. The first assessment recorded 31 subcategories below target across the six services, grouped into nine improvement themes that became roadmap items.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating CSF scores as a maturity league table. Programmes average tier numbers into a single score and push every area towards Tier 4. Report gaps against target profiles per service, set targets by risk, and accept that some outcomes should stay at a lower tier.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of CSF profiles.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One enterprise-wide profile | Small, homogeneous organization | Simple; hides different needs of different services |
> | Profile per business unit | Federated organization with distinct units | Matches accountability; may miss end-to-end services |
> | Profile per important business service plus a shared profile | Resilience regulation; diverse estate | Targets proportionate to impact; more profiles to maintain |

<a id="sec-iso-27001"></a>

## 3.3 ISO/IEC 27001 and 27002

<span data-source="iso-iec-27001">ISO/IEC 27001</span> specifies requirements for an information security management system (ISMS); ISO/IEC 27002 gives guidance on the controls listed in 27001’s Annex A. Together they are the international reference for running information security as a managed, audited system. For the architect, the ISMS is the organizational machine within which architecture decisions are made, risks are treated and controls are evidenced. <a href="#fig-3-3">Figure 3.3</a> shows the ISO/IEC 27001 management system clauses and the Statement of Applicability.



<a id="fig-3-3"></a>

![The ISO/IEC 27001 management system clauses and the Statement of Applicability](../../assets/diagrams/rendered/ch03-isms-cycle.png)

*Figure 3.3: The ISO/IEC 27001 management system clauses and the Statement of Applicability*



<a id="sec_3_3_1"></a>

### 3.3.1 The Management System Clauses

**Definition.** Clauses 4 to 10 of <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> are the mandatory requirements of an ISMS: context, leadership, planning, support, operation, performance evaluation and improvement.

**Purpose.** They ensure information security is planned, resourced, operated, measured and improved as a system, not as a collection of projects.

**What it includes.** Context of the organization, including interested parties, their requirements and the ISMS scope (clause 4). Leadership commitment, policy and roles (clause 5). Planning, including the information security risk assessment and risk treatment processes, the Statement of Applicability and security objectives (clause 6). Support: resources, competence, awareness, communication and documented information (clause 7). Operation, including executing the risk treatment plan (clause 8). Performance evaluation through monitoring, internal audit and management review (clause 9). Improvement through nonconformity handling and continual improvement (clause 10).

**Why it is needed.** Controls without a management system decay: owners change, evidence lapses and risks are not reassessed. Certification bodies audit the clauses as closely as the controls, and many nonconformities arise in the management system rather than in technology.

The clauses map naturally to architecture activities. The risk assessment of clause 6 uses the risk engineering methods of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>; the risk treatment plan is largely the security architecture roadmap; documented information includes architecture decisions; and management review is where architecture debt and exceptions should be presented.

<a id="sec_3_3_2"></a>

### 3.3.2 Annex A and the Statement of Applicability

**Definition.** Annex A of <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> lists 93 reference controls in four themes — organizational (37), people (8), physical (14) and technological (34); the Statement of Applicability (SoA) records, for each, whether it is applied, why and how.

**Purpose.** The SoA links risk treatment decisions to controls and justifies inclusions and exclusions.

**What it includes.** For each Annex A control: applicability, the justification (risk treatment, legal, contractual or business requirement), implementation status and a reference to how it is implemented. Controls added from other sources when risk treatment needs them, since Annex A is not exhaustive. Justifications for exclusions, such as no in-house software development for a control on secure coding.

**Why it is needed.** The SoA is the document auditors read first and the one most often out of date. Generated from the common control framework rather than maintained by hand, it becomes a reliable view of which controls exist, why, and where their evidence lives.

The 2022 revision reduced 114 controls to 93 by merging, and added eleven new controls, including threat intelligence, information security for the use of cloud services, ICT readiness for business continuity, configuration management, information deletion, data masking, data leakage prevention, monitoring activities, web filtering and secure coding. Several of these are architecture topics in their own right and appear throughout this book.

<a id="sec_3_3_3"></a>

### 3.3.3 ISO/IEC 27002 Attributes and Guidance

**Definition.** <span data-source="iso-iec-27002">ISO/IEC 27002:2022</span> provides implementation guidance for each Annex A control and tags every control with five attributes: control type, information security properties, cybersecurity concepts, operational capabilities and security domains.

**Purpose.** The attributes allow controls to be filtered and viewed from different perspectives.

**What it includes.** Control type: preventive, detective, corrective. Information security properties: confidentiality, integrity, availability. Cybersecurity concepts: identify, protect, detect, respond, recover, aligning with the CSF functions. Operational capabilities, such as governance, asset management, identity and access management, threat and vulnerability management, or secure configuration. Security domains: governance and ecosystem, protection, defence and resilience. Organizations may add their own attributes.

**Why it is needed.** Attributes make the control set analysable. Filtering for detective controls on integrity shows whether price manipulation would be noticed; filtering for the resilience domain shows how much of the control set supports recovery. These are architecture questions that a flat control list cannot answer.

Organizations can extend the attributes with their own, and the most useful extensions for architects are links to the security services of <a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a> and to the SABSA control tiers. With those in place, the same catalogue answers “which controls depend on the identity service?” and “which risks have no containment tier?”

<a id="sec_3_3_4"></a>

### 3.3.4 Scope and Certification

**Definition.** The ISMS scope defines the organizational units, locations, processes, assets and technologies to which the management system applies; certification is the independent verification by an accredited body that the ISMS conforms to <span data-source="iso-iec-27001">ISO/IEC 27001</span>.

**Purpose.** Scope determines the effort and the credibility of certification; certification provides external assurance to customers, partners and regulators.

**What it includes.** Scope options from one service or site to the whole organization. Interfaces and dependencies with out-of-scope parts and suppliers. A two-stage initial audit — documentation and readiness, then implementation — followed by surveillance audits in the following two years and recertification on a three-year cycle. Sector extensions such as ISO/IEC 27017 for cloud services, ISO/IEC 27018 for personal data in public clouds and ISO/IEC 27701 for privacy information management.

**Why it is needed.** A scope chosen to make certification easy, excluding the systems customers care about, produces a certificate that convinces nobody who reads it. A scope chosen too wide delays certification for years. Architecture provides the dependency views needed to draw a defensible boundary.

A pragmatic path is to certify first the services whose customers or partners ask for it, with explicit interfaces to shared platforms, and to extend the scope as shared services are brought under the same management system. Each extension is cheaper than the first because policies, processes and evidence pipelines are reused.

<a id="sec_3_3_5"></a>

### 3.3.5 Architecture’s Contribution to the ISMS

**Definition.** Architecture’s contribution to the ISMS is the set of architecture artefacts and processes that implement or evidence ISMS requirements.

**Purpose.** It avoids running architecture and the ISMS as parallel worlds that describe the same estate differently.

**What it includes.** Asset inventories and dependency views from the architecture repository as the ISMS asset register. Threat models and risk assessments as inputs to clause 6. The security architecture roadmap as the risk treatment plan. Standards and patterns as documented control implementations. Decision records and exceptions as documented information. Architecture metrics, such as the share of designs reviewed before implementation, as ISMS performance indicators.

**Why it is needed.** In many organizations the ISMS team maintains its own asset lists and risk registers, disconnected from architecture. Audits then pass on paper while the real estate drifts. Using architecture artefacts as ISMS records keeps both honest.

This integration needs an agreed owner for each artefact. If both the ISMS team and the architecture practice can edit the asset register, neither trusts it; if architecture owns the register and the ISMS team owns the risk treatment plan that draws on it, each side has a clear contribution.

**Example.** The reference retailer chose <span data-source="iso-iec-27001">ISO/IEC 27001</span> certification for online ordering and its supporting platforms first, because two marketplace partners required it. The scope included the order, customer and payment-interface services, the cloud landing zone and the identity platform, with documented interfaces to stores and the ERP. The SoA was generated from the common control framework: 88 of the 93 Annex A controls applied, the five exclusions justified. Certification was achieved 14 months after the decision; the first surveillance audit raised two minor nonconformities, both in management review records rather than in technology.

> [!WARNING]
>
> ### Common Pitfall
>
> A parallel ISMS. The certification team keeps its own asset register, risk register and policy set, updated once a year for the audit. Generate ISMS records from the architecture repository and the common control framework so that the certificate describes the real estate.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the initial ISMS scope.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Whole organization | Small organization; customers expect enterprise-wide assurance | Strongest message; long path to first certificate |
> | Customer-facing services and their platforms | Partners or customers ask for certification of specific services | Faster; interfaces to out-of-scope areas need careful definition |
> | One site or data centre | Infrastructure or hosting provider | Simple boundary; little assurance about services |

<a id="sec-cis-controls"></a>

## 3.4 CIS Controls and Benchmarks

The <span data-source="cis-controls-8-1">CIS Critical Security Controls</span> and the <span data-source="cis-benchmarks">CIS Benchmarks</span> come from the Center for Internet Security, a non-profit organization, and are built by communities of practitioners. They are prescriptive where the CSF and <span data-source="iso-iec-27001">ISO/IEC 27001</span> are not: they say which safeguards to implement first and how to configure specific technologies securely. <a href="#fig-3-4">Figure 3.4</a> shows CIS Controls implementation groups and benchmarks feeding the common control framework.



<a id="fig-3-4"></a>

![CIS Controls implementation groups and benchmarks feeding the common control framework](../../assets/diagrams/rendered/ch03-cis-groups.png)

*Figure 3.4: CIS Controls implementation groups and benchmarks feeding the common control framework*



<a id="sec_3_4_1"></a>

### 3.4.1 The CIS Controls Version 8.1

**Definition.** The <span data-source="cis-controls-8-1">CIS Controls</span> version 8.1, published in 2024, are a prioritized set of 18 controls containing 153 safeguards that defend against the most common attacks.

**Purpose.** They give a concrete, ordered list of technical and operational safeguards, grounded in attack data.

**What it includes.** The 18 controls: inventory and control of enterprise assets; inventory and control of software assets; data protection; secure configuration of enterprise assets and software; account management; access control management; continuous vulnerability management; audit log management; email and web browser protections; malware defences; data recovery; network infrastructure management; network monitoring and defence; security awareness and skills training; service provider management; application software security; incident response management; penetration testing. Each safeguard names an asset type and a security function, and version 8.1 added a governance function to align with <span data-source="nist-csf-2">CSF 2.0</span>.

**Why it is needed.** Outcome frameworks leave the order of work open. The CIS Controls start with knowing what you have — hardware, software, data, accounts — because nothing else can be protected without it. That order matches the architect’s experience that inventory is the first casualty of a fragmented estate.

The controls are written for enterprises in general and say little about business context. They are therefore a floor of hygiene, not a design: two organizations can implement all 153 safeguards and still differ completely in how well their architecture contains an attacker who gets past them.

<a id="sec_3_4_2"></a>

### 3.4.2 Implementation Groups

**Definition.** Implementation Groups (IGs) divide the safeguards into three cumulative sets according to the organization’s resources and risk: IG1, IG2 and IG3.

**Purpose.** They give a realistic starting point and a path of increasing depth.

**What it includes.** IG1, described as essential cyber hygiene, with 56 safeguards that every organization should implement. IG2, adding 74 safeguards (130 in total) for organizations with several departments, sensitive data and regulatory obligations. IG3, adding the remaining 23 safeguards for organizations with dedicated security staff and data or services whose compromise would cause significant harm. Guidance for choosing a group based on data sensitivity, regulatory exposure and staff.

The implementation groups are cumulative, and each targets a different kind of organization, as the table summarizes.

<a id="tbl-3-2"></a>



Table 3.2: CIS Controls implementation groups

| Group | Safeguards | Cumulative total | Intended for |
|:---|:---|:---|:---|
| IG1 | 56 | 56 | Every organization: essential cyber hygiene |
| IG2 | 74 more | 130 | Several departments, sensitive data, regulatory obligations |
| IG3 | 23 more | 153 | Dedicated security staff, data or services that attract skilled attackers |



**Why it is needed.** A list of 153 safeguards overwhelms a small team; a list of 56 can be finished. IGs also give architects a vocabulary for differentiating parts of a large estate: store devices might target IG2, the payment and privileged-access environments IG3.

Implementation groups apply per environment, not per organization, in a large enterprise. Treating the whole retailer as IG3 would impose the full set on every store kiosk; treating it as IG1 would leave payment systems underprotected. The asset tiers of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> decide which group applies where.

<a id="sec_3_4_3"></a>

### 3.4.3 CIS Benchmarks and Secure Configuration

**Definition.** <span data-source="cis-benchmarks">CIS Benchmarks</span> are consensus-developed secure configuration guides for specific operating systems, cloud platforms, databases, network devices, containers and applications.

**Purpose.** They provide a ready-made, testable baseline for the safeguards on secure configuration.

**What it includes.** Recommendations with a rationale, an audit procedure and a remediation procedure. Profile levels: Level 1, practical settings with limited impact on function, and Level 2, defence in depth for high-security environments, which may reduce functionality. Automated assessment content for configuration scanning tools. Hardened images built to the benchmarks, offered for common cloud platforms.

**Why it is needed.** Writing an internal hardening standard for each technology is slow and rarely kept current. Adopting a benchmark level as the baseline, and recording deviations as decisions, gives teams a standard that scanners already understand and auditors already recognize.

The architect’s job is to choose the level and manage the deviations. Level 2 on a store back-office PC may break the point-of-sale software; Level 1 on a privileged-access workstation may be too weak. A deviation register, reviewed when benchmarks are updated, keeps exceptions visible instead of letting scanners report the same accepted findings forever.

<a id="sec_3_4_4"></a>

### 3.4.4 Measuring Coverage

**Definition.** Coverage measurement assesses how many safeguards are implemented, on how much of the estate, and how effectively.

**Purpose.** It turns the controls from a checklist into a measured programme.

**What it includes.** Implementation status per safeguard and per environment. Coverage as the share of in-scope assets where the safeguard operates, for example the share of servers reporting to vulnerability scanning. Effectiveness checks, such as time to patch critical vulnerabilities or the share of benchmark checks passing. Self-assessment tools offered by CIS and integration with configuration and vulnerability data. A risk assessment method, CIS RAM, that helps organizations decide reasonable safeguards in their context.

**Why it is needed.** “Implemented” is meaningless without coverage. A control that runs on 70% of laptops leaves 780 unprotected in an estate of 2,600; attackers find the gaps that status reports average away.

Coverage figures should come from tools, not surveys. Asset inventories, endpoint management, vulnerability scanners and cloud posture tools already know where a safeguard operates. The control framework’s job is to join their data to the safeguard list, so that coverage is a query rather than a questionnaire.

<a id="sec_3_4_5"></a>

### 3.4.5 Mapping CIS to Other Frameworks

**Definition.** Mapping relates each CIS safeguard to the corresponding outcomes and controls of other frameworks, such as <span data-source="nist-csf-2">CSF 2.0</span>, <span data-source="iso-iec-27001">ISO/IEC 27001</span> and <span data-source="nist-sp-800-53r5">NIST SP 800-53</span>.

**Purpose.** It lets the <span data-source="cis-controls-8-1">CIS Controls</span> serve as the technical layer under outcome and management-system frameworks.

**What it includes.** Published mappings from CIS to CSF 2.0 subcategories, ISO/IEC 27001 Annex A and other standards. The common control framework as the hub, holding the organization’s own controls, each linked to safeguards, subcategories and Annex A controls. Gap analyses in both directions: outcomes with no safeguard, safeguards with no outcome.

**Why it is needed.** Without mapping, teams implement CIS for the engineers, ISO for the auditors and CSF for the board, with three evidence sets. With mapping, one control implementation and one piece of evidence answers all three.

The mapping also shows what the CIS Controls do not cover. Governance, business continuity, supplier contracts and physical security are thin in CIS and strong in ISO/IEC 27001; the CSF’s Govern function covers ground neither fully addresses. Knowing these gaps prevents the false assurance of “we implemented all of CIS”.

**Example.** The reference retailer adopted the CIS Controls as the technical layer of its common control framework, with IG2 as the baseline for stores, distribution centres and offices, and IG3 for the payment environment, privileged access and the customer data product. It adopted CIS Benchmark Level 1 for laptops, servers and cloud accounts, and Level 2 for privileged-access workstations and identity infrastructure. Benchmark compliance of cloud accounts rose from 58% to 92% in a year, and the deviation register held 41 accepted deviations, each with an owner and a review date.

> [!WARNING]
>
> ### Common Pitfall
>
> Declaring a safeguard implemented when it is deployed somewhere. Status reports show green because the tool is licensed and installed on most assets. Report coverage and effectiveness per environment, from tool data, and treat uncovered assets as findings.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the hardening baseline approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Adopt public benchmarks with a deviation register | Common technologies; scanners support the benchmarks | Fast, recognized, testable; deviations must be governed |
> | Write internal hardening standards | Unusual technologies; strong in-house expertise | Fully tailored; slow to write and keep current |
> | Use vendor defaults with selected hardening | Low-risk environments; managed services | Least effort; weak and inconsistent baseline |

<a id="sec-reference-security-architectures"></a>

## 3.5 Reference Security Architectures

A reference architecture captures a proven design for a recurring problem: its components, their relationships, the controls they implement and the conditions under which the design applies. Good reference architectures are the most effective way to scale a security architecture practice, because they turn decisions taken once into designs reused many times. <a href="#fig-3-5">Figure 3.5</a> shows the sources, use and departures of the internal reference architectures.



<a id="fig-3-5"></a>

![Internal reference architectures: sources, use and departures](../../assets/diagrams/rendered/ch03-reference-architectures.png)

*Figure 3.5: Internal reference architectures: sources, use and departures*



<a id="sec_3_5_1"></a>

### 3.5.1 What a Reference Security Architecture Is

**Definition.** A reference security architecture is a reusable, vendor-neutral design for a class of systems or problems, describing building blocks, security services, control placements, trust boundaries and decision points, with guidance on when and how to apply it.

**Purpose.** It reduces design effort, improves consistency and encodes lessons learned.

**What it includes.** A problem statement and scope. Context and assumptions, such as the threat profile and the attribute profile it was designed for. A logical view of building blocks and trust boundaries. Control placements mapped to the common control framework. Variants for different risk levels. Decision records for the choices made. Implementation guidance, including paved-road templates where available. Known limitations and conditions that invalidate it.

**Why it is needed.** Without reference architectures, each team rediscovers the same design questions and answers them differently. Reviews then become debates about first principles rather than checks against a known-good design.

The difference between a reference architecture and a pattern is scope. A pattern, such as the token exchange or the enclave gateway, solves one design problem; a reference architecture combines many patterns into a complete design for a class of systems, such as a customer-facing web application or a store site.

<a id="sec_3_5_2"></a>

### 3.5.2 Public Reference Architectures

**Definition.** Public reference architectures are designs published by standards bodies, government agencies and industry groups for common security problems.

**Purpose.** They provide authoritative, vendor-neutral starting points.

**What it includes.** <span data-source="nist-sp-800-207">NIST SP 800-207</span> for zero trust architecture, with its logical components and deployment models. <span data-source="nist-sp-1800-35">NIST SP 1800-35</span>, from the National Cybersecurity Center of Excellence, which builds and documents several example zero trust implementations with commercial products. The CISA Zero Trust Maturity Model for staged adoption. <span data-source="nist-sp-800-160v1r1">NIST SP 800-160 Volume 1</span> for systems security engineering and Volume 2 for cyber resiliency techniques. Sector architectures, such as those published by payment industry bodies or operational technology standards like the ISA/IEC 62443 series with its zones and conduits.

**Why it is needed.** Public references carry authority with auditors and regulators and have been reviewed by many experts. Starting from them avoids reinventing concepts and gives designs a recognized vocabulary.

Public references describe concepts more often than complete designs. NIST SP 800-207, for example, defines the policy decision point and policy enforcement point but leaves product choice, placement and failure modes to the implementer. <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a> shows how much design remains between such a reference and a working architecture.

<a id="sec_3_5_3"></a>

### 3.5.3 Cloud Provider and Vendor Reference Architectures

**Definition.** Cloud provider and vendor reference architectures are designs published by technology providers for building securely on their platforms or with their products.

**Purpose.** They show how a platform’s native security services fit together.

**What it includes.** Labelled examples: cloud providers’ security reference architectures and well-architected security guidance, landing-zone blueprints and security benchmarks for their services; the Cloud Security Alliance’s Cloud Controls Matrix as a vendor-neutral control set for cloud. Opinionated configurations, often packaged as infrastructure-as-code. Mappings to compliance frameworks.

**Why it is needed.** Each platform has its own identity model, network constructs, logging services and key management. Vendor references save time by showing how these combine and which settings matter.

They also carry the vendor’s interests. A vendor reference uses the vendor’s products for every function, may assume premium tiers, and rarely explains the alternatives or the exit cost. The architect should translate a vendor reference into the organization’s vendor-neutral reference architecture, keeping the platform-specific design as one implementation of it.

<a id="sec_3_5_4"></a>

### 3.5.4 Building the Organization’s Reference Architectures

**Definition.** The organization’s reference security architectures are internal designs for its most common initiative types, derived from public and vendor references and from its own decisions and incidents.

**Purpose.** They encode the organization’s context — its security services, standards, platforms and risk appetite — into ready-to-use designs.

**What it includes.** A short list of initiative types chosen from the portfolio, such as customer-facing web application, internal business application, integration with a supplier, data product and store or site deployment. For each: the reference design, its variants by risk tier, the paved-road templates that implement it, the checklist used in reviews and the decision records behind it. A named owner and a release cycle.

**Why it is needed.** Public and vendor references cannot know the organization’s identity platform, network zones or tokenization service. An internal reference that uses them directly is what lets a delivery team build a compliant design in days instead of weeks.

The best candidates are found by counting. Analysing a year of design reviews usually shows that a few initiative types account for most of the volume and that the same review findings recur within each. Those types, and those findings, are where a reference architecture pays back fastest.

<a id="sec_3_5_5"></a>

### 3.5.5 Maintaining and Governing Reference Architectures

**Definition.** Maintenance and governance keep reference architectures current, adopted and trusted.

**Purpose.** They prevent references from becoming outdated documents that teams quietly ignore.

**What it includes.** Versioning, with change logs that say what changed and why. Triggers for review: new threats, incidents, platform changes, framework updates and recurring exceptions. Adoption metrics, such as the share of new initiatives using a reference and the number of departures. A rule for departures: each must be named in the design and decided by the design authority (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Retirement of references that are no longer used.

**Why it is needed.** A reference that lags the platform it describes forces teams to choose between following it and building something that works. Either choice erodes trust. Treating references as products, with owners and releases, keeps them worth following.

Departures are the most valuable feedback a reference receives. When several teams depart in the same way, the reference is probably wrong or incomplete; when one team departs, the design authority decides whether the case is special. Tracking departures turns reviews into a learning loop for the references.

**Example.** The reference retailer analysed 18 months of design reviews and found that four initiative types — customer-facing web application, supplier integration, store deployment and data product — accounted for 70% of tier 1 and tier 2 reviews. It published one internal reference architecture for each, derived from <span data-source="nist-sp-800-207">NIST SP 800-207</span>, the cloud provider’s security reference architecture and its own decisions, with paved-road templates for the first two. In the following year, 46 initiatives used a reference; 12 departures were recorded, and three recurring departures led to version 2 of the supplier integration reference.

> [!WARNING]
>
> ### Common Pitfall
>
> Adopting a vendor diagram as the reference architecture. The design embeds one vendor’s products and tiers, ignores the organization’s security services and silently becomes a purchasing decision. Keep the reference vendor-neutral and treat vendor designs as one implementation of it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of internal reference architectures.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Logical reference only | Diverse platforms; experienced delivery teams | Flexible and durable; teams still do much design work |
> | Logical reference plus paved-road templates | Standardized platforms; many similar initiatives | Fast, consistent delivery; templates need product-style maintenance |
> | Adopt public or vendor references as-is | Very small practice; early stage | No build effort; poor fit with the organization’s services and context |

<a id="sec-frameworks-worked-example"></a>

## 3.6 Worked Example — A Target Profile for Important Business Services

**Context and constraints.** After its first year of security architecture work (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>), the reference retailer faced three overlapping demands. The board risk committee wanted a clear statement of where security stood and where it should be. Two marketplace partners required <span data-source="iso-iec-27001">ISO/IEC 27001</span> certification for online ordering. The board had set an impact tolerance per important business service for the NIS2 continuity duties (Article 21). Those duties required evidence that the six important business services could withstand and recover from severe disruption. The common control framework held 142 controls, 61% with automated evidence, mapped mainly to <span data-source="pci-dss-4-0-1">PCI DSS</span> and the data protection regulation. Engineering teams were already scanning cloud accounts against a public benchmark, but no one had decided which level applied where. The security architecture practice had four architects and a budget for one framework programme, not three.

**Alternatives considered.** Three ways of organizing the work were compared.

<a id="tbl-3-3"></a>



Table 3.3: Options considered for organizing the target profile work

| Option | Description | Main drawback |
|:---|:---|:---|
| One programme per demand | ISO/IEC 27001 project for partners, CSF assessment for the board, resilience project for the regulator | Three evidence sets; teams answer the same questions three times |
| ISO/IEC 27001 for everything | Extend the ISMS to the whole estate and report Annex A status to the board | Long path to certification; Annex A status means little to the board |
| One target profile per important service, anchored in the common control framework | CSF profiles as the reporting layer, ISO/IEC 27001 as the management system for the certified scope, CIS as the technical layer, SABSA attributes as the business link | Requires up-front mapping work and discipline to keep one source of truth |



**Outcome.** The retailer chose the third option. For each important business service, the attribute profile from SABSA defined what the business needed; the CSF Target Profile expressed the outcomes and target tiers needed to meet those attributes; the common control framework listed the controls that achieved each outcome, mapped to Annex A, CIS safeguards, PCI DSS and NIS2 Article 21; and the architecture repository linked controls to components. ISO/IEC 27001 scope covered online ordering and its platforms. CIS Implementation Groups and Benchmark levels were assigned by environment. The board received a one-page view per service: target outcomes, current gaps, trend and the roadmap items that closed them. <a href="#fig-3-6">Figure 3.6</a> shows what each framework contributes to the retailer’s architecture, and <a href="#fig-3-7">Figure 3.7</a> the path from current and target profiles to a roadmap.



<a id="fig-3-6"></a>

![What each framework contributes to the retailer’s architecture](../../assets/diagrams/rendered/ch03-framework-roles.png)

*Figure 3.6: What each framework contributes to the retailer’s architecture*





<a id="fig-3-7"></a>

![From current and target profiles to a roadmap](../../assets/diagrams/rendered/ch03-target-profile.png)

*Figure 3.7: From current and target profiles to a roadmap*



**Costs and measures.** Building the mappings took about 160 days of architect and analyst effort over four months, and the common control framework grew from 142 to 171 controls, mostly governance and recovery controls the CSF and NIS2 exposed. Automated evidence rose to 68% of controls. The first assessment found 31 subcategories below target across the six services; after 12 months, 12 remained. Certification of the online ordering scope was achieved in month 14, and the regulator’s review of resilience evidence used the same profiles and control records without a separate collection. Evidence requests to engineering teams fell by about half, measured by tickets raised for audit evidence.

**Failure scenario.** The first draft of the target profiles set Tier 4 and every subcategory as high priority for all six services, because no business owner wanted to be seen accepting less. The resulting roadmap was three times the available budget. The practice withdrew the drafts, reran the profiling workshops starting from the attribute profiles and the risk appetite, and required a rationale tied to an attribute for every target above Tier 3. The revised profiles reduced Tier 4 targets to governance and detection outcomes of two services and fitted a two-year budget. The lesson recorded in the practice’s decision log was that targets without a cost are wishes, and that profiles must be built with the roadmap in view.

> [!NOTE]
>
> ### Review Checklist — Security Frameworks and Reference Architectures
>
> - □ Each framework in use has one stated job, and no two frameworks are run as separate programmes.
> - □ Important business services have attribute profiles with measurable targets.
> - □ Controls trace upwards to attributes or obligations and downwards to components.
> - □ CSF Current and Target Profiles exist per important service, with targets justified by risk.
> - □ The ISMS scope is defensible, and its records come from the architecture repository and the common control framework.
> - □ CIS Implementation Groups and Benchmark levels are assigned per environment, with a deviation register.
> - □ Internal reference architectures exist for the most frequent initiative types, with owners, versions and tracked departures.

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- SABSA’s value lies in business attribute profiling, layer-by-layer derivation of controls and two-way traceability, more than in its matrix.
- <span data-source="nist-csf-2">NIST CSF 2.0</span> is an outcome framework: it states what a programme should achieve, not how, and its profiles express current and target states.
- <span data-source="iso-iec-27001">ISO/IEC 27001</span> sets the requirements of an information security management system and ISO/IEC 27002 gives guidance on the Annex A controls.
- <span data-source="cis-controls-8-1">CIS Controls</span> and Benchmarks are prescriptive where CSF and ISO/IEC 27001 are not: they say which safeguards to implement first and how to harden systems.
- Reference security architectures capture proven designs for recurring problems and are one of the most effective ways to scale a practice.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  Why is full SABSA traceability for the whole estate not the usual choice, and what do most enterprises do instead (<a href="#sec-sabsa-in-depth">Section 3.1</a>)?
2.  What do <span data-source="nist-csf-2">CSF 2.0</span> profiles and tiers express, and how should their scope be chosen (<a href="#sec-nist-csf">Section 3.2</a>)?
3.  What role does the Statement of Applicability play in an <span data-source="iso-iec-27001">ISO/IEC 27001</span> management system, and how should its initial scope be chosen (<a href="#sec-iso-27001">Section 3.3</a>)?
4.  When should an organization adopt public hardening benchmarks with a deviation register rather than write its own standards (<a href="#sec-cis-controls">Section 3.4</a>)?
5.  In the retailer’s target profiles, why was the first draft three times the available budget, and what rule did the practice add for targets above Tier 3 (<a href="#sec-frameworks-worked-example">Section 3.6</a>)?

<a id="sec_3_8"></a>

## 3.8 Further Reading

<!-- library:further-reading ch03 -->

- Sherwood, J., Clark, A. and Lynas, D. *Enterprise Security Architecture: A Business-Driven Approach*. CRC Press, 2005.
- National Institute of Standards and Technology. *The NIST Cybersecurity Framework (CSF) 2.0*. NIST CSWP 29, 2024.
- ISO/IEC 27001:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Management Systems — Requirements*.
- ISO/IEC 27002:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Controls*.
- Center for Internet Security. *CIS Critical Security Controls Version 8.1*. CIS, 2024.
- Rose, S., Borchert, O., Mitchell, S. and Connelly, S. *Zero Trust Architecture*. NIST Special Publication 800-207. National Institute of Standards and Technology, 2020.
- Ross, R., Pillitteri, V., Graubart, R., Bodeau, D. and McQuaid, R. *Developing Cyber-Resilient Systems: A Systems Security Engineering Approach*. NIST Special Publication 800-160 Volume 2 Revision 1, 2021.

<!-- /library -->

---

← [2. The Security Architecture Practice](ch02-security-architecture-practice.md) · [Contents](../../README.md) · [4. Security Risk Engineering](ch04-security-risk-engineering.md) →
