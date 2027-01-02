← [1. Security Architecture Foundations](ch01-security-architecture-foundations.md) · [Contents](../../README.md) · [3. Security Frameworks and Reference Architectures](ch03-security-frameworks-and-reference-architectures.md) →

<a id="sec-security-architecture-practice"></a>

# 2. The Security Architecture Practice

A security architecture is only as good as the practice that keeps it. Designs age, teams change, new products arrive every quarter and the threat landscape moves faster than any document. The practice is the standing capability that turns security architecture from a one-off project into a service the organization can rely on: a mandate that says what it decides, services that delivery teams can request, roles that scale beyond a handful of experts, an engagement model that reaches teams early, a design authority that decides consistently and a way to track the debt that every compromise leaves behind. This chapter describes that practice. It builds on the enterprise architecture practice described in the *Enterprise Architecture Handbook* and on the role described in the Security Architect Role chapter of this book, and it prepares the frameworks of <a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a> and the risk and control methods of Chapters <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a> and <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Security architecture depends on one or two people and stops when they are absent.
> - Delivery teams see the security function as a gate that says no late in the project.
> - Nobody can say what the security architects are responsible for or how to engage them.
> - Security reviews give different answers to similar designs.
> - Security compromises accepted in past projects are not recorded anywhere.

> [!TIP]
>
> ### Key Takeaway
>
> Give security architecture a written mandate and a catalogue of services, scale it through federated roles and security champions, engage delivery teams early in proportion to risk, decide through one security design authority with published criteria, and record every accepted compromise as security architecture debt with an owner and a date.

<a id="sec-security-practice-mandate"></a>

## 2.1 Mandate, Charter and Services

A practice without a mandate negotiates its authority in every project. A charter states what the practice decides, advises on and is informed about, and a service catalogue tells delivery teams what they can ask for. Together they make the practice predictable for the rest of the organization. <a href="#fig-2-1">Figure 2.1</a> shows the services of a security architecture practice.



<a id="fig-2-1"></a>

![The services of a security architecture practice](../../assets/diagrams/rendered/ch02-practice-services.png)

*Figure 2.1: The services of a security architecture practice*



<a id="sec_2_1_1"></a>

### 2.1.1 The Security Architecture Mandate

**Definition.** The mandate is the formal statement, approved by executive management, of the security architecture practice’s purpose, scope and decision rights.

**Purpose.** It establishes which security design decisions the practice owns, so that authority does not depend on personal influence.

**What it includes.** The scope: enterprise, solution and software security architecture, and which parts of the estate. Decision rights, for example approval of security standards, of deviations from them and of security designs for systems above a risk threshold. Advisory rights, for example on product selection and supplier assessments. The sponsor, usually the chief information security officer or the chief architect, and the escalation path to the risk committee.

**Why it is needed.** Without a mandate, security architects are consulted when a project manager remembers them and ignored when the advice is inconvenient. A mandate also protects delivery teams: it tells them exactly which decisions need security approval and which do not, so they can plan for the first and move fast on the second.

The decision rights matter more than the wording. A useful test is to list the ten security decisions that caused the most friction in the last year and check, for each, whether the mandate says who decides. If it does not, the mandate will not settle the next dispute either.

A mandate should be short — one or two pages — and reviewed yearly. Longer documents tend to list activities instead of decisions, and activities are better described in the service catalogue.

<a id="sec_2_1_2"></a>

### 2.1.2 The Charter and Its Boundaries

**Definition.** The charter turns the mandate into working rules: principles of engagement, interfaces with neighbouring functions and the boundaries of the practice’s responsibility.

**Purpose.** It prevents overlaps and gaps with enterprise architecture, security engineering, security operations, risk and compliance, and internal audit.

**What it includes.** A responsibility matrix for recurring decisions, such as approving a new identity provider, accepting a residual risk or choosing a logging platform. Interfaces with the enterprise architecture practice, including the shared repository and the design authority. Interfaces with security operations for telemetry requirements and incident feedback. A statement that the practice designs and advises but does not accept risk on behalf of business owners.

**Why it is needed.** The most common conflict in security functions is between the people who design controls and the people who run them. A charter that makes the interface explicit — architecture specifies what a control must do and what telemetry it must produce, operations states what it can run and what it observes — turns that conflict into a working relationship.

Boundaries should be written as interfaces, not exclusions. Saying that security operations owns detection content is less useful than saying that the practice defines which events each design must produce and operations decides how to use them. The interface tells both sides what they owe each other.

<a id="sec_2_1_3"></a>

### 2.1.3 The Service Catalogue

**Definition.** The service catalogue lists the services the security architecture practice provides, each with a description, the way to request it, the expected lead time and the outputs.

**Purpose.** It makes the practice consumable: delivery teams know what to ask for and when.

**What it includes.** Typical services: security design consultation; threat modelling facilitation; security architecture review; pattern and reference architecture development; security requirements for procurement; supplier and product security assessment; security exception assessment; security architecture roadmap and target-state work. Lead times, such as five working days for a review of a tier 2 design. Self-service alternatives, such as published patterns and checklists.

