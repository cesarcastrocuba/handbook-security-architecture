← [4. Security Risk Engineering](ch04-security-risk-engineering.md) · [Contents](../../README.md) · [6. Identity Architecture](ch06-identity-architecture.md) →

<a id="sec-security-requirements-controls"></a>

# 5. Security Requirements and Control Design

Risk analysis says what could go wrong; requirements and controls say what the architecture will do about it. This is where security architecture becomes concrete enough to build, test and audit. A requirement states what must be true; a control is the mechanism, process or arrangement that makes it true; evidence shows that it is. Between them sit the most common failures of security programmes: requirements so vague that nobody can test them, controls chosen from catalogues without a requirement behind them, catalogues that grow with every new regulation, and controls that exist on paper but do not work. This chapter describes how to derive testable security requirements from attributes, scenarios and obligations, how to design controls in layers, how to keep one common control set for many frameworks, how to assure that controls are effective and how to reuse proven designs as patterns. The *Solutions Architecture Handbook* shows how one solution derives requirements from control frameworks in [Section 13.1.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_1_2), and its <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> lists a security requirements baseline for solutions; this chapter supplies the enterprise method behind such baselines, and <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> of this book maps that baseline to the chapters that treat each requirement in depth.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Security requirements read as “the system shall be secure” or copy whole standards into projects.
> - Each new regulation starts a new compliance project with its own controls and evidence.
> - Auditors find controls that are documented but not operating.
> - Delivery teams cannot tell which controls apply to their system and which are inherited.
> - The same design problems are solved differently, and badly, by different teams.

> [!TIP]
>
> ### Key Takeaway
>
> Derive testable requirements from attributes, scenarios and obligations; design controls in layers across prevention, detection, containment and recovery; keep one common control set mapped to every framework; measure controls by coverage and effectiveness, not by existence; and package proven control combinations as patterns that teams can reuse.

<a id="sec-risks-to-requirements"></a>

## 5.1 From Risks to Security Requirements

A security requirement is a statement of what a system or organization must achieve to protect its assets, written so that it can be designed, tested and traced. Good requirements come from three sources — the business attribute profile, the risk scenarios and the obligations — and are expressed at a level that leaves design freedom while removing ambiguity. <a href="#fig-5-1">Figure 5.1</a> shows the path from risk scenario to tested security requirement.



<a id="fig-5-1"></a>

![From risk scenario to tested security requirement](../../assets/diagrams/rendered/ch05-risk-to-requirement.png)

*Figure 5.1: From risk scenario to tested security requirement*



<a id="sec_5_1_1"></a>

### 5.1.1 Sources of Security Requirements

**Definition.** Sources of security requirements are the inputs from which requirements are derived: business attributes, risk scenarios, legal and contractual obligations, organizational policies and standards, and the architecture’s own principles.

**Purpose.** Naming the sources makes every requirement traceable to a reason.

**What it includes.** Business attribute profiles (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>), which say what the business needs, such as *auditable* or *recoverable within four hours*. Risk scenarios (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>), which say what must be prevented, detected or survived. Obligations: laws, regulations, contracts and certifications, such as data protection law, sector resilience rules, the <span data-source="pci-dss-4-0-1">Payment Card Industry Data Security Standard</span> (PCI DSS) and customer contracts. Policies and standards already adopted by the organization. Security principles, such as least privilege and secure by default (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>).

**Why it is needed.** Requirements without a source cannot be prioritized, challenged or retired. When a regulation is repealed or a risk disappears, traceability shows which requirements can go; when a new obligation arrives, it shows which existing requirements already satisfy it.

The sources often overlap, and that overlap is useful. A requirement for phishing-resistant authentication of administrators may be demanded by a risk scenario, a regulation and a customer contract at the same time. Recording all three sources strengthens the requirement and means that one implementation and one piece of evidence serve every source.

<a id="sec_5_1_2"></a>

### 5.1.2 Types and Levels of Requirements

**Definition.** Security requirements can be classified by type — functional, quality and constraint — and by level — enterprise, service, system and component.

**Purpose.** Classification helps place each requirement where it can be met and tested.

**What it includes.** Functional security requirements, describing security behaviour, such as “refunds above a threshold require approval by a second authenticated user”. Quality requirements, describing properties with measurable targets, such as “revocation of an administrator’s access takes effect within five minutes”. Constraints, limiting design choices, such as “card numbers are never stored outside the payment provider”. Levels from enterprise requirements applied everywhere, through service and system requirements, to component requirements such as configuration settings.

**Why it is needed.** Mixing types and levels produces documents where a configuration setting sits next to a business rule, and teams cannot tell which apply to them. Classification lets enterprise requirements be met once by shared services and lets system teams focus on what is specific to them.

Most of a system’s security requirements should be inherited. An internal application deployed on the standard platform, behind the standard gateway and using the standard identity service inherits dozens of requirements already met; its own requirements should be the few that describe its specific data, functions and risks. Making inheritance explicit is what keeps requirement sets short.

<a id="sec_5_1_3"></a>

### 5.1.3 Writing Testable Requirements

**Definition.** A testable security requirement states a condition precisely enough that a reviewer or an automated test can determine whether it is met.

**Purpose.** It turns intentions into commitments that can be verified.

**What it includes.** A subject, a condition and a measure, such as “all administrative access to production cloud accounts uses phishing-resistant authentication; coverage is 100% of human administrative sign-ins”. Acceptance criteria and the method of verification: inspection, analysis, demonstration or test. Abuse and misuse cases, which describe what an attacker must not be able to do, such as “a store employee cannot approve their own refund”. Avoidance of solution language unless the solution is itself the requirement.

**Why it is needed.** “The system shall be secure” and “the system shall use encryption” cannot be tested in any meaningful way. A requirement that names what is protected, against what, and how success is measured can be designed, reviewed and checked automatically.

