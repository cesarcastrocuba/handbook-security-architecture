← [22. Security Governance, Compliance and Regulation](ch22-security-governance-compliance-and-regulation.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-measuring-evolving"></a>

# 23. Measuring and Evolving Security Architecture

Security architecture is never finished. Threats change, the business changes, technology changes and regulation changes, often faster than any target state can be reached. A practice that cannot show whether it is making the organization safer will lose funding and attention, and one that cannot adapt its plans will build yesterday’s defences. This chapter closes the book by covering how security architecture is measured and how it evolves: the metrics and risk indicators that show progress, the maturity assessments that show capability, the roadmaps and investment cases that turn priorities into funded work, the modernization of legacy security that every established organization carries, and the emerging directions that today’s designs should anticipate. The *Enterprise Architecture Handbook* covers measuring enterprise architecture in [Chapter 21](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea); the *Software Architecture Handbook* covers evolving architecture and technical debt in [Chapter 23](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-evolving-architecture). This chapter applies those ideas to security and connects them to the practice, frameworks and risk methods of Part I.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The security team reports activity but cannot show whether risk is falling.
> - Maturity assessments produce scores that nobody uses to make decisions.
> - Security investment is requested project by project, with no roadmap linking it to risk.
> - Legacy security tools and patterns persist alongside newer ones, and nobody owns their retirement.
> - Leaders ask how emerging technologies and threats will change the security architecture.

> [!TIP]
>
> ### Key Takeaway
>
> Measure outcomes and risk, not effort, with a few well-defined indicators linked to scenarios and appetite; use maturity assessments to find gaps, not to chase scores; build roadmaps from risk reduction per euro, track them by the indicators they should move, and review them yearly; retire legacy security deliberately; and keep the architecture adaptable so that new threats and technologies change plans, not foundations.

<a id="sec-security-metrics"></a>

## 23.1 Metrics, KPIs and Risk Indicators

Measurement turns security architecture from a set of opinions into a managed discipline. The challenge is choosing measures that reflect real risk, can be collected reliably and drive the right behaviour. <a href="#fig-23-1">Figure 23.1</a> shows operational metrics, KPIs and board KRIs.



<a id="fig-23-1"></a>

![Operational metrics, KPIs and board KRIs](../../assets/diagrams/rendered/ch23-metrics-pyramid.png)

*Figure 23.1: Operational metrics, KPIs and board KRIs*



<a id="sec_23_1_1"></a>

### 23.1.1 Types of Security Measures

**Definition.** Security measures are quantified observations about security; they include implementation measures, effectiveness measures, efficiency measures and impact measures.

**Purpose.** Distinguishing types helps the practice choose measures that answer the questions its audiences ask.

**What it includes.** Implementation measures, such as coverage of a control across the estate. Effectiveness measures, such as the share of simulated attacks a control stopped. Efficiency measures, such as review lead time or cost per assessment. Impact measures, such as losses from incidents or estimated exposure in risk scenarios. Leading indicators that predict risk and lagging indicators that record it. Guidance in NIST SP 800-55 and <span data-source="iso-iec-27004">ISO/IEC 27004</span>.

The four kinds of measure answer different questions, and a balanced set uses all of them, as the table shows.

<a id="tbl-23-1"></a>



Table 23.1: Kinds of security measure and the question each answers

| Kind | Question | Example |
|:---|:---|:---|
| Implementation | Is the control in place everywhere it should be? | Share of servers reporting to endpoint detection |
| Effectiveness | Does the control work? | Share of simulated attacks stopped |
| Efficiency | What does the control cost in time and money? | Review lead time, cost per assessment |
| Impact | What happened, or could happen, to the business? | Losses from incidents, estimated scenario exposure |



**Why it is needed.** Most security reporting relies on implementation measures, which show that controls exist but not that they work or reduce risk.

A balanced set combines types. Coverage of phishing-resistant authentication is an implementation measure; the share of account takeover attempts that succeed is an effectiveness measure; the number of incidents caused by stolen credentials is an impact measure. Together they show whether the investment is working, which none shows alone.

<a id="sec_23_1_2"></a>

### 23.1.2 Key Risk Indicators

**Definition.** Key risk indicators (KRIs) are measures that track the likelihood or impact of top risk scenarios and signal when risk moves towards or beyond appetite.

**Purpose.** They connect measurement to the risk analysis of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> and to the board’s appetite.

**What it includes.** Indicators linked to specific scenarios, such as identities with paths to domain administration for ransomware, critical vulnerabilities beyond service levels on internet-facing systems for intrusion, or measured recovery time for destructive attacks. Thresholds aligned with tolerances. Owners responsible for each indicator. Collection automated from inventories, monitoring and tests. Trends over time. Review when scenarios or architecture change.

**Why it is needed.** Without KRIs, the board’s appetite is a statement nobody can check. With them, management can show where risk stands and act when it drifts.

The best KRIs measure factors in the risk model directly. If the FAIR analysis of store ransomware depends on the number of administrative paths, the share of supplier access through the gateway and the restore time, those three indicators tell the board whether the modelled risk is still accurate. When an indicator moves, the model can be updated and the exposure re-estimated.

<a id="sec_23_1_3"></a>

### 23.1.3 Designing Good Measures

**Definition.** Measure design defines each measure precisely: what is counted, the population, the data source, the frequency, the target and the owner.

**Purpose.** It makes measures reproducible, comparable over time and resistant to misunderstanding.

**What it includes.** A definition sheet per measure. A population tied to the inventory, so coverage is measured against everything that should be covered, not only what is known to the tool. Automated collection where possible. Targets and thresholds with rationale. Known limitations. Review of each measure’s usefulness yearly, retiring those that no longer inform decisions.

**Why it is needed.** Poorly defined measures change meaning between reports, cannot be reproduced and invite disputes about the numbers instead of the risk.

Population is the most common flaw, as the governance failure in <a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a> showed. “Endpoint detection coverage is 99%” means little if the denominator is the set of devices the endpoint tool already knows. Measuring against the asset inventory, and reporting the size of the unknown, gives an honest figure.

<a id="sec_23_1_4"></a>

### 23.1.4 Avoiding Gaming and Perverse Incentives

**Definition.** Gaming is behaviour that improves a measure without improving what it represents; perverse incentives are measures that reward harmful behaviour.

**Purpose.** Anticipating gaming keeps measurement from undermining the goals it serves.

**What it includes.** Pairs of measures that balance each other, such as vulnerability closure time with reopened vulnerabilities. Focus on outcomes rather than outputs. Independent verification of key measures, such as internal audit review of test populations. Avoiding targets on measures used for diagnosis. Attention to behaviours that measures encourage, such as closing findings as “accepted” to meet a closure target. Lessons from enterprise measurement on the same problem.

**Why it is needed.** Any measure tied to targets and rewards will be optimized. If it can be improved without reducing risk, it will be.

The enterprise architecture function’s experience is instructive: when application counts became a target, two domains merged repository entries instead of retiring systems, and the measure was changed to “switched off with infrastructure removed”. Security measures face the same pressure. Defining measures by the outcome — a path removed, a key destroyed, a system switched off — rather than the administrative action makes gaming harder.

<a id="sec_23_1_5"></a>

### 23.1.5 Measuring the Practice Itself

**Definition.** Practice measures assess how well the security architecture practice serves the organization, through its speed, coverage, quality and influence.

**Purpose.** They show whether the practice is an enabler or a bottleneck and guide its improvement.

**What it includes.** Review lead time and share of designs reviewed before implementation (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Adoption of patterns and paved roads. Exceptions per standard. Findings from incidents that trace to architecture gaps. Satisfaction of teams that use the practice. Champion network activity. Cost of the practice relative to the estate it covers.

**Why it is needed.** A practice that measures only the organization’s security cannot show its own contribution or detect its own problems.

Adoption measures are the strongest evidence of value. When most new services start from templates that embed security controls, and most designs reuse approved patterns, the practice is scaling its influence through platforms rather than reviews. The reference retailer’s practice tracked the share of services built on service templates alongside review lead time.

**Example.** The reference retailer defined eight key risk indicators for the board scorecard (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>): identities with paths to domain administration; critical vulnerabilities beyond service levels on internet-facing systems; phishing-resistant sign-in share; supplier access through the gateway; immutable backup coverage of minimum viable company data; measured recovery time for the minimum viable company; open high risks without a decision; and control coverage by automated tests. Each had a definition sheet, a population tied to the inventory and an owner. Practice measures — review lead time, reviewed-before-implementation share, template adoption and team satisfaction — were reported to the design authority.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring what is easy. The dashboard shows emails blocked, scans run and training completed, because the tools report them, while the factors that drive top risk scenarios go unmeasured. Start from the risk scenarios, identify the factors that matter, and build the data needed to measure them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary basis for security measures.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Control implementation and coverage | Early programmes building basic capability | Easy to collect; shows existence, not effectiveness |
> | Key risk indicators tied to scenarios | Risk analysis in place and appetite defined | Links measurement to decisions; requires reliable data on risk factors |
> | Quantified exposure and losses | Mature risk practice and large investment decisions | Business language; estimates need calibration and explanation |

<a id="sec-maturity-assessment"></a>

## 23.2 Maturity Assessment

Maturity assessments describe how capable the organization is at security activities, from ad hoc to optimized. Used well, they find gaps and guide investment; used badly, they become scores to chase. <a href="#fig-23-2">Figure 23.2</a> shows the maturity assessment cycle.



<a id="fig-23-2"></a>

![The maturity assessment cycle](../../assets/diagrams/rendered/ch23-maturity.png)

*Figure 23.2: The maturity assessment cycle*



<a id="sec_23_2_1"></a>

### 23.2.1 Purposes of Maturity Assessment

**Definition.** A maturity assessment evaluates the organization’s security capabilities against a model of increasing capability levels.

**Purpose.** It identifies where capabilities fall short of what the organization’s risks require and tracks improvement over time.

**What it includes.** Assessment against a model such as the <span data-source="nist-csf-2">NIST Cybersecurity Framework 2.0</span> tiers, a capability maturity model or sector-specific models. Scope by function, service or domain. Evidence-based scoring rather than self-declaration. Target levels set by risk, not by aspiration. Gaps prioritized for the roadmap. Reassessment at intervals.

**Why it is needed.** Risk measures show exposure; maturity shows the capability to manage it. Both are needed to plan.

Targets should differ by area. The reference retailer set CSF Tier 3 as its default target and Tier 4 only for governance and detection in store payments and online ordering (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>). Aiming for the highest level everywhere wastes money on capabilities whose marginal value is small.

<a id="sec_23_2_2"></a>

### 23.2.2 CSF 2.0 Profiles and Tiers

**Definition.** <span data-source="nist-csf-2">NIST CSF 2.0</span> profiles describe current and target outcomes across the framework’s functions and categories; tiers characterize the rigour of cybersecurity risk governance and management, from partial to adaptive.

**Purpose.** They provide a widely understood structure for describing current state, target state and gaps.

**What it includes.** The six functions of CSF 2.0 — govern, identify, protect, detect, respond and recover — and their categories and subcategories. Current and target profiles per important service or organizational scope. Tiers from partial and risk-informed to repeatable and adaptive. Gap analysis between profiles. Use in board reporting and supervisory dialogue.

The four CSF tiers describe how rigorous and adaptive risk management is, as the table summarizes.

<a id="tbl-23-2"></a>



Table 23.2: The four CSF 2.0 Tiers

| Tier | Name | Characteristics |
|:---|:---|:---|
| 1 | Partial | Ad hoc, reactive practices with limited awareness of risk |
| 2 | Risk Informed | Practices approved by management but not applied consistently across the organization |
| 3 | Repeatable | Practices approved as policy, applied consistently and updated as needs change |
| 4 | Adaptive | Practices adjusted continuously from lessons learned and predictive indicators |



**Why it is needed.** A common framework makes assessments comparable over time and understandable to boards, auditors and peers.

Profiles per important service are more useful than one organization-wide profile. Store payments and online ordering face different threats and need different capabilities; averaging them hides the gaps that matter. The reference retailer’s profiles showed 31 subcategories below target at the start and 12 after a year (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>), each traceable to roadmap initiatives.

<a id="sec_23_2_3"></a>

### 23.2.3 Evidence-Based Assessment

**Definition.** Evidence-based assessment scores capabilities on demonstrated practice — documents, tool data, test results and interviews — rather than on self-assessment alone.

**Purpose.** It produces maturity scores that reflect reality and resist optimism.

**What it includes.** Defined criteria per level, with the evidence that demonstrates each. Use of continuous control monitoring results (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>). Sampling of designs, incidents and exceptions. Interviews with practitioners, not only managers. Independent assessors for some cycles. Disagreements recorded and resolved.

**Why it is needed.** Self-assessed maturity tends to rise faster than capability. Scores without evidence lose credibility with boards and supervisors.

The evidence store built for compliance serves maturity assessment too. When a capability claims repeatable practice, the assessor can look at how often the practice ran, how many systems it covered and how failures were handled. Automated evidence reduces the effort of assessment and increases its honesty.

<a id="sec_23_2_4"></a>

### 23.2.4 Using Maturity Without Chasing Scores

**Definition.** Using maturity well means treating scores as inputs to decisions about risk and investment, not as goals in themselves.

**Purpose.** It keeps maturity work focused on capabilities that reduce risk.

**What it includes.** Linking each maturity gap to the risks it affects. Prioritizing gaps by risk reduction, not by distance from target. Avoiding targets on overall scores. Reporting maturity alongside risk indicators, so improvements in capability can be checked against changes in exposure. Accepting lower maturity where risk is low.

**Why it is needed.** Organizations that chase maturity scores invest in documentation and process that move the score but not the risk.

The test for every maturity improvement is whether it changes a risk indicator or a recovery capability. If a higher score in asset management does not improve the completeness of the inventory that other controls depend on, the improvement is cosmetic. Pairing maturity with KRIs makes this visible.

<a id="sec_23_2_5"></a>

### 23.2.5 Benchmarking

**Definition.** Benchmarking compares the organization’s security capabilities, spending or outcomes with peers or industry data.

**Purpose.** It provides external context for targets and investment levels.

**What it includes.** Industry surveys of security spending and staffing. Sector information sharing groups. Maturity comparisons through assessors who work across organizations. Comparisons of incident rates and recovery times where data exists. Awareness of differences in scope, definitions and risk that limit comparability.

**Why it is needed.** Boards ask whether the organization spends enough and compares well with peers. Benchmarks offer a partial answer.

Benchmarks are context, not targets. A retailer that spends less than the industry average on security may be efficient or exposed; one that spends more may be thorough or wasteful. Investment should be justified by risk reduction (<a href="#sec-security-roadmaps">23.3</a>), with benchmarks used to check that conclusions are plausible.

**Example.** The reference retailer assessed itself against <span data-source="nist-csf-2">CSF 2.0</span> with profiles for each important service and a shared profile, using evidence from continuous control monitoring and an independent assessor every second year. Targets were Tier 3 by default and Tier 4 for governance and detection in store payments and online ordering. Each gap was linked to risk scenarios and roadmap initiatives, and maturity was reported to the board risk committee alongside the eight key risk indicators. A sector information sharing group provided informal benchmarks on recovery times and staffing.

> [!WARNING]
>
> ### Common Pitfall
>
> Maturity as the goal. The security programme commits to “reach level 4 across all domains”, investment goes into documenting processes to pass the assessment, and risk indicators do not move. Set targets by risk, link each gap to scenarios, and check improvements against risk indicators.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how maturity is assessed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal self-assessment | Frequent checks; early maturity | Cheap and fast; optimistic and inconsistent |
> | Evidence-based internal assessment | Monitoring and evidence store in place | Credible and repeatable; needs criteria and assessor skills |
> | Independent external assessment | Board or supervisor assurance; periodic calibration | Objective and comparable; cost and limited depth per area |

<a id="sec-security-roadmaps"></a>

## 23.3 Security Roadmaps and Investment

A security roadmap turns priorities into a sequence of funded initiatives. It must connect to the enterprise roadmap, compete for investment on business terms and adapt as threats and the business change. <a href="#fig-23-3">Figure 23.3</a> shows the path from target state to a funded, reviewed security roadmap.



<a id="fig-23-3"></a>

![From target state to a funded, reviewed security roadmap](../../assets/diagrams/rendered/ch23-roadmap-investment.png)

*Figure 23.3: From target state to a funded, reviewed security roadmap*



<a id="sec_23_3_1"></a>

### 23.3.1 Building a Security Roadmap

**Definition.** A security roadmap is a time-sequenced plan of initiatives that move security architecture from its current state towards its target, with dependencies, owners and expected outcomes.

**Purpose.** It makes security investment coherent, visible and aligned with the business.

**What it includes.** Current and target states from risk analysis, maturity profiles and architecture debt (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Initiatives grouped by theme, such as identity, data, resilience or operational technology. Dependencies between initiatives and with enterprise programmes. Horizons, such as one, two and three years. Expected outcomes expressed as changes in risk indicators. Owners and funding sources. Review cycles.

**Why it is needed.** Without a roadmap, security work is a sequence of reactions to incidents, audits and vendor pitches.

Security roadmaps should be part of the enterprise roadmap, not a separate document. The reference retailer’s identity consolidation sat on the critical path of acquisition integration (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>), and its data centre exit determined when legacy security tools could retire. Aligning the two roadmaps avoids security initiatives that conflict with, or arrive too late for, the programmes they support.

<a id="sec_23_3_2"></a>

### 23.3.2 Prioritizing by Risk Reduction

**Definition.** Prioritizing by risk reduction ranks initiatives by the reduction in exposure they deliver relative to their cost.

**Purpose.** It directs limited investment to where it does the most good.

**What it includes.** Estimates of risk reduction per initiative from quantified scenarios (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>) or structured judgement. Cost estimates, including running costs. Ratios of risk reduction to cost. Consideration of mandatory items, such as regulatory deadlines, which are prioritized separately. Dependencies that force sequencing. Sensitivity analysis on key assumptions.

**Why it is needed.** Initiatives compete for the same budget. Ranking them by risk reduction per euro gives a defensible basis for choices.

Precision is not the point. Ranges and rough estimates are enough to separate initiatives that reduce exposure by millions from those that reduce it by thousands. The discussion that produces the estimates — which scenarios an initiative affects and how — often matters more than the numbers, because it forces proposers to explain the link between their initiative and the organization’s risks.

<a id="sec_23_3_3"></a>

### 23.3.3 Making the Investment Case

**Definition.** A security investment case presents an initiative’s cost, risk reduction, other benefits and alternatives in the format the organization uses for investment decisions.

**Purpose.** It lets security initiatives compete fairly with other uses of capital.

**What it includes.** The problem in business terms, linked to scenarios and services. Options considered, including doing nothing. Costs over the initiative’s life. Risk reduction, with ranges. Other benefits, such as lower audit effort, reduced insurance premiums, faster delivery or tool consolidation. Risks and dependencies. Measures that will show success. A one-page architecture section, as the enterprise business case template requires.

**Why it is needed.** Security cases that rely on fear or compliance alone struggle against business cases with clear returns.

Non-risk benefits often tip decisions. The reference retailer’s payment segmentation programme reduced <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment effort by about a third (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>), and its evidence model cut preparation time by more than half (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>). Including such benefits, honestly estimated, shows that security investment can also reduce cost.

<a id="sec_23_3_4"></a>

### 23.3.4 Funding Models

**Definition.** Security funding models define how security work is paid for: central security budgets, product and platform budgets, project funding or a combination.

**Purpose.** They determine who decides on security investment and how sustainable it is.

**What it includes.** Central budgets for shared security services and the practice. Security work funded within product and platform budgets as part of their roadmaps. Project funding for large, time-bound programmes, such as an acquisition integration or a post-quantum migration. Capacity reserved for security and debt in value stream budgets, such as the enterprise’s 15% enabler capacity. Charging or showback for shared services.

**Why it is needed.** Security funded only centrally becomes a separate activity that products ignore; security funded only by products loses shared services.

The most durable model embeds security in product and platform funding, with central budgets for shared services and the practice. When a platform team’s roadmap includes its own security improvements, funded from its budget, security becomes part of what the platform is, not an external demand. Central funding remains essential for capabilities that no single product would fund, such as the cyber recovery vault.

<a id="sec_23_3_5"></a>

### 23.3.5 Reviewing and Adapting the Roadmap

**Definition.** Roadmap review assesses progress, outcomes and changing conditions at regular intervals, and adapts the plan.

**Purpose.** It keeps the roadmap relevant as threats, business and technology change.

**What it includes.** Quarterly progress reviews and yearly re-planning. Tracking of outcomes through risk indicators, not only milestones. Triggers for unplanned review, such as major incidents, acquisitions or new regulation. Retirement of initiatives that no longer make sense. Communication of changes to stakeholders. Lessons from completed initiatives.

**Why it is needed.** A three-year plan written once will be wrong within a year. Without review, the organization executes an outdated plan.

Tracking outcomes rather than milestones is the essential discipline. An initiative that delivers every milestone but does not move its risk indicator has failed, however green its status report. The worked example in this chapter shows how that distinction changed the reference retailer’s roadmap.

**Example.** The reference retailer’s security roadmap was a section of the enterprise roadmap, reviewed by the enterprise architecture board each quarter and re-planned yearly. Initiatives were ranked by estimated risk reduction per euro, with regulatory deadlines handled separately. Investment cases used the enterprise template, including non-risk benefits. Shared security services and the practice were centrally funded; security improvements to platforms and products came from their own budgets, using the 15% enabler capacity of value stream budgets.

> [!WARNING]
>
> ### Common Pitfall
>
> A roadmap of products. The security roadmap lists tools to buy each year, driven by vendor cycles and analyst reports, with no link to risk scenarios or enterprise programmes. Build the roadmap from risks and capabilities, choose products last, and align initiatives with the enterprise roadmap.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how security initiatives are funded.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central security budget | Shared services and early programmes | Clear control; security seen as separate from products |
> | Embedded in product and platform budgets | Mature product operating model | Security part of each product; shared services need separate funding |
> | Project funding for programmes | Large, time-bound changes such as migrations | Focused resources; risk of gaps when projects end |

<a id="sec-modernizing-legacy-security"></a>

## 23.4 Modernizing Legacy Security

Every established organization carries legacy security: tools bought for threats that have changed, patterns designed for networks that no longer exist, and controls duplicated after acquisitions. Modernizing them is as important as adding new capabilities. <a href="#fig-23-4">Figure 23.4</a> shows consolidating legacy security tools.



<a id="fig-23-4"></a>

![Consolidating legacy security tools](../../assets/diagrams/rendered/ch23-legacy-modernization.png)

*Figure 23.4: Consolidating legacy security tools*



<a id="sec_23_4_1"></a>

### 23.4.1 Security Debt

**Definition.** Security debt is the accumulated gap between the current security architecture and what the organization’s risks and standards require, arising from past decisions, deferred work and changed conditions.

**Purpose.** Naming and managing it makes the cost of legacy security visible and plannable.

**What it includes.** An architecture debt register for security, with items, root causes and estimated risk (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Categories such as legacy identity stores, flat networks, unsupported systems, manual processes and duplicated tools. Links to exceptions, which often signal debt (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>). Prioritization by risk and dependency. Capacity reserved for reducing debt. Reporting of debt trends.

**Why it is needed.** Debt that is not recorded is not managed. It accumulates until an incident or audit forces expensive, rushed remediation.

Root causes matter more than items. The reference retailer found that 38 of its 63 debt items traced to three root causes: legacy directories, flat store networks and local ERP accounts (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Addressing those causes closed many items at once, which is more efficient than working through the list one item at a time.

<a id="sec_23_4_2"></a>

### 23.4.2 Tool Rationalization

**Definition.** Tool rationalization reduces the number of overlapping security products to a coherent set mapped to shared security services.

**Purpose.** It cuts cost and complexity and closes the gaps that arise between overlapping tools.

**What it includes.** An inventory of security products mapped to the shared security services of <a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>. Identification of overlaps, gaps and unused capabilities. Criteria for consolidation, such as integration, coverage, cost and skills. Migration plans with parallel running where needed. Retirement with removal of agents, integrations and data. Governance to prevent re-accumulation.

**Why it is needed.** Organizations accumulate security tools through incidents, acquisitions and vendor pressure. Each adds cost, alerts and integration work, and overlaps hide gaps.

Rationalization should follow services, not vendors. The question is which products deliver each shared service — identity, endpoint protection, data discovery, detection — and whether each service has one coherent implementation. The reference retailer started with 27 security products and no services catalogue (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>); mapping them to services revealed four services covered by two or three overlapping products and two with no owner at all.

<a id="sec_23_4_3"></a>

### 23.4.3 Migrating from Perimeter to Zero Trust Patterns

**Definition.** Migration from perimeter to zero trust patterns replaces network-location-based trust with identity-, device- and context-based access decisions, step by step.

**Purpose.** It retires legacy perimeter controls without leaving gaps during the transition.

**What it includes.** Inventory of applications and access paths still relying on network location. Migration of user access from VPN to identity-aware proxies (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Migration of supplier access to the zero trust gateway (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Segmentation that replaces flat internal trust (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Retirement of VPN concentrators and broad firewall rules once usage reaches zero. Measures of remaining perimeter dependence.

**Why it is needed.** Perimeter controls remain in place long after zero trust patterns are introduced, doubling cost and leaving old paths open.

The last step, switching off the old path, is the one most often skipped. The reference retailer turned off its office VPN after 14 months, once all 64 applications had moved behind the identity-aware proxy (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Without that step, the VPN would have remained a route around the new controls.

<a id="sec_23_4_4"></a>

### 23.4.4 Retiring Legacy Identity and Cryptography

**Definition.** Retiring legacy identity and cryptography removes outdated directories, protocols, credentials and algorithms that newer architecture has replaced.

**Purpose.** It closes the paths that attackers use to bypass modern controls.

**What it includes.** Retirement of acquired and legacy directories after migration (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Disabling of legacy authentication protocols. Removal of long-lived keys and static secrets (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Retirement of deprecated algorithms and protocol versions (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>). Tracking of remaining legacy use through monitoring. Exceptions with end dates for systems that cannot yet migrate.

**Why it is needed.** Legacy protocols and credentials are among the most exploited weaknesses, and they remain usable as long as they are enabled anywhere.

Monitoring shows when retirement is safe. Logging which systems still use a legacy protocol or directory, and contacting their owners, turns retirement from a risky switch-off into a managed migration. When usage reaches zero, or only known exceptions remain, the protocol can be disabled with confidence.

<a id="sec_23_4_5"></a>

### 23.4.5 Managing the Transition

**Definition.** Managing the transition coordinates the coexistence of old and new security architecture during modernization, so that both protect the organization until the old can be removed.

**Purpose.** It avoids gaps and duplicated cost during long transitions.

**What it includes.** Transition architectures that describe intermediate states and their controls. Bridging controls for the gaps between old and new (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>). Clear criteria for retiring each legacy element. Owners for retirement, not only for new capabilities. Tracking of dual-running costs. Communication to teams about what changes and when.

**Why it is needed.** Modernization takes years. Without transition management, organizations pay for both old and new, and gaps appear where neither applies.

Retirement should have an owner and a date from the start. A new capability funded without a plan to retire what it replaces will coexist with it indefinitely. Including retirement in the investment case, with the savings it brings, makes it part of the initiative’s success criteria.

**Example.** The reference retailer’s security debt register fell from 63 items to 29 in 18 months (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Its 27 security products were mapped to the 8 shared services, and a consolidation plan reduced them to 16 over three years, with savings of about 1.1 million euros a year once complete. The office VPN was switched off after 14 months, the acquired directory in month 23 of the integration and legacy authentication protocols in the remaining data centre by the end of the second year. Each new capability’s investment case named what it would retire.

> [!WARNING]
>
> ### Common Pitfall
>
> Adding without removing. A new zero trust proxy, secrets manager or detection platform is introduced, and the old VPN, password vault and log tool keep running for years. Name the legacy elements each initiative will retire, track usage to zero, and switch them off.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to retire a legacy security control.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hard cut-over on a date | Usage is known and small; replacement proven | Quick savings; risk of disruption for missed users |
> | Gradual migration with usage monitoring | Usage widespread or uncertain | Safe and evidence-based; dual-running cost and time |
> | Keep for exceptions behind compensating controls | A few systems cannot migrate soon | Most risk removed; residual legacy to manage and fund |

<a id="sec-emerging-directions"></a>

## 23.5 Emerging Directions

Security architecture must anticipate change. The directions below are already visible in standards, products and attacks; designs made today should leave room for them.

<a id="sec_23_5_1"></a>

### 23.5.1 AI on Both Sides

**Definition.** AI on both sides refers to the growing use of AI by attackers and defenders, changing the speed, scale and nature of attacks and defences.

**Purpose.** Anticipating it helps the architecture remain effective as attacks become faster and more automated.

**What it includes.** Attackers using AI for phishing, reconnaissance, vulnerability discovery and exploit development. Defenders using AI for detection, triage, code review and design assistance (<a href="ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">Chapter 20</a>). Agents acting with delegated authority across systems (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Shorter time between vulnerability disclosure and exploitation. Pressure on human-speed processes, such as manual patch approval.

**Why it is needed.** If attacks speed up and defences do not, the gap widens. Architecture must reduce reliance on human speed where it can.

The most robust responses do not depend on out-thinking attackers’ AI. Phishing-resistant authentication defeats fluent phishing; immutable backups defeat faster encryption; least privilege limits what automated exploitation reaches. Architecture that removes classes of attack ages better than detection tuned to today’s techniques.

<a id="sec_23_5_2"></a>

### 23.5.2 Post-Quantum Transition

**Definition.** The post-quantum transition is the multi-year replacement of quantum-vulnerable public-key cryptography with post-quantum algorithms (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>).

**Purpose.** It remains one of the largest planned changes to the security architecture over the next decade.

**What it includes.** Deprecation of quantum-vulnerable algorithms after 2030 and their disallowance after 2035 under NIST IR 8547. The European roadmap’s milestones. Hybrid deployments as the transitional pattern. Long-lived devices and roots of trust as the hardest cases. Cryptographic agility as the enabling capability.

**Why it is needed.** The transition will touch almost every system, and systems bought or built now will still be in service when the deadlines arrive.

The architectural lesson extends beyond quantum. Cryptographic agility, inventory and updatable trust anchors prepare the organization for any future cryptographic break, not just this one. Treating the transition as an opportunity to build those capabilities gives lasting value.

<a id="sec_23_5_3"></a>

### 23.5.3 Identity-Centric and Continuous Verification

**Definition.** Identity-centric and continuous verification is the trend towards access decisions made continuously from identity, device, behaviour and context, across people, workloads and agents.

**Purpose.** It extends zero trust from sign-in to the whole session and from people to every actor.

**What it includes.** Continuous access evaluation and shared signals between identity providers and applications. Device-bound credentials and sessions. Workload and agent identities with fine-grained delegation (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Verifiable credentials and digital identity wallets, such as those under the European digital identity framework, for customers and suppliers. Policy decisions informed by risk signals in real time.

**Why it is needed.** Session theft and token replay bypass strong authentication at sign-in. Continuous verification narrows that window.

Standards for shared signals and continuous access evaluation are maturing, and products increasingly support them. Architectures that centralize policy decisions (Chapter 10) and propagate revocation quickly are well placed to adopt them; those with long-lived sessions and scattered authorization will find it harder.

<a id="sec_23_5_4"></a>

### 23.5.4 Regulation and Sovereignty

**Definition.** Regulation and sovereignty trends are the increasing legal requirements for cybersecurity, product security, AI and data location, and the growing emphasis on control over technology providers.

**Purpose.** Anticipating them reduces the cost of compliance and the risk of being forced into rushed changes.

**What it includes.** The CRA’s product security obligations and its effect on suppliers. <span data-source="eu-directive-2022-2555">NIS2</span> supervision maturing across member states. <span data-source="eu-regulation-2024-1689">AI Act</span> obligations phasing in. Data transfer and sovereignty debates affecting cloud and SaaS choices (<a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a>). Sector-specific rules extending to adjacent industries. Simplification efforts that adjust dates and scopes.

**Why it is needed.** Regulation now shapes architecture choices as much as threats do. Organizations that design for it early adapt more cheaply.

Adaptable architecture is the best preparation. Controls expressed as data, evidence collected automatically, data location enforced by policy and keys under the organization’s control make it easier to meet new requirements as they arrive, whatever their exact form.

<a id="sec_23_5_5"></a>

### 23.5.5 Security as a Property of Platforms

**Definition.** Security as a property of platforms is the trend for security controls to be built into the platforms teams use — cloud landing zones, developer platforms, data platforms, AI platforms — rather than added by separate tools and reviews.

**Purpose.** It scales security with the organization by making secure choices the default.

**What it includes.** Paved roads that embed controls (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). Component definitions that declare the controls platforms provide (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>). Platform teams accountable for security outcomes. Security architects working as platform designers and enablers. Fewer manual reviews, more automated guardrails. Measurement of adoption.

**Why it is needed.** Security teams cannot review every change in organizations that deploy many times a day. Platforms let a small team influence everything built on them.

This is the direction the whole book has pointed towards. A security architecture practice that designs platforms, patterns and guardrails, measures their adoption and effectiveness, and reserves human review for the unusual, scales in a way that one built on reviews and tools cannot. [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-paved-roads) develops this idea for the delivery pipeline, and [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch13-automation-orchestration.md#sec-orchestration-architecture) for operations.

**Example.** The reference retailer’s practice reviewed emerging directions yearly with the enterprise architecture board, recording each as a watch item, a design principle or a roadmap initiative. Post-quantum migration and AI security became roadmap initiatives; continuous access evaluation and digital identity wallets became watch items with design principles, such as centralized policy decisions and short sessions, that would ease adoption. The CRA and <span data-source="eu-regulation-2024-1689">AI Act</span> were tracked through the control framework. Platform adoption — landing zone, service templates and the AI platform — was the practice’s main measure of influence.

> [!WARNING]
>
> ### Common Pitfall
>
> Chasing every trend. Each new technology or threat triggers a project, a product purchase or a strategy rewrite, and the roadmap loses coherence. Classify emerging directions as watch items, design principles or initiatives, and adopt them when they meet a risk or business need.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to respond to an emerging security direction.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Watch and record | Direction uncertain or distant | No cost now; risk of late adoption |
> | Adopt design principles that ease future adoption | Direction likely; cheap to prepare | Low cost; keeps options open |
> | Launch an initiative | Direction affects top risks or has firm deadlines | Early capability; investment before benefits are certain |

<a id="sec-measuring-worked-example"></a>

## 23.6 Worked Example — A Three-Year Security Architecture Roadmap

**Context and constraints.** Two years into the programme described in this book, the reference retailer’s board risk committee asked for a security architecture roadmap for the next three years. Much had been achieved: identity consolidation, payment segmentation, the zero trust office access, the cyber recovery vault and the evidence model. Still ahead lay the exit from the remaining data centre, the retirement of the ERP, the post-quantum transition, the growth of AI systems, CRA obligations for own-brand products, the consolidation of security tools and the security of warehouse automation in the other three distribution centres. Two key risk indicators were outside target: measured recovery time for the minimum viable company in the most recent exercise, and critical vulnerabilities beyond service levels on internet-facing systems after a period of rapid change. The board’s tolerance for a single severe event remained 8 million euros. The roadmap had to fit within a security investment envelope agreed with the CFO and align with the enterprise roadmap.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-23-3"></a>



Table 23.3: Options considered for the three-year security architecture roadmap

| Option | Description | Main drawback |
|:---|:---|:---|
| Capability roadmap from maturity gaps | Close all CSF subcategory gaps to target in priority order | Weak link to risk; invests in low-value gaps |
| Product refresh roadmap | Replace and consolidate tools as contracts expire | Driven by vendors and contracts, not risk |
| Risk-led roadmap aligned with the enterprise roadmap | Initiatives ranked by risk reduction per euro, sequenced with enterprise programmes, tracked by KRIs | Requires estimates for each initiative and quarterly outcome tracking |



**Outcome.** The committee approved a risk-led roadmap of 14 initiatives in five themes: resilience (vault scope extended to the new distribution centre automation and ERP successor services, recovery automation to meet the 24-hour objective); exposure (attack surface management and patch automation for internet-facing systems, retirement of legacy directory protocols with the data centre exit); cryptography (phase 2 of the post-quantum plan); emerging domains (AI platform security, CRA readiness for own-brand products, OT zones for the other three distribution centres); and consolidation (security tools from 27 to 16, and a single detection platform). Each initiative named the key risk indicators it should move, its expected risk reduction range, its cost, its owner, what it would retire and its dependencies on the enterprise roadmap. Regulatory items, such as CRA readiness before December 2027, were scheduled by deadline. The roadmap was reviewed quarterly by the enterprise architecture board and re-planned yearly. <a href="#fig-23-5">Figure 23.5</a> shows the five themes of the three-year roadmap.



<a id="fig-23-5"></a>

![The five themes of the three-year roadmap](../../assets/diagrams/rendered/ch23-roadmap-themes.png)

*Figure 23.5: The five themes of the three-year roadmap*



**Costs and measures.** The roadmap was costed at about 11.5 million euros over three years, partly offset by about 1.1 million euros a year of tool consolidation savings once complete. The estimated reduction in the 90th-percentile loss of the top three scenarios was about 40%, with the store ransomware scenario expected to fall from about 6 million to about 4 million euros. After the first year, 11 of 14 initiatives were on schedule, the recovery time indicator had returned within target, and critical vulnerabilities beyond service levels on internet-facing systems had fallen by about two thirds.

**Failure scenario.** At the first yearly review, the privileged access initiative reported all milestones complete — the remaining data centre’s servers onboarded to just-in-time access and standing assignments removed — but its key risk indicator, identities with paths to domain administration, had risen from 37 to 58. New cloud roles created during the data centre exit had granted directory synchronization rights that opened paths the initiative had not covered. The initiative’s status had been green throughout because it was tracked by milestones. The committee changed the roadmap’s status reporting so that an initiative could only report green if its key risk indicators were within their expected range, extended the initiative to cover cloud roles with directory rights, and added an attack path check to the cloud landing zone’s role provisioning.

> [!NOTE]
>
> ### Review Checklist — Measuring and Evolving Security Architecture
>
> - □ Key risk indicators are linked to top scenarios and appetite, with definitions, populations tied to the inventory and owners.
> - □ Measures are paired and outcome-based to resist gaming, and the practice measures its own speed and adoption.
> - □ Maturity is assessed with evidence, targets differ by area according to risk, and gaps link to scenarios.
> - □ The security roadmap is part of the enterprise roadmap, ranked by risk reduction per euro and tracked by indicators, not milestones.
> - □ Investment cases include non-risk benefits and name the legacy elements each initiative retires.
> - □ Security debt, tools and legacy patterns have owners and retirement plans, with usage tracked to zero.
> - □ Emerging directions are reviewed yearly and classified as watch items, design principles or initiatives.

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- Measurement turns security architecture into a managed discipline, but measures must reflect real risk, be collected reliably and drive the right behaviour.
- Maturity assessments find gaps and guide investment when used well, and become scores to chase when used badly.
- A security roadmap turns priorities into funded initiatives, connected to the enterprise roadmap and argued in business terms.
- Modernizing legacy security means retiring tools, patterns and duplicated controls deliberately, with monitoring of their remaining use.
- Designs made today should leave room for emerging directions that are already visible in standards, products and attacks.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  When should security measures rest on control coverage, on key risk indicators tied to scenarios or on quantified exposure (<a href="#sec-security-metrics">Section 23.1</a>)?
2.  How do self-assessment, evidence-based internal assessment and independent assessment differ in what they can show (<a href="#sec-maturity-assessment">Section 23.2</a>)?
3.  What are the trade-offs between a central security budget and security embedded in product and platform budgets (<a href="#sec-security-roadmaps">Section 23.3</a>)?
4.  When is gradual migration with usage monitoring a safer way to retire a legacy control than a hard cut-over (<a href="#sec-modernizing-legacy-security">Section 23.4</a>)?
5.  In the three-year roadmap, why did the privileged access initiative report green while its risk indicator worsened, and what rule now governs initiative status (<a href="#sec-measuring-worked-example">Section 23.6</a>)?

<a id="sec_23_8"></a>

## 23.8 Further Reading

<!-- library:further-reading ch23 -->

- National Institute of Standards and Technology. *Measurement Guide for Information Security, Volume 1: Identifying and Selecting Measures*. NIST SP 800-55 Volume 1, 2024.
- National Institute of Standards and Technology. *Measurement Guide for Information Security, Volume 2: Developing an Information Security Measurement Program*. NIST Special Publication 800-55 Volume 2, 2024.
- National Institute of Standards and Technology. *The NIST Cybersecurity Framework (CSF) 2.0*. NIST CSWP 29, 2024.
- ISO/IEC 27004:2016, *Information technology — Security techniques — Information security management — Monitoring, measurement, analysis and evaluation*.
- Freund, J. and Jones, J. *Measuring and Managing Information Risk: A FAIR Approach*, 2nd edition. Elsevier, 2025.

<!-- /library -->

---

← [22. Security Governance, Compliance and Regulation](ch22-security-governance-compliance-and-regulation.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