**Why it is needed.** A practice that works only through personal requests is invisible to most teams and overloaded by a few. A catalogue with self-service options redirects routine requests to published material and keeps the architects’ time for the decisions that need them. The *Enterprise Architecture Handbook* describes the same approach for the enterprise architecture function in [Section 2.4](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch02-enterprise-architecture-practice.md#sec-engagement-model).

A catalogue also exposes demand the practice cannot meet. When requests for one service, such as supplier assessments, consistently exceed its capacity, the catalogue gives the chief security architect evidence to ask for staff, automate the service or narrow its scope, instead of quietly letting lead times grow.

<a id="sec_2_1_4"></a>

### 2.1.4 Funding and Capacity

**Definition.** Funding and capacity planning decide how many security architects the practice needs, how they are paid for and how their time is allocated between services.

**Purpose.** It aligns the practice’s size with the demand from delivery and with the organization’s risk.

**What it includes.** A demand model based on the number of initiatives per year, their risk tiers and the effort per tier. A split of time between reactive services (reviews, consultations) and proactive work (patterns, roadmaps, debt reduction), with a target such as 60% to 40%. A funding model: central budget, allocation to portfolios, or a mix. Measures of utilization and lead time that trigger a capacity review.

**Why it is needed.** Security architecture practices are usually sized by history, not by demand. When demand grows, lead times rise, teams bypass the practice, and the architects spend all their time on reviews and none on the patterns that would reduce the need for reviews.

Capacity planning should start from the portfolio, not from the team. Counting the initiatives expected next year by risk tier and multiplying by the typical effort per tier gives a defensible estimate of architect hours, which is easier to fund than a request for more people without a demand model.

<a id="sec_2_1_5"></a>

### 2.1.5 Measuring the Practice

**Definition.** Practice measures show whether the security architecture practice delivers value to the organization and to delivery teams.

**Purpose.** They justify funding, reveal bottlenecks and guide improvement.

**What it includes.** Outcome measures, such as the share of important business services with a current security architecture and threat model, or the number of high risks without a treatment decision. Service measures, such as review lead time and the share of designs reviewed before implementation started. Satisfaction of delivery teams. Adoption of patterns and shared services. Measures of debt, described in <a href="#sec-security-architecture-debt">Section 2.5</a>.

**Why it is needed.** Counting reviews performed rewards the practice for being a gate. Measuring outcomes and lead times rewards it for making secure delivery faster.

Measures should be few and reviewed together with delivery leaders. A practice that reports twenty indicators to itself learns little; one that discusses four indicators each quarter with the people it serves learns where it slows them down and where its advice is ignored, and can act on both.

**Example.** The reference retailer’s mandate, approved by the chief information officer and the chief information security officer, gave the practice decision rights over security standards, security designs of tier 1 and tier 2 initiatives and all security exceptions, and advisory rights over product selection. Its catalogue listed eight services with lead times, including a five-day review for tier 2 designs and same-week threat modelling facilitation for tier 1. The first quarterly report showed a median review lead time of 4 working days and 71% of tier 1 and 2 designs reviewed before implementation started.

> [!WARNING]
>
> ### Common Pitfall
>
> A mandate of activities rather than decisions. The charter lists everything the practice does — reviews, advice, workshops — but not what it decides. Delivery teams then treat every interaction as optional. State decision rights explicitly and keep activities in the service catalogue.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to fund the security architecture practice.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central budget | Small or new practice | Simple; demand is not visible to those who create it |
> | Allocation to portfolios or value streams | Product-oriented organization | Demand visible; risk of starving low-budget areas |
> | Central core plus funded embedded architects | Large organization | Balanced; more complex to manage |

<a id="sec-security-practice-roles"></a>

## 2.2 Roles and Federation

A small central team cannot design security for hundreds of systems. Mature practices federate: a central core sets direction and owns shared services, domain security architects work with portfolios, and security champions inside delivery teams apply the patterns daily. This section describes these roles and how they work together. <a href="#fig-2-2">Figure 2.2</a> shows a federated security architecture practice.



<a id="fig-2-2"></a>

![A federated security architecture practice](../../assets/diagrams/rendered/ch02-federation.png)

*Figure 2.2: A federated security architecture practice*



<a id="sec_2_2_1"></a>

### 2.2.1 The Chief Security Architect

**Definition.** The chief security architect leads the practice and owns the enterprise security architecture: principles, standards, services catalogue, target state and roadmap.

**Purpose.** The role gives security architecture one accountable leader who can speak with executives, the chief architect and the chief information security officer as a peer.

**What it includes.** Ownership of the security architecture roadmap and its link to the enterprise roadmap. Chairing or co-chairing the security design authority. Final decision on security standards within the mandate. Development of the practice’s people and methods. Representation of security architecture in investment and governance forums.

**Why it is needed.** Without a leader, security architects become specialists attached to projects, and nobody owns the coherence of the whole. The role also gives the chief information security officer a design counterpart who translates risk decisions into architecture.

The role is also a translator. The chief security architect explains technical risk to executives in terms of business services and explains business priorities to engineers in terms of controls and trade-offs. Organizations that fill the role with a pure technologist or a pure risk manager usually lose one side of that conversation.

<a id="sec_2_2_2"></a>

### 2.2.2 Domain Security Architects

**Definition.** Domain security architects own security architecture for a domain of the estate, such as identity and access, cloud and platform, data, applications or operational technology.

**Purpose.** They provide depth that a generalist cannot, and they own the patterns and standards of their domain.

**What it includes.** A domain target state and roadmap within the enterprise security roadmap. Ownership of the domain’s patterns, reference architectures and standards. Reviews of designs that fall mainly in their domain. Close work with the engineering teams that run the domain’s shared services, such as the identity team or the platform team.

**Why it is needed.** Security has become too broad for one person to know in depth. An identity architecture decision, a cloud guardrail and a store network design need different expertise, and the quality of each improves when one person owns it over time.

Domain boundaries should follow the estate’s real risk concentrations, not an abstract taxonomy. A retailer with hundreds of stores needs a domain architect who understands store networks and devices; a software company may need one for product security instead. Domains are revisited when the estate or its threats change.

<a id="sec_2_2_3"></a>

### 2.2.3 Security Champions

**Definition.** Security champions are members of delivery teams — developers, testers, engineers — who spend part of their time as the team’s security contact, trained and supported by the practice.

**Purpose.** They bring security knowledge into every team at a cost the organization can afford.

**What it includes.** A selection process, usually voluntary with the team lead’s agreement. A time allocation, such as 10% of working time. Training on threat modelling, secure design patterns and the practice’s services. A community of practice with regular sessions. Recognition in career paths. The [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch02-secure-development-programmes-and-maturity.md#sec-champions-enablement) describes the champion’s role in delivery in detail.

**Why it is needed.** Champions are how the practice reaches the many decisions that are too small for a review. A champion who knows the patterns can apply them in a sprint and escalate only what departs from them.

Champions need explicit time, recognition and a way out. Time written into team plans, a visible community with its own forum and a clear rule that the role rotates after one or two years keep the network alive; champions who are volunteered without time or recognition stop answering questions within months.

<a id="sec_2_2_4"></a>

### 2.2.4 Federation Models

**Definition.** A federation model defines how central, domain and embedded security architecture roles are organized and how authority is shared between them.

**Purpose.** It matches the practice’s structure to the organization’s operating model.

**What it includes.** Central: all security architects in one team, assigned to work by demand. Domain: architects aligned to portfolios or value streams, reporting to the central practice. Embedded: architects in product organizations, with a dotted line to the practice. Common to all: shared standards, one design authority and one repository.

**Why it is needed.** The enterprise architecture function of the organization usually already follows one of these models, as the *Enterprise Architecture Handbook* describes in [Section 2.2](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch02-enterprise-architecture-practice.md#sec-ea-operating-models). A security practice that follows a different model creates friction in every shared forum; one that follows the same model can share reviews, repositories and governance.

Whatever the model, the practice should write down who decides in each case. A matrix of decision types against roles — standard, deviation, tier 1 design, tier 2 design, product choice — removes most disputes before they start and makes the federation model auditable rather than a matter of goodwill.

<a id="sec_2_2_5"></a>

### 2.2.5 Competencies and Career Paths

**Definition.** The competency framework describes the knowledge and skills expected at each level of the security architect role, and career paths show how people move into and through it.

**Purpose.** It makes hiring, development and promotion consistent, and it gives engineers a visible route into architecture.

**What it includes.** Competencies in architecture (modelling, trade-off analysis, communication), in security domains (identity, cryptography, network, cloud, application, data), in risk and compliance, and in leadership. Levels from associate to principal. Entry routes from security engineering, from software or solutions architecture and from security operations. External frameworks used as references, such as the <span data-source="enisa-ecsf">European Cybersecurity Skills Framework</span> and the NICE Framework.

**Why it is needed.** Security architects are scarce. Organizations that can grow them from their own engineers and architects depend less on a tight hiring market and keep knowledge of their own estate.

Career paths also decide retention. Security architects who see no route beyond their current role move to vendors or consultancies, taking the organization’s context with them. A path that leads to principal architect or chief architect roles, and rotations through platform and product teams, keeps that context inside.

**Example.** After the acquisition, the reference retailer’s practice grew to a chief security architect and three domain security architects — identity and access, cloud and platform, and stores and operational technology — plus 22 security champions across its stream-aligned teams. Champions spent 10% of their time on the role, met fortnightly, and handled 64% of design questions without involving an architect in the following year.

> [!WARNING]
>
> ### Common Pitfall
>
> Champions in name only. Teams nominate a champion, but the role has no time allocation, no training and no recognition, so it lapses within months. Agree the time with team leads, train champions before they start and include the role in performance and career discussions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the federation model for security architecture.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central team | Fewer than about 20 delivery teams | Consistent; distant from delivery |
> | Domain architects plus champions | Product or value-stream organization | Scales and stays close to teams; needs strong standards |
> | Embedded in product organizations | Large, autonomous business units | Very close to delivery; risk of divergent practices |

<a id="sec-security-practice-engagement"></a>

## 2.3 Engagement Models with Delivery Teams

How the practice engages with delivery teams decides whether security shapes designs or only inspects them. Early, proportionate and self-service engagement changes designs at low cost; late, uniform and manual engagement finds problems when they are expensive to fix. <a href="#fig-2-3">Figure 2.3</a> shows risk tiering of engagements with delivery teams.



<a id="fig-2-3"></a>

![Risk tiering of engagements with delivery teams](../../assets/diagrams/rendered/ch02-engagement-tiers.png)

*Figure 2.3: Risk tiering of engagements with delivery teams*



<a id="sec_2_3_1"></a>

### 2.3.1 Risk Tiering of Initiatives

**Definition.** Risk tiering classifies initiatives by their security risk, using a short questionnaire, so that the depth of security architecture engagement matches the risk.

**Purpose.** It concentrates scarce architect time where it matters and lets low-risk work proceed with self-service guidance.

**What it includes.** A questionnaire of about ten questions: does the initiative touch an important business service, personal or payment data, internet exposure, privileged access, a new supplier, a new technology? Tiers, such as tier 1 (full engagement), tier 2 (review) and tier 3 (self-service checklist). A rule that re-tiers an initiative when its scope changes.

The tiers differ in what triggers them and in how much of the practice’s time each initiative receives, as the table shows.

<a id="tbl-2-1"></a>



Table 2.1: Risk tiers of initiatives and the engagement each receives

| Tier | Typical triggers | Engagement | Main artefacts |
|:---|:---|:---|:---|
| Tier 1 | An important business service, payment data, internet exposure or privileged access | Full engagement from discovery to design review | Threat model, trust boundary diagram, design decision |
| Tier 2 | Personal data, a new supplier or a new technology, without tier 1 triggers | Review at design | Short threat model and review record |
| Tier 3 | None of the above | Self-service checklist | Completed checklist |



**Why it is needed.** Treating every initiative the same either overloads the practice or makes reviews superficial. Tiering is the simplest lever to scale a practice without hiring.

The questionnaire should be short enough to answer in a few minutes and owned by the practice, not by each team. Ten questions on data sensitivity, exposure, business criticality, novelty and supplier involvement usually separate the initiatives that need an architect from those that only need the paved road.

<a id="sec_2_3_2"></a>

### 2.3.2 Early Engagement and Threat Modelling

**Definition.** Early engagement is the involvement of security architecture during discovery and initial design, typically through a threat modelling session, before the main design decisions are fixed.

**Purpose.** It influences design while change is cheap.

**What it includes.** A trigger in the delivery process, such as the start of discovery for tier 1 and 2 initiatives. A facilitated threat modelling session with the team, using the methods of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> and the team-level practice described in the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling). A short output: the main threats, the patterns to use and the open questions. A follow-up at design review.

**Why it is needed.** A security review after the design is complete can only accept, reject or add compensating controls. A threat model during discovery can change the design itself — for example, by keeping card data out of a system entirely.

Threat modelling is most valuable when the delivery team does it with the architect, not for them. A session where the team draws its own flows and names its own threats builds knowledge that outlives the review, while a model written by an architect alone is often filed and forgotten.

<a id="sec_2_3_3"></a>

### 2.3.3 Paved Roads and Self-Service

**Definition.** Paved roads are pre-approved patterns, templates and platform services that implement security standards by default, so that teams that follow them need little or no review.

**Purpose.** They make the secure way the easy way and reduce review demand.

**What it includes.** Reference architectures for common solution types, such as a public web application or an internal API. Platform services with security built in, such as landing zones and pipelines (Chapters <a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">12</a> and <a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a>). Templates for security requirements and threat models. A rule that deviations from a paved road need review, while adherence needs only a check.

**Why it is needed.** Reviews do not scale; paved roads do. The *Enterprise Architecture Handbook* describes guardrails and paved roads as an enterprise instrument in [Section 6.4](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads); the security practice is one of their main authors.

A paved road needs an owner, a version and a deprecation rule. Without them, the road drifts: teams fork templates, old versions keep running and the security properties the road promised quietly disappear. Treating each road as a product with a backlog keeps it trustworthy.

<a id="sec_2_3_4"></a>

### 2.3.4 Engagement in Agile and Product Delivery

**Definition.** Engagement in agile and product delivery adapts security architecture to teams that deliver continuously rather than through project phases.

**Purpose.** It keeps security architecture relevant when there is no single “design phase” to review.

**What it includes.** Security architecture work in the backlog, as enablers and acceptance criteria. Threat modelling of changes rather than of whole systems. Architecture decision records reviewed asynchronously. Participation of champions in refinement. Periodic architecture health checks of products instead of one-time approvals.

**Why it is needed.** Gate-based reviews do not fit teams that deploy daily. Without adaptation, teams either ignore the gates or wait for them, and both outcomes are worse than continuous engagement.

Security work should appear in the same backlog as other work. Security stories with acceptance criteria, estimated and prioritized by the product owner with the architect’s advice, are delivered; security requirements kept in a separate document are discovered at release time, when changing them is most expensive.

<a id="sec_2_3_5"></a>

### 2.3.5 Engaging with Procurement and Suppliers

**Definition.** Engagement with procurement brings security architecture into the selection of products and suppliers before contracts are signed.

**Purpose.** It ensures that security requirements are part of selection and that the architecture is not decided by a purchase.

**What it includes.** Security requirements templates for requests for proposal, derived from the common control set (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). Participation in evaluation for tier 1 and 2 purchases. Supplier security assessments, described in <a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>. Contract clauses for security, audit rights and incident notification.

**Why it is needed.** Many security architecture problems start with a software-as-a-service product bought by a business unit that cannot integrate with the identity provider or export its logs. Changing that after signature is slow and expensive.

Procurement is also where security requirements become enforceable. Requirements written into the contract — evidence of testing, notification times for incidents, right to audit, data location — can be demanded later; requirements agreed only in a meeting cannot. The practice should own the security schedule used in contracts.

**Example.** The reference retailer’s tiering questionnaire classified about 120 initiatives a year: 13 as tier 1, 37 as tier 2 and the rest as tier 3, consistent with the triage in its architecture governance. Tier 1 initiatives received a threat modelling session in discovery; tier 3 initiatives completed a checklist against the paved roads, with champions signing off.

> [!WARNING]
>
> ### Common Pitfall
>
> The review at the end. Security architecture is engaged only when the design document is finished, so every finding is a late change or an exception. Tie engagement to the start of discovery for higher tiers, and make the review confirm decisions that were taken with security present.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default engagement for a mid-risk initiative.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full review by an architect | Few initiatives; high regulatory pressure | Thorough; slow and costly |
> | Threat model plus asynchronous decision review | Product teams with champions | Early influence; relies on champion quality |
> | Paved-road checklist only | Initiative fits a reference architecture | Fast; misses risks outside the pattern |

<a id="sec-security-design-authority"></a>

## 2.4 Security Design Authority and Reviews

Even with paved roads and champions, some decisions need a formal forum: standards, deviations, high-risk designs and residual risks that business owners must accept. The security design authority is that forum. Its value depends on consistency, speed and transparency. <a href="#fig-2-4">Figure 2.4</a> shows decisions through the security design authority and precedent.



<a id="fig-2-4"></a>

![Decisions through the security design authority and precedent](../../assets/diagrams/rendered/ch02-design-authority.png)

*Figure 2.4: Decisions through the security design authority and precedent*



<a id="sec_2_4_1"></a>

### 2.4.1 The Security Design Authority

**Definition.** The security design authority is the forum that takes security architecture decisions within the practice’s mandate and records them.

**Purpose.** It ensures that similar designs receive similar decisions and that each decision is documented with its rationale.

**What it includes.** Membership: the chief security architect, domain security architects, representatives of security operations and engineering, and the relevant enterprise or solution architect. A cadence, such as weekly, with an asynchronous path for simple items. Decision types: approval of standards and patterns, approval of tier 1 designs, approval of deviations and recommendations on residual risk. Published decisions in the repository.

**Why it is needed.** Decisions taken by individual architects in project meetings are inconsistent and invisible. A design authority creates a body of precedent that teams can consult before they ask.

The authority’s membership should be stable but not closed. A core of the chief security architect, domain architects and a representative of security operations gives continuity, while the architects and product owners of the initiatives under review join for their item and bring the delivery view.

<a id="sec_2_4_2"></a>

### 2.4.2 Integration with Architecture Governance

**Definition.** Integration means running security design decisions through the same governance structures as other architecture decisions, rather than in a separate track.

**Purpose.** It avoids double reviews and conflicting decisions between architecture and security.

**What it includes.** A combined design authority, or a security design authority that reports into the architecture board. A combined review checklist for architecture and security. One repository of decisions. Shared tiering of initiatives. The *Enterprise Architecture Handbook* describes the architecture governance structures this plugs into in [Section 18.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch18-enterprise-architecture-governance.md#sec-governance-structures).

**Why it is needed.** Teams that face separate architecture and security reviews receive conflicting advice and lose weeks. A combined process is faster for them and produces better designs, because trade-offs between security and other qualities are discussed together.

Integration also reduces duplication of evidence. When security and architecture review the same design document in the same session, the team prepares one set of artefacts, answers questions once and receives one decision with its conditions, instead of reconciling two reviews that may contradict each other.

<a id="sec_2_4_3"></a>

### 2.4.3 Review Criteria and Checklists

**Definition.** Review criteria are the published questions and thresholds against which security designs are assessed.

**Purpose.** They make reviews predictable and let teams prepare for them.

**What it includes.** A checklist per domain, aligned with the chapters of this book and gathered in <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a>. Mandatory artefacts per tier, such as a threat model and trust boundary diagram for tier 1. Criteria for approval, conditional approval and rejection. Examples of good submissions.

**Why it is needed.** When criteria are implicit, teams learn them by failing reviews. Published criteria let champions check designs before submission, which shortens reviews and raises quality.

Checklists should be versioned and published with the standards they derive from. When a standard changes, its checklist changes in the same release, and reviewers can say which version a design was checked against. This matters later, when an incident or audit asks why a design was approved.

<a id="sec_2_4_4"></a>

### 2.4.4 Decision Records and Precedent

**Definition.** Security decision records document each significant security architecture decision: context, options, decision, rationale, consequences and review date.

**Purpose.** They preserve the reasoning behind the architecture and create precedent for future decisions.

**What it includes.** A template consistent with architecture decision records used elsewhere in the organization. Storage in the shared repository, searchable by domain and system. Links from decisions to risks, standards and exceptions. Periodic review of decisions whose context may have changed, such as decisions that depended on a product’s capabilities.

**Why it is needed.** Security architectures accumulate unexplained choices. Two years later nobody knows why a system is allowed to bypass the gateway, and nobody dares to change it. Decision records answer that question.

Precedent also speeds up reviews. When a new design resembles one already decided, the reviewer can point to the earlier record and focus on the differences. Over time, recurring decisions become candidates for a standard or a pattern, which removes them from review altogether.

<a id="sec_2_4_5"></a>

### 2.4.5 Speed and Service Levels

**Definition.** Service levels for the design authority define how quickly decisions are taken for each tier and type of request.

**Purpose.** They keep governance from becoming the slowest part of delivery.

**What it includes.** Targets, such as two working days for an exception assessment and six working days for a tier 1 design decision. An asynchronous path for decisions that follow precedent. Measures of lead time and backlog, reported monthly. Escalation when targets are missed.

**Why it is needed.** Slow governance is bypassed. A design authority that decides within days keeps teams inside the process; one that takes weeks teaches them to avoid it.

Service levels should be measured from the team’s point of view, from request to decision, including the time the request waits for a slot. Measuring only the time spent in review hides the queue, which is where most of the delay usually lies.

**Example.** The reference retailer merged its security design reviews into the weekly architecture design authority, using a combined architecture and security checklist. Security decision records went into the shared repository, and the design authority published a monthly digest of decisions. Median lead time for tier 1 security decisions fell from 4 weeks to 6 working days, matching the architecture governance targets.

> [!WARNING]
>
> ### Common Pitfall
>
> A design authority that only says no. Rejections without alternatives push teams to hide designs or to go to executives for exceptions. Every rejection should name the pattern or change that would make the design acceptable.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how security design decisions are governed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate security design authority | Strong, separate security function | Deep security focus; double reviews for teams |
> | Combined architecture and security authority | Integrated practices | One review, joint trade-offs; needs security depth in the forum |
> | Delegated decisions with sampling | Many teams, mature champions | Fast; relies on audit of samples |

<a id="sec-security-architecture-debt"></a>

## 2.5 Security Architecture Debt

Every design compromise, deferred control and accepted exception leaves something behind that will cost effort later. Security architecture debt is that accumulated cost. Like technical debt, it is not always bad; unlike most technical debt, it can turn into an incident without warning. <a href="#fig-2-5">Figure 2.5</a> shows the lifecycle of a security architecture debt item.



<a id="fig-2-5"></a>

![The lifecycle of a security architecture debt item](../../assets/diagrams/rendered/ch02-debt-lifecycle.png)

*Figure 2.5: The lifecycle of a security architecture debt item*



<a id="sec_2_5_1"></a>

### 2.5.1 What Security Architecture Debt Is

**Definition.** Security architecture debt is the gap between the current security architecture and the architecture the organization’s standards and risks require, created by past decisions to defer, weaken or omit controls.

**Purpose.** Naming it makes deferred security work visible and manageable.

**What it includes.** Debt from accepted exceptions. Debt from legacy systems that predate current standards. Debt from shortcuts taken under time pressure. Debt from changes in the threat landscape or regulation that make existing designs insufficient. Debt from acquisitions that bring different standards.

Debt arrives from different sources, and each source has its natural moment for repayment, as the table summarizes.

<a id="tbl-2-2"></a>



Table 2.2: Sources of security architecture debt and their natural repayment

| Source | Example | Natural repayment |
|:---|:---|:---|
| Accepted exceptions | A supplier integration without single sign-on | At the exception’s expiry date |
| Legacy systems | An identity store that predates current standards | Inside modernization or migration projects |
| Shortcuts under time pressure | A service account with broad rights before a peak season | Reserved team capacity in the next increments |
| Changes in threats or regulation | Encryption that no longer meets a new requirement | A planned remediation item with a date |
| Acquisitions | An acquired estate with different standards | Integration tranches, with bridging controls meanwhile |



**Why it is needed.** Unrecorded debt is discovered by attackers or auditors. Recorded debt can be prioritized, funded and paid down.

Debt is different from risk, although it creates risk. A risk register records what might happen; a debt register records the design shortcuts and legacy structures that make it more likely or more damaging. Keeping them linked but separate lets the practice plan structural work rather than chase individual findings.

<a id="sec_2_5_2"></a>

### 2.5.2 The Debt Register

**Definition.** The debt register lists each item of security architecture debt with its owner, the risk it creates, the cost to remove it and a target date.

**Purpose.** It turns debt from a vague concern into a managed list.

**What it includes.** Fields consistent with the exception register (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>): system, description, standard or principle not met, risk rating, compensating controls, owner, remediation option, cost estimate, target date. Links to the decision record that created the debt. Status and history.

**Why it is needed.** Exceptions are often granted with good intentions and a date that nobody tracks. A register with owners and dates is the minimum condition for paying debt down.

Each item needs an owner who can fund its repayment, not only an architect who found it. Items owned by the security team alone are rarely paid down, because the change usually lies in a platform or application budget. The register should therefore name the business or platform owner.

<a id="sec_2_5_3"></a>

### 2.5.3 Measuring and Prioritizing Debt

**Definition.** Measuring debt expresses its size and risk in terms that support prioritization, and prioritizing chooses which items to pay down first.

**Purpose.** It focuses remediation on the debt that creates the most risk per unit of effort.

**What it includes.** Risk ratings using the method of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>. Cost estimates. Grouping of items by root cause, such as all debt caused by one legacy identity store. Priorities set jointly with the risk owners. Trend measures: number of items, total risk, age of items past their date.

**Why it is needed.** A long list without priorities is as paralysing as no list. Grouping by root cause often shows that one structural change, such as retiring a legacy directory, removes dozens of items.

Grouping items by root cause changes the conversation. Sixty findings look like an endless list; nine root causes look like a programme. Executives fund programmes with clear outcomes more readily than lists, and the root-cause view shows which single investment removes the most items.

<a id="sec_2_5_4"></a>

### 2.5.4 Paying Down Debt

**Definition.** Paying down debt means funding and executing the changes that remove debt items, through dedicated capacity or as part of other work.

**Purpose.** It ensures that debt shrinks over time instead of only being recorded.

**What it includes.** A share of delivery capacity reserved for security and technical debt, such as the 15% enabler capacity used for technical debt. Inclusion of debt removal in modernization and migration projects, where it is cheapest. Debt items as acceptance criteria for platform changes. Celebration of removed debt in practice reports.

**Why it is needed.** Debt that is only recorded grows. The most effective moment to pay security debt is when a system is being changed anyway, such as during a cloud migration.

Repayment is easiest when it rides on change already planned. A network refresh, a platform migration or a major release of an application is the cheapest moment to remove a design weakness; the practice should therefore review the transformation roadmap each quarter and attach debt items to the initiatives that can carry them.

<a id="sec_2_5_5"></a>

### 2.5.5 Debt from Acquisitions

**Definition.** Acquisition debt is the security architecture debt that an acquired organization brings, measured against the acquirer’s standards.

**Purpose.** It makes the security cost of an acquisition visible and plans its removal in the integration roadmap.

**What it includes.** A security due diligence before signature where possible. A Day 1 assessment of the acquired estate against the acquirer’s critical standards. Bridging controls for the interim period. Debt items with dates aligned to the integration tranches. <a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a> describes the security side of mergers and acquisitions in depth.

**Why it is needed.** Acquisitions bring entire estates that were designed under other standards. Without a deliberate approach, the acquired estate becomes the weakest part of the combined organization and the preferred entry point for attackers.

Acquisition debt should be assessed before integration decisions, not after. Whether the acquired estate is connected, isolated or migrated depends partly on its security condition, and a short assessment against critical standards in the first month gives the integration programme the facts it needs to choose.

**Example.** The reference retailer’s first security debt register held 63 items, grouped into nine root causes. Three root causes — the legacy workforce directories, the flat store networks and the ERP’s local accounts — accounted for 38 items. The roadmap addressed those three first, and the register fell to 29 items after 18 months, while 11 new items were added from the acquisition and closed on the integration timeline.

> [!WARNING]
>
> ### Common Pitfall
>
> Exceptions without expiry. Exceptions are granted “until the replacement system arrives”, and the replacement is cancelled. The exception becomes permanent debt that nobody tracks. Give every exception a date and an owner, and record it as debt when it is extended.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to fund security debt reduction.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reserved capacity in every team | Product organization with stable teams | Steady paydown; competes with features |
> | Dedicated remediation programme | Large, concentrated debt (for example legacy identity) | Fast structural change; separate funding needed |
> | Paydown inside modernization projects | Major migrations planned | Cheapest per item; depends on project timelines |

<a id="sec-practice-worked-example"></a>

## 2.6 Worked Example — Standing Up the Practice After the Acquisition

**Context and constraints.** A year after the reference retailer created its first two security architect positions, it acquired a regional competitor with 40 stores and its own estate of about 46 applications, its own directory and a security team of three people, none of them architects. The integration was planned over 24 months in three tranches. The combined organization now had about 26 stream-aligned teams and a weekly architecture design authority. It also had NIS2 continuity duties (Article 21) to meet, for which the board set an impact tolerance per important business service. The two security architects were spending more than 80% of their time on reviews; review lead time had risen to 3 weeks, and two integration projects had gone ahead without any security review.

**Alternatives considered.** Three options for scaling the practice were compared.

<a id="tbl-2-3"></a>



Table 2.3: Options considered for scaling the security architecture practice

| Option | Description | Main drawback |
|:---|:---|:---|
| Hire more central reviewers | Add three security architects to the central team | Expensive and slow to hire; keeps the review bottleneck model |
| Outsource reviews to a consultancy | Contract reviews per initiative | Loses knowledge of the estate; inconsistent decisions |
| Federate with domain architects and champions | One chief and three domain security architects, champions in every team, paved roads | Takes a year to mature; relies on champions’ quality |



**Outcome.** The retailer chose federation. It appointed one of the two architects as chief security architect, hired two domain security architects and trained one of the acquired company’s security staff as the third, for stores and operational technology. It nominated 22 security champions, gave them 10% of their time and a six-week training programme, and published four reference architectures for the most common initiative types. Security reviews merged into the architecture design authority with a combined checklist. The acquired estate was assessed against 18 critical standards in the first 30 days; 11 gaps became debt items with dates aligned to the integration tranches, and three received bridging controls on Day 1.

**Costs and measures.** The change added three positions and about 3,700 hours a year of champion time. After 12 months, median security review lead time was 6 working days, 64% of design questions were answered by champions, the share of tier 1 and 2 designs reviewed before implementation rose from 52% to 88%, and delivery teams rated the practice 3.9 out of 5, up from <a href="#sec-practice-worked-example">2.6</a>. No integration project went ahead without review in the second year.

**Failure scenario.** In the first months, champions in four teams approved designs that departed from the paved roads without escalating, because the checklist did not make the departure obvious. One of them exposed an internal API to the internet without the gateway. It was found in a configuration scan two weeks later. The practice changed the checklist so that each departure from a reference architecture had to be named explicitly, added a monthly sample review of champion approvals and paired new champions with experienced ones for their first three months.

> [!NOTE]
>
> ### Review Checklist — The Security Architecture Practice
>
> - □ The practice has a written mandate with explicit decision rights and a yearly review.
> - □ A service catalogue with lead times and self-service options is published.
> - □ Roles are federated in line with the organization’s architecture operating model.
> - □ Security champions have time, training, a community and recognition.
> - □ Initiatives are tiered by security risk, and engagement starts in discovery for higher tiers.
> - □ Security decisions are taken in one design authority with published criteria and service levels.
> - □ Security architecture debt is recorded, prioritized by root cause and paid down with reserved capacity.

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- A practice without a mandate negotiates its authority in every project; a charter sets what it decides, advises on and is informed about, and a service catalogue tells teams what to ask for.
- A small central team cannot design security for hundreds of systems, so mature practices federate across a central core, domain security architects and security champions.
- Early, proportionate and self-service engagement changes designs at low cost; late, uniform and manual engagement finds problems when they are expensive to fix.
- A security design authority handles standards, deviations, high-risk designs and residual risks that business owners must accept, and it must decide at a known speed.
- Design compromises, deferred controls and exceptions accumulate as security architecture debt, which needs a register, a priority and a way to fund its paydown.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  What should a security architecture charter state, and how does a service catalogue change how delivery teams use the practice (<a href="#sec-security-practice-mandate">Section 2.1</a>)?
2.  How do a central team, domain architects with champions and embedded architects differ as federation models (<a href="#sec-security-practice-roles">Section 2.2</a>)?
3.  Why does risk tiering of initiatives matter for choosing the engagement model of a mid-risk initiative (<a href="#sec-security-practice-engagement">Section 2.3</a>)?
4.  When is a separate security design authority preferable to a combined architecture and security authority (<a href="#sec-security-design-authority">Section 2.4</a>)?
5.  In the retailer’s practice after the acquisition, why did champions approve departures from paved roads without escalating, and which three changes followed (<a href="#sec-practice-worked-example">Section 2.6</a>)?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- Ahlemann, F., Stettiner, E., Messerschmidt, M. and Legner, C. (eds.). *Strategic Enterprise Architecture Management*. Springer, 2012.
- Hohpe, G. *The Software Architect Elevator*. O’Reilly Media, 2020.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025.
- European Union Agency for Cybersecurity. *European Cybersecurity Skills Framework (ECSF)*. ENISA,
  2022. 
- Ross, R., Winstead, M. and McEvilley, M. *Engineering Trustworthy Secure Systems*. NIST Special Publication 800-160 Volume 1 Revision 1, 2022.

<!-- /library -->

---

← [1. Security Architecture Foundations](ch01-security-architecture-foundations.md) · [Contents](../../README.md) · [3. Security Frameworks and Reference Architectures](ch03-security-frameworks-and-reference-architectures.md) →