Testability also exposes disagreement early. When a requirement says “revocation within five minutes”, the identity team may reply that their platform propagates changes every hour. Discovering that during requirements work is cheap; discovering it during an incident, when a dismissed administrator still has access, is not.

<a id="sec_5_1_4"></a>

### 5.1.4 Security Requirements in Delivery

**Definition.** Security requirements in delivery are the form in which requirements reach product and engineering teams: backlog items, acceptance criteria, definitions of done, platform features and pipeline checks.

**Purpose.** It ensures that requirements are built rather than filed.

**What it includes.** Security user stories and abuse stories in the product backlog, prioritized with the product owner. Acceptance criteria attached to functional stories. Definitions of done that include security checks. Requirements implemented once in platforms and paved roads, inherited by teams. Pipeline checks that verify requirements automatically, such as dependency policies or infrastructure-as-code rules. Application security verification standards, such as the OWASP Application Security Verification Standard (<span data-source="owasp-2025-application-security-verification">ASVS</span>) version 5.0, for detailed application requirements by assurance level.

**Why it is needed.** Requirements documents are rarely read after approval. Requirements expressed in the tools teams already use — backlogs, pipelines, platform features — are seen every day and verified continuously.

The handover from architecture to delivery is where requirements are most often lost. A practical rule is that every security requirement for a tier 1 or tier 2 system must appear either as a backlog item, an acceptance criterion, a pipeline check or an inherited platform control before the design is approved. [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirements-backlog) describes how delivery teams turn those items into verified software.

<a id="sec_5_1_5"></a>

### 5.1.5 Requirements Baselines

**Definition.** A requirements baseline is a reusable set of security requirements that applies to a class of systems, such as all internet-facing applications or all systems handling personal data.

**Purpose.** It removes the need to derive common requirements for every project.

**What it includes.** Baselines by system class and risk tier, derived from the common control set. Each requirement with its source, verification method and the platform or pattern that usually meets it. A tailoring process: requirements may be added for specific risks or removed with a recorded justification. Versioning aligned with the control set. Examples include <span data-source="nist-sp-800-53b">NIST SP 800-53B</span> control baselines and the security requirements baseline in the *Solutions Architecture Handbook*’s <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">Appendix F</a>.

**Why it is needed.** Most systems share most requirements. Deriving them each time wastes effort and produces inconsistent results; a baseline gives a starting point that reviewers already know.

Baselines need tailoring rules, or they become either ignored or absurd. A baseline written for internet-facing customer applications imposes needless burden on an internal reporting tool; one written for the lowest tier leaves payment systems underspecified. Tiered baselines, with explicit add and remove rules, keep requirements proportionate.

**Example.** The reference retailer’s practice built three requirement baselines from its common control set: one for internal systems, one for internet-facing and personal-data systems, and one for systems in payment, privileged-access or crown-jewel scope. Each baseline listed which requirements the standard platforms already met. For a typical new internet-facing service, 54 of 71 requirements were inherited from the landing zone, the gateway and the identity service, leaving 17 for the team to implement and verify.

> [!WARNING]
>
> ### Common Pitfall
>
> Copying a standard into a project. A team pastes hundreds of controls from a framework into its requirements document, cannot tell which apply, and implements none with conviction. Start from a tiered baseline, make inherited requirements explicit, and add only the requirements specific to the system’s data, functions and risks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how security requirements reach delivery teams.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Requirements document per project | Waterfall or contract-based delivery | Clear scope; often unread after approval |
> | Baseline plus backlog items and pipeline checks | Product teams on standard platforms | Built and verified continuously; needs mature platforms |
> | Platform-inherited only | Low-risk internal systems on paved roads | Minimal effort; misses system-specific risks |

<a id="sec-control-types-layers"></a>

## 5.2 Control Types and Layers

A control is any measure that modifies risk. Controls differ in what they do, how they work and where they sit, and a sound architecture combines them so that the failure of one does not mean the failure of the defence. This section gives the vocabulary and the principles for designing that combination. <a href="#fig-5-2">Figure 5.2</a> shows four questions for every top scenario.



<a id="fig-5-2"></a>

![Four questions for every top scenario](../../assets/diagrams/rendered/ch05-control-layers.png)

*Figure 5.2: Four questions for every top scenario*



<a id="sec_5_2_1"></a>

### 5.2.1 Controls by Function

**Definition.** Classification by function groups controls according to what they do to a risk scenario: deter, prevent, detect, contain, correct or recover.

**Purpose.** It shows whether a scenario is covered at every stage, not just at the point of entry.

**What it includes.** Deterrent controls, which discourage attempts, such as warning banners and visible monitoring. Preventive controls, which stop events, such as authentication and input validation. Detective controls, which identify events, such as log monitoring and integrity checks. Containment controls, which limit spread, such as segmentation and rate limiting. Corrective controls, which fix the condition, such as patching and account disablement. Recovery controls, which restore service, such as backups and failover. The same classification underlies SABSA’s multi-tiered control strategy and the control-type attribute of ISO/IEC 27002.

**Why it is needed.** Programmes dominated by preventive controls assume that prevention will hold. When it fails, as it eventually does, the absence of detection, containment and recovery turns an intrusion into a crisis.

A quick test for each top scenario is to ask four questions in order: what stops it, what notices it, what limits it and what restores service. A scenario with strong answers to the first and nothing for the others is fragile, and that fragility is usually cheaper to fix than further strengthening prevention.

<a id="sec_5_2_2"></a>

### 5.2.2 Controls by Nature

**Definition.** Classification by nature groups controls according to how they work: technical, organizational or physical.

**Purpose.** It ensures that designs do not rely on one kind of control where others are needed.

**What it includes.** Technical controls implemented in technology, such as encryption, access control and logging. Organizational controls implemented through people and processes, such as segregation of duties, approvals, training and supplier management. Physical controls protecting sites and equipment, such as locks, cameras and tamper-evident seals on payment terminals. The four themes of <span data-source="iso-iec-27001">ISO/IEC 27001</span> Annex A — organizational, people, physical and technological — as a related grouping.

The three natures differ in how a control is implemented and in the evidence that shows it works, as the table summarizes.

<a id="tbl-5-1"></a>



Table 5.1: Controls by nature and the evidence that shows they work

| Nature | Implemented through | Examples | Typical evidence |
|:---|:---|:---|:---|
| Technical | Technology | Encryption, access control, logging | Configuration scans, tool reports |
| Organizational | People and processes | Segregation of duties, approvals, training, supplier management | Records, review sign-offs, training completion |
| Physical | Sites and equipment | Locks, cameras, tamper-evident seals on payment terminals | Inspections, seal checks, visitor logs |



**Why it is needed.** Technical architects tend to neglect organizational controls and overestimate technical ones; compliance teams sometimes do the reverse. Many scenarios, such as refund fraud or insider data theft, need both kinds together.

Organizational controls are not second best. A dual-approval rule for supplier bank detail changes, implemented as a workflow step, stops a class of fraud that no network control can see. The architect’s task is to make such controls cheap to operate and hard to bypass, often by embedding them in the systems people already use.

<a id="sec_5_2_3"></a>

### 5.2.3 Defence in Depth and Independent Layers

**Definition.** Defence in depth places multiple, independent layers of controls between threats and assets, so that an attacker must defeat several different controls to succeed.

**Purpose.** It reduces the probability that a single failure leads to compromise.

**What it includes.** Layers across identity, device, network, application, data and monitoring. Independence: layers should not share a single point of failure, such as one credential that unlocks several layers or one management console that controls them all. Diversity of mechanisms, so that one technique or vulnerability does not defeat every layer. Assessment of layers per scenario, counting only independent layers.

**Why it is needed.** Layers that share a dependency are one layer. Two firewalls managed from the same compromised console, or three applications that trust the same stolen token, give an attacker one obstacle, not three.

Independence is the hardest property to see on diagrams and the most important in incidents. The attack-path analysis of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> is the best way to test it: if a path crosses several “layers” without needing a new credential or technique, the layers are not independent and the depth is illusory.

<a id="sec_5_2_4"></a>

### 5.2.4 Control Placement and Inheritance

**Definition.** Control placement decides where in the architecture a control operates; inheritance records which controls a system receives from the platforms, services and organization around it.

**Purpose.** Placement maximizes effect and minimizes duplication; inheritance avoids reimplementing controls in every system.

**What it includes.** Placement options: at the edge, in shared platforms, in the application, at the data. Choke points identified by attack-path analysis (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Control inheritance in the sense of <span data-source="nist-sp-800-53r5">NIST SP 800-53</span>: common controls provided by the organization or a platform, hybrid controls shared between a provider and a system, and system-specific controls. Documentation of inherited controls in each system’s security plan, with the provider responsible for evidence.

**Why it is needed.** The same control placed in a shared platform protects every system on it and is evidenced once. Without explicit inheritance, auditors ask every system for the same evidence and teams reimplement controls the platform already provides.

Inheritance also creates concentration. A control inherited by two hundred systems is a single point of failure for all of them, and a misconfiguration in it is an estate-wide exposure. Shared controls therefore deserve stronger assurance, stricter change control and dedicated monitoring.

<a id="sec_5_2_5"></a>

### 5.2.5 Compensating Controls

**Definition.** A compensating control is an alternative control that meets the intent of a required control when the required one cannot be implemented, because of technical or business constraints.

**Purpose.** It allows risk to be treated when the standard control is not feasible.

**What it includes.** A statement of the original requirement’s intent. The constraint that prevents it. The alternative control or combination, shown to meet the intent at least as well. Validation of the alternative. An expiry date and a plan to implement the original control if the constraint is temporary. Formal processes in some frameworks, such as compensating controls and the customized approach in <span data-source="pci-dss-4-0-1">PCI DSS</span> version 4.0.

**Why it is needed.** Legacy systems, operational technology and supplier constraints regularly make standard controls impossible. Without a disciplined compensating-control process, the choice becomes either blocking the business or silently accepting the gap.

The risk is that compensating controls become permanent. Each one should be linked to a debt item (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>) and reviewed at expiry. When a compensating control has been renewed three times, the honest question is whether the original requirement is right for that context or whether the constraint should finally be removed.

**Example.** The reference retailer reviewed its top scenarios against the four questions of stop, notice, limit and restore. Store ransomware had strong prevention, weak detection on store servers and no tested restore; account takeover in online ordering had good detection but weak containment, because a compromised customer account could change its delivery address and order immediately. The second gap was closed with a step-up challenge and a cooling period for address changes on high-value orders.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting layers that share a dependency. A design lists five layers of protection, all administered by the same identity and all trusting the same tokens. Count only layers that would each require a new credential, technique or access path to defeat, and test that with attack-path analysis.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to place a control that many systems need.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In each application | Requirement is system-specific | Tailored; duplicated effort and evidence |
> | In a shared platform or gateway | Requirement is common and the platform is standard | One implementation and evidence; concentration risk |
> | Both, platform plus application check | High-value assets; defence in depth needed | Independent layers; more cost and complexity |

<a id="sec-control-catalogues"></a>

## 5.3 Control Catalogues and Common Control Frameworks

Control catalogues provide the raw material; the common control framework is the organization’s own set, built from that material and mapped to every obligation. The *Enterprise Architecture Handbook* introduces the common control framework in [Section 15.5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks). This section covers how to build, structure and maintain it. <a href="#fig-5-3">Figure 5.3</a> shows the common control framework as the hub between catalogues and obligations.



<a id="fig-5-3"></a>

![The common control framework as the hub between catalogues and obligations](../../assets/diagrams/rendered/ch05-ccf-hub.png)

*Figure 5.3: The common control framework as the hub between catalogues and obligations*



<a id="sec_5_3_1"></a>

### 5.3.1 Major Control Catalogues

**Definition.** Control catalogues are published, structured collections of security and privacy controls intended to be selected and tailored by organizations.

**Purpose.** They provide comprehensive, vetted starting points for control design.

**What it includes.** <span data-source="nist-sp-800-53r5">NIST SP 800-53 Revision 5</span>, a catalogue of security and privacy controls in 20 families, from access control to supply chain risk management, with control enhancements, and <span data-source="nist-sp-800-53b">SP 800-53B</span> with low, moderate and high baselines and a privacy baseline. <span data-source="iso-iec-27001">ISO/IEC 27001</span> Annex A and ISO/IEC 27002 (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>). The <span data-source="cis-controls-8-1">CIS Controls</span> (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>). The Cloud Security Alliance’s Cloud Controls Matrix version 4.1, with 17 domains and 207 controls for cloud computing, mapped to many standards. Sector catalogues such as <span data-source="pci-dss-4-0-1">PCI DSS</span> for card data.

**Why it is needed.** No organization should invent its controls from scratch. Catalogues encode decades of experience and give a shared vocabulary with auditors, regulators and suppliers.

Catalogues differ in granularity and intent. NIST SP 800-53 is detailed and written for systems; ISO/IEC 27001 Annex A is concise and written for a management system; the CIS Controls are prescriptive and prioritized. A common control framework usually takes its structure from one and its detail from several.

<a id="sec_5_3_2"></a>

### 5.3.2 Building the Common Control Framework

**Definition.** Building a common control framework means defining the organization’s own controls, each stated once in its own terms, and mapping them to every catalogue, regulation and contract that applies.

**Purpose.** It lets one control implementation and one piece of evidence satisfy many obligations.

**What it includes.** A choice of anchor framework for structure, such as <span data-source="iso-iec-27001">ISO/IEC 27001</span> Annex A or NIST <span data-source="nist-csf-2">CSF 2.0</span>. Control statements written for the organization, with owner, scope, implementation description and evidence. Mappings to each obligation’s requirements, using published crosswalks as a starting point and reviewing each link. Links to the platforms, patterns and processes that implement each control. A data model in a tool rather than a spreadsheet once the framework grows beyond a few dozen controls.

**Why it is needed.** Without a common framework, each obligation brings its own control list, evidence requests and audit, and engineering teams answer the same questions repeatedly. With one, a new regulation is a mapping exercise followed by a gap list.

The quality of the mapping decides the value of the framework. A link that says an internal control “maps to” a requirement must mean that the control, as implemented and evidenced, satisfies that requirement for the relevant scope. Optimistic mappings create the illusion of compliance and are usually found by the first serious audit.

<a id="sec_5_3_3"></a>

### 5.3.3 Scoping Controls

**Definition.** Control scoping records, for each control, the parts of the estate to which it applies: organizational units, services, platforms, data classes and locations.

**Purpose.** It allows different obligations to apply to different parts of the estate without duplicating controls.

**What it includes.** Scope attributes on every control and on every architecture element: data classification, regulatory scope (such as the cardholder data environment), risk tier, location and business service. Rules that derive applicable controls from scope. Evidence filtered by scope, so that a <span data-source="pci-dss-4-0-1">PCI DSS</span> assessor sees evidence for the cardholder data environment and a privacy auditor sees evidence for personal-data systems.

**Why it is needed.** A control that is fully implemented in the cloud but absent in stores is not “implemented” for an obligation that covers stores. Scope makes these differences visible and prevents evidence from one environment being presented for another.

Scope also drives architecture. Every system that touches card data enters the cardholder data environment and inherits the strictest controls; every system that stores personal data falls under privacy obligations. Designs that reduce scope, such as tokenization and data minimization, are often the cheapest way to reduce the cost of compliance, as the *Enterprise Architecture Handbook* argues.

<a id="sec_5_3_4"></a>

### 5.3.4 Mapping New Obligations

**Definition.** Mapping a new obligation compares its requirements with the existing common control framework to identify what is already met, what needs strengthening and what is new.

**Purpose.** It turns each new regulation or contract into a bounded gap list instead of a new programme.

**What it includes.** Decomposition of the obligation into individual requirements. Mapping each to existing controls, with a judgement of full, partial or no coverage. Gap analysis covering scope, strength, evidence and timing, such as a reporting deadline shorter than the current incident process supports. New or amended controls. Updates to baselines, patterns and evidence pipelines. Examples of recent obligations with architectural effect include the EU <span data-source="eu-directive-2022-2555">NIS2 Directive</span>, the Digital Operational Resilience Act for financial entities and <span data-source="pci-dss-4-0-1">PCI DSS</span> version 4.0.

**Why it is needed.** Regulations arrive faster than organizations can run separate programmes. A disciplined mapping, done once by people who know both the obligation and the architecture, prevents duplicated controls and focuses investment on real gaps.

Most gaps found by mapping are not missing controls but differences in scope, strength or timing. A regulation may require reporting within 24 hours where the current process takes three days, or multi-factor authentication for all users where it is required only for administrators. These gaps change existing controls rather than adding new ones.

<a id="sec_5_3_5"></a>

### 5.3.5 Maintaining the Framework

**Definition.** Maintenance keeps the common control framework accurate as obligations, architecture and threats change.

**Purpose.** It prevents the framework from decaying into a historical document.

**What it includes.** Owners for each control and for each mapping. Review triggers: new versions of standards, new regulations, architecture changes, incidents and audit findings. Periodic pruning of controls that no longer trace to a requirement. Version control with change history. Metrics such as the share of controls with automated evidence, the share with a named owner and the number of controls per obligation requirement.

**Why it is needed.** Frameworks grow by accretion: every audit finding adds a control, and nothing is ever removed. Within a few years, the framework is too large to maintain and too complex to explain. Regular pruning, supported by traceability, keeps it manageable.

Treating the framework as code helps. When controls, mappings and scope rules are stored as structured data in a repository, with reviews and change history, changes are visible and testable, and the framework can generate the Statement of Applicability, audit evidence lists and baselines automatically.

**Example.** The reference retailer’s common control framework used <span data-source="iso-iec-27001">ISO/IEC 27001</span> Annex A as its structural anchor and <span data-source="nist-csf-2">NIST CSF 2.0</span> for reporting, with control detail drawn from <span data-source="nist-sp-800-53r5">NIST SP 800-53</span> and the <span data-source="cis-controls-8-1">CIS Controls</span>. Each of its controls carried scope attributes for data class, regulatory scope, risk tier and business service. The framework was stored as structured data in a repository; the Statement of Applicability, the <span data-source="pci-dss-4-0-1">PCI DSS</span> evidence list and the three requirement baselines were generated from it.

> [!WARNING]
>
> ### Common Pitfall
>
> Optimistic mappings. A control is marked as satisfying a requirement because the topics are similar, without checking scope, strength or evidence. Review every mapping against the requirement’s exact text and scope, record partial coverage honestly and let the gap list drive work.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to store and manage the common control framework.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Spreadsheets | Fewer than about 50 controls; one or two obligations | Cheap and flexible; poor version control and integration |
> | Governance, risk and compliance platform | Many obligations; audit workflow needed | Workflow and reporting; can drift from the architecture repository |
> | Structured data in a repository (framework as code) | Engineering-led practice; automation of evidence | Versioned and testable; needs engineering skills to maintain |

<a id="sec-control-effectiveness"></a>

## 5.4 Control Effectiveness and Assurance

A control that exists is not necessarily a control that works. Effectiveness asks whether a control, as designed and as operated, actually modifies the risk it was meant to modify. Assurance is the evidence that gives stakeholders justified confidence in that answer. <a href="#fig-5-4">Figure 5.4</a> shows the path from a designed control to an effective one.



<a id="fig-5-4"></a>

![From a designed control to an effective one](../../assets/diagrams/rendered/ch05-assurance.png)

*Figure 5.4: From a designed control to an effective one*



<a id="sec_5_4_1"></a>

### 5.4.1 Design and Operating Effectiveness

**Definition.** Design effectiveness is whether a control, if operated as designed, would achieve its objective; operating effectiveness is whether it actually operates as designed, consistently, over time.

**Purpose.** Distinguishing the two locates the cause of control failures.

**What it includes.** Design reviews that check whether the control addresses the scenario’s path, at the right point, with adequate strength. Operating tests that sample executions over a period, such as access reviews performed each quarter or alerts handled within service levels. Assurance reports that distinguish the two, such as SOC 2 Type 1 reports, which assess design at a point in time, and Type 2 reports, which assess operating effectiveness over a period.

**Why it is needed.** A badly designed control operated perfectly still fails, and a well-designed control operated inconsistently fails intermittently. Remediation differs: redesign in the first case, process or automation in the second.

Architects own design effectiveness. When a control repeatedly fails operating tests, the architect should ask whether the design makes correct operation too hard — a manual review of thousands of entitlements, an alert that fires hundreds of times a day — and whether a different design would make correct operation the default.

<a id="sec_5_4_2"></a>

### 5.4.2 Coverage, Strength and Freshness

**Definition.** Coverage is the share of in-scope assets where a control operates; strength is how well it resists the relevant threats; freshness is how recently its state was verified.

**Purpose.** Together they describe a control’s real contribution to risk reduction.

**What it includes.** Coverage measured from inventories and tool data, such as the share of store servers reporting to endpoint detection. Strength assessed against the threat capability in the scenario, such as phishing-resistant versus one-time-code authentication. Freshness measured by the age of the latest evidence, such as configuration scans from the last 24 hours. Thresholds for each, linked to risk acceptances and appetite rules.

**Why it is needed.** Status reports that say “implemented” hide the three ways controls fail: they miss assets, they are too weak for the attacker, or their state is unknown. Measuring all three prevents comfortable but misleading green dashboards.

Coverage gaps cluster in predictable places: newly acquired estates, operational technology, contractor devices, test environments and systems built outside central platforms. Coverage reporting should be broken down by these segments, because an average of 97% can hide a segment at 40% that an attacker will find first.

<a id="sec_5_4_3"></a>

### 5.4.3 Continuous Control Monitoring

**Definition.** Continuous control monitoring collects evidence of control state and operation automatically and evaluates it against expected values, raising alerts when controls fail.

**Purpose.** It finds control failures when they occur rather than at the next audit.

**What it includes.** Evidence sources: configuration and posture management tools, identity governance, vulnerability management, endpoint management, cloud provider APIs, pipeline results and ticketing systems. Control tests as code that evaluate evidence, such as “no storage bucket in scope is publicly readable”. Alerting and ticketing for failures, with owners and service levels. Dashboards by control, obligation and business service. Retention of evidence for audit.

**Why it is needed.** Point-in-time audits show that controls worked on the day of testing. Attackers exploit the days in between. Continuous monitoring narrows the window between a control failing and the organization knowing.

Not every control can be monitored automatically, and trying to automate everything delays the benefit. A useful order is to automate first the controls on top scenarios’ paths and the shared controls with the widest inheritance, because their failure has the largest effect, and to keep manual sampling for controls that are inherently human, such as management reviews.

<a id="sec_5_4_4"></a>

### 5.4.4 Testing Control Effectiveness

**Definition.** Effectiveness testing checks whether controls stop, detect or limit realistic attacks, using adversarial and simulated techniques.

**Purpose.** It verifies that controls work against attackers, not just against checklists.

**What it includes.** Penetration testing scoped to scenarios and paths. Red, purple and assumed-breach exercises (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Breach and attack simulation that repeats known techniques. Detection testing that replays attacker behaviour and checks for alerts. Recovery testing, such as restoration from backups within the target time. Results linked to controls in the common control framework, updating their effectiveness rating.

Each testing method answers a different question about a control, as the table compares.

<a id="tbl-5-2"></a>



Table 5.2: Methods for testing control effectiveness

| Method | Question it answers | Typical scope |
|:---|:---|:---|
| Penetration testing | Can the path be exploited? | Scenarios and attack paths |
| Red, purple and assumed-breach exercises | How far does a realistic attacker get, and what is seen? | An important business service end to end |
| Breach and attack simulation | Do controls still stop known techniques? | Repeated, automated techniques |
| Detection testing | Does attacker behaviour raise the expected alerts? | Detection rules and their pipelines |
| Recovery testing | Can the service be restored within its target time? | Backups and recovery procedures |



**Why it is needed.** Configuration evidence says a control is present; only testing shows that it works in combination with everything else. Many incidents involve controls that were configured but bypassed, suppressed or never triggered.

Test results should change ratings. When a purple team exercise shows that a detection did not fire, the control’s effectiveness rating in the framework should drop and the risk scenarios that depend on it should be re-estimated. Without that link, test reports become documents read once and filed.

<a id="sec_5_4_5"></a>

### 5.4.5 Assurance Levels and Reporting

**Definition.** Assurance levels describe how much confidence stakeholders can place in claims about controls, based on the independence and rigour of the evidence.

**Purpose.** They let stakeholders weigh evidence appropriately.

**What it includes.** Lines of assurance: control owners’ self-assessment, independent oversight by risk and compliance functions, and internal audit. External assurance: certifications, assessor reports such as <span data-source="pci-dss-4-0-1">PCI DSS</span> reports on compliance, SOC 2 reports and regulatory inspections. Assurance requirements scaled by risk, such as independent testing for controls protecting crown jewels. Reporting that states the source and age of evidence behind each claim.

**Why it is needed.** Boards and regulators increasingly ask not only “are we compliant?” but “how do you know?”. An answer that distinguishes self-assessed claims from independently tested ones is more credible and more useful.

Assurance should be planned rather than accumulated. A simple assurance map — controls on one axis, lines and sources of assurance on the other — shows where several bodies test the same control and where critical controls receive no independent testing at all. Rebalancing that map usually reduces audit burden and improves confidence at the same time.

**Example.** The reference retailer rated each control in its framework on coverage, strength and freshness, and automated monitoring for the 64 controls on the paths of its top scenarios first. Within a year, 74% of controls had automated evidence. Purple team results updated effectiveness ratings directly: a detection for credential dumping on store servers that failed in testing was rated ineffective until a retest passed six weeks later, and the store ransomware scenario’s estimate was raised for that period.

> [!WARNING]
>
> ### Common Pitfall
>
> Average coverage. A dashboard reports 97% coverage for endpoint protection, while the recently acquired stores sit at 40%. Report coverage by segment — acquired estates, operational technology, contractors, test environments — and set thresholds per segment, not just overall.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to assure a critical shared control.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Owner self-assessment with evidence | Low-impact control; strong owner | Cheap; limited independence |
> | Continuous monitoring plus periodic independent testing | High inheritance or on top scenario paths | Timely and credible; tooling and testing cost |
> | External certification or attestation | Customers or regulators require it | Recognized assurance; point-in-time and scope-limited |

<a id="sec-security-patterns"></a>

## 5.5 Security Patterns and Anti-Patterns

A security pattern is a proven solution to a recurring security problem in a given context, documented so that others can apply it. Patterns are the unit of reuse below reference architectures (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>): they capture a combination of controls that works, with its forces and consequences. Anti-patterns capture combinations that keep failing.

<a id="sec_5_5_1"></a>

### 5.5.1 What a Security Pattern Is

**Definition.** A security pattern describes a recurring security problem, the context in which it arises, the forces that make it hard, a solution that resolves those forces and the consequences of applying it.

**Purpose.** It transfers design knowledge between teams and over time.

**What it includes.** A name that becomes shared vocabulary. Problem and context. Forces, such as latency against inspection or usability against assurance. Solution, as a structure of components and responsibilities. Consequences, including new risks the pattern introduces. Known uses. Related patterns. The pattern form follows the tradition of design patterns, applied to security by authors such as Schumacher and colleagues, and Fernandez.

**Why it is needed.** Most security design problems have been solved many times. Without patterns, teams rediscover solutions slowly and often incorrectly; with patterns, a review can ask “which pattern did you use and why?” and focus on the context.

The consequences section is the most valuable and the most often omitted. A pattern that centralizes token validation in a gateway also centralizes failure; a pattern that tokenizes data introduces a token vault that becomes a crown jewel. Documenting these consequences prevents teams from adopting a pattern without accepting what comes with it.

<a id="sec_5_5_2"></a>

### 5.5.2 A Core Pattern Catalogue

**Definition.** A core pattern catalogue is the organization’s selected set of security patterns, covering the problems its teams meet most often.

**Purpose.** It gives teams a short, trusted list instead of the whole literature.

**What it includes.** Identity and access patterns, such as the central authenticator, the token exchange for service-to-service calls, step-up authentication and break-glass access. Boundary patterns, such as the secure API gateway, the enclave gateway for sites and the egress proxy. Data patterns, such as tokenization, envelope encryption, field-level encryption and pseudonymization for analytics. Secrets patterns, such as the secrets broker with short-lived credentials. Operational patterns, such as immutable infrastructure, the isolated backup domain and the privileged access workstation. Each with links to the controls it implements and the reference architectures that use it.

**Why it is needed.** A catalogue of two hundred patterns is as unusable as none. A short catalogue, chosen from the organization’s own review history and incidents, covers most designs and becomes part of the shared language of delivery teams.

The catalogue should grow from evidence. When the design authority sees the same problem solved three times, it is a candidate pattern; when a pattern is rarely used or often departed from, it is a candidate for revision or removal. The *Solutions Architecture Handbook*’s pattern catalogue offers a broader starting point.

<a id="sec_5_5_3"></a>

### 5.5.3 Security Anti-Patterns

**Definition.** A security anti-pattern is a commonly used solution that appears reasonable but repeatedly leads to security failures.

**Purpose.** Naming anti-patterns helps teams recognize and avoid them.

**What it includes.** Perimeter-only trust, where anything inside the network is trusted. Shared and generic accounts that destroy accountability. Hard-coded or long-lived secrets in code and configuration. Fail-open defaults, where a security component’s failure silently allows access. Security by obscurity as the only control. The god administrator, one identity with rights over every control plane. Bolt-on encryption that protects data at rest while every service can read it in clear. Compliance theatre, where controls are optimized for audit evidence rather than for risk.

**Why it is needed.** Anti-patterns persist because they are convenient and their failures appear only later. Naming them in standards and review checklists makes the convenience visible as a risk decision.

Each anti-pattern should be paired with the pattern that replaces it and a migration path. Telling a team “no shared accounts” without offering a workable alternative for a shared store device produces either non-compliance or a worse workaround. <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>’s shift sign-in with badge and PIN is an example of a replacement designed for the constraint.

<a id="sec_5_5_4"></a>

### 5.5.4 Patterns as Paved Roads

**Definition.** A pattern becomes a paved road when it is implemented as a ready-to-use platform capability, template or library that teams adopt by default.

**Purpose.** It makes the secure solution the easiest one.

**What it includes.** Infrastructure-as-code modules, service templates, libraries and platform features that implement patterns. Default configurations that meet the pattern’s controls. Documentation that explains when the paved road applies and how to request departures. Ownership and versioning by a platform team. Measurement of adoption.

**Why it is needed.** A documented pattern still requires each team to implement it correctly. A paved road implements it once, so that hundreds of teams inherit a correct implementation and its evidence.

Paved roads shift the architect’s role from reviewing designs to designing defaults. Every hour spent making the paved road better saves many hours of review, and every departure from it is a signal that the road does not yet fit some real need. [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-paved-roads) describes how platform teams build and operate these roads.

<a id="sec_5_5_5"></a>

### 5.5.5 Governing Patterns

**Definition.** Pattern governance decides which patterns are approved, how they change and how departures are handled.

**Purpose.** It keeps the catalogue trustworthy and current.

**What it includes.** An approval path through the design authority. Versioning and change logs. Review triggers: new threats, incidents, platform changes and repeated departures. Status values, such as proposed, approved, deprecated and retired. Links from patterns to standards, controls, reference architectures and paved roads. Deprecation with migration guidance and dates.

**Why it is needed.** Patterns age. Cryptographic choices, identity protocols and platform features change, and a pattern approved five years ago may now be an anti-pattern. Governance ensures teams know which patterns are current.

Deprecation needs as much care as approval. When a pattern is deprecated, systems using it become debt; the practice should know which systems those are, publish a migration path and track progress. Without that, deprecated patterns live on in the estate long after they disappear from the catalogue.

**Example.** The reference retailer’s core pattern catalogue held 22 patterns, chosen from two years of design reviews and incidents, each linked to the controls it implemented. Nine were available as paved roads, including the secure API gateway, the secrets broker and the isolated backup domain. The catalogue also named eight anti-patterns, each with its replacement; shared store accounts were replaced by the shift sign-in pattern of <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Patterns without consequences. A pattern describes its solution but not the new risks it introduces, such as a token vault becoming a crown jewel or a gateway becoming a single point of failure. Document consequences and the controls they require as part of every pattern.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form in which to provide a security pattern.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Documented pattern only | Diverse technologies; experienced teams | Flexible; each team must implement correctly |
> | Paved road implementation | Standard platforms; many teams | Correct by default; platform team must maintain it as a product |
> | Mandatory platform control | Critical risk; no legitimate variation | Uniform; no flexibility, departures need formal exceptions |

<a id="sec-controls-worked-example"></a>

## 5.6 Worked Example — A Common Control Set for PCI DSS, NIS2 and ISO 27001

**Context and constraints.** Two years into its programme, the reference retailer faced three obligations at once. <span data-source="pci-dss-4-0-1">PCI DSS</span> version 4.0.1 brought requirements that became mandatory on 31 March 2025, including management of payment page scripts and detection of unauthorized changes to them — directly relevant to the card-skimming incident described in <a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a> — and multi-factor authentication for all access into the cardholder data environment. Legal counsel concluded that the retailer’s online marketplace, as a digital provider under Annex II, brought it into the scope of the national transposition of the EU <span data-source="eu-directive-2022-2555">NIS2</span> Directive as an important entity, with its risk-management measures under Article 21 and its incident reporting stages under Article 23: an early warning within 24 hours, an incident notification within 72 hours and a final report within one month. The <span data-source="iso-iec-27001">ISO/IEC 27001</span> certification of online ordering was due for its first surveillance audit. The common control framework held 171 controls with 68% automated evidence, but PCI DSS evidence was still collected by a separate team with its own spreadsheets.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-5-3"></a>



Table 5.3: Options considered for one control set across PCI DSS, NIS2 and ISO/IEC 27001

| Option | Description | Main drawback |
|:---|:---|:---|
| Separate programmes | A PCI DSS project, a NIS2 project and the ISMS, each with its own controls and evidence | Triple effort; inconsistent controls for the same risks |
| Extend the PCI DSS programme to cover NIS2 | Use the PCI DSS team and controls as the base | PCI DSS scope is narrow by design; NIS2 applies to the whole entity |
| Map both obligations into the common control framework | One control set, scoped by attributes, with generated evidence per obligation | Mapping effort; requires the PCI DSS team to work from the shared framework |



**Outcome.** The retailer mapped every PCI DSS requirement and the ten risk-management measures of NIS2 Article 21 to its common control framework, judging each link as full, partial or none and checking scope. PCI DSS mapped to 96 existing controls; 14 links were partial, mostly because evidence was not scoped to the cardholder data environment. NIS2 mapped to 118 controls; gaps concerned the 24-hour early warning, supply chain security for critical suppliers, and the Article 20 obligations for management bodies to approve and oversee the measures and to follow training. Nine controls were added and 21 strengthened, bringing the framework to 180 controls. The PCI DSS team moved to the shared framework, and evidence lists for PCI DSS, NIS2 and ISO/IEC 27001 were generated from it, filtered by scope. <a href="#fig-5-5">Figure 5.5</a> shows one common control set mapped to several obligations.



<a id="fig-5-5"></a>

![One common control set mapped to several obligations](../../assets/diagrams/rendered/ch05-common-controls.png)

*Figure 5.5: One common control set mapped to several obligations*



**Costs and measures.** The mapping took about 90 days of analyst and architect effort; implementing the gaps took most of a year. Automated evidence rose from 68% to 74% of controls. The PCI DSS assessment, the ISO/IEC 27001 surveillance audit and the first NIS2 supervisory questionnaire all drew on the same evidence store; requests for evidence from engineering teams fell by about 40% compared with the previous year. The payment page script inventory and change detection, implemented as a paved-road pattern for checkout pages, detected two unauthorized script changes introduced through a marketing tag manager in its first six months, both blocked before reaching production.

**Failure scenario.** During the PCI DSS assessment, the assessor rejected evidence for automated audit log review in the cardholder data environment. The common control for security monitoring was mapped as fully meeting the requirement, and its evidence showed alerts from the central log platform; but the platform’s collection rules for stores excluded the payment terminal management segment, added after the original mapping. The mapping had been reviewed against the control’s design, not against its current scope. The retailer fixed the collection rules within two weeks, added a scope check to the control test that compared monitored segments with the cardholder data environment inventory, and made every mapping review include a comparison of the control’s evidence scope with the obligation’s scope.

> [!NOTE]
>
> ### Review Checklist — Security Requirements and Control Design
>
> - □ Every security requirement traces to an attribute, a scenario, an obligation or a principle.
> - □ Requirements are testable, classified by type and level, and inherited requirements are explicit.
> - □ Top scenarios have controls that stop, notice, limit and restore, in independent layers.
> - □ One common control framework, with scope attributes, is mapped to every obligation.
> - □ Mappings are reviewed for scope, strength and evidence, and partial coverage is recorded.
> - □ Controls are measured by coverage, strength and freshness, with continuous monitoring on top scenario paths.
> - □ A short pattern catalogue with consequences, anti-patterns and paved roads is governed by the design authority.

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- Good security requirements come from the business attribute profile, the risk scenarios and the obligations, and they are written so they can be designed, tested and traced.
- Controls differ in what they do, how they work and where they sit; a sound architecture layers them so that the failure of one does not mean the failure of the defence.
- Control catalogues provide the raw material; the common control framework is the organization’s own set, mapped to every obligation.
- A control that exists is not necessarily a control that works; effectiveness asks whether it modifies the risk as designed and as operated.
- Security patterns are the unit of reuse below reference architectures, and they can be offered as documents, paved roads or mandatory platform controls.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  How should security requirements reach delivery teams, and when is a baseline with backlog items and pipeline checks better than a document per project (<a href="#sec-risks-to-requirements">Section 5.1</a>)?
2.  When should a control that many systems need sit in a shared platform, in each application or in both (<a href="#sec-control-types-layers">Section 5.2</a>)?
3.  What are the trade-offs of keeping the common control framework in spreadsheets, a GRC platform or structured data in a repository (<a href="#sec-control-catalogues">Section 5.3</a>)?
4.  How should a critical shared control be assured, and what does continuous monitoring add to independent testing (<a href="#sec-control-effectiveness">Section 5.4</a>)?
5.  In the common control set for <span data-source="pci-dss-4-0-1">PCI DSS</span>, <span data-source="eu-directive-2022-2555">NIS2</span> and ISO 27001, why did the assessor reject the log review evidence, and what check was added to every mapping review (<a href="#sec-controls-worked-example">Section 5.6</a>)?

<a id="sec_5_8"></a>

## 5.8 Further Reading

<!-- library:further-reading ch05 -->

- Joint Task Force. *Security and Privacy Controls for Information Systems and Organizations*. NIST Special Publication 800-53 Revision 5, 2020.
- Joint Task Force. *Control Baselines for Information Systems and Organizations*. NIST Special Publication 800-53B, 2020.
- Cloud Security Alliance. *Cloud Controls Matrix (CCM)* and *Consensus Assessments Initiative Questionnaire (CAIQ)*.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- OWASP. *Application Security Verification Standard*, version 5.0. 2025.
- Beckers, K. *Pattern and Security Requirements: Engineering-Based Establishment of Security Standards*. Springer, 2015.
- Fernandez, E. B. *Security Patterns in Practice: Designing Secure Architectures Using Software Patterns*. Wiley, 2013.

<!-- /library -->

---

← [4. Security Risk Engineering](ch04-security-risk-engineering.md) · [Contents](../../README.md) · [6. Identity Architecture](ch06-identity-architecture.md) →
