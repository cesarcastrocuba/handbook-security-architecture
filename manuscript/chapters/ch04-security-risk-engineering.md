← [3. Security Frameworks and Reference Architectures](ch03-security-frameworks-and-reference-architectures.md) · [Contents](../../README.md) · [5. Security Requirements and Control Design](ch05-security-requirements-and-control-design.md) →

<a id="sec-security-risk-engineering"></a>

# 4. Security Risk Engineering

Security architecture exists to change risk. Every control costs money, adds friction or creates a dependency, and the only honest justification for it is the risk it reduces. Yet in many organizations risk is the weakest part of security design: a heat map coloured in a workshop, a register of vague statements and a treatment decision made by whoever shouts loudest. Risk engineering replaces that with disciplined methods: a risk model connected to the architecture, quantitative estimates where the decision justifies them, threat models that scale from one application to an estate of interacting systems, attack-path analysis that shows how an intruder would really reach what matters, and treatment decisions recorded with their owners and their residual risk. The *Enterprise Architecture Handbook* places security risk within enterprise risk management in [Section 15.2](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-risk-management), and the *Solutions Architecture Handbook* applies threat modelling to one solution in [Section 13.1.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_1_1). This chapter supplies the engineering depth between those two views, and it prepares the requirements and controls of <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Risk assessments produce red, amber and green cells that nobody can use to choose between options.
> - The board asks how much a cyber incident could cost and the answer is a list of threats.
> - Threat models exist for single applications but nobody models how an attacker moves between them.
> - Security investment decisions are made on intuition or on the last incident.
> - Residual risks are accepted informally and nobody knows when the acceptance expires.

> [!TIP]
>
> ### Key Takeaway
>
> Connect risk to the architecture by scenario, quantify the scenarios that drive large decisions, threat-model at service and estate level, analyse attack paths to the assets that matter most, and record every treatment decision with an owner, a residual risk, an expiry and the condition that would reopen it.

<a id="sec-risk-based-architecture"></a>

## 4.1 Risk-Based Security Architecture

A risk-based security architecture chooses and places controls according to the risks they treat, not according to a checklist or a product catalogue. It needs a risk vocabulary shared with the enterprise, a method for identifying risks that fits design work, and a way of linking each risk to the parts of the architecture that create or reduce it. <a href="#fig-4-1">Figure 4.1</a> shows the path from important business service to residual risk decision.



<a id="fig-4-1"></a>

![From important business service to residual risk decision](../../assets/diagrams/rendered/ch04-risk-flow.png)

*Figure 4.1: From important business service to residual risk decision*



<a id="sec_4_1_1"></a>

### 4.1.1 Risk Vocabulary and Standards

**Definition.** Information security risk is the effect of uncertainty on objectives arising from threats exploiting vulnerabilities in assets, expressed as a combination of the likelihood of an event and its consequences.

**Purpose.** A shared vocabulary allows security, enterprise risk, audit and business owners to discuss the same risks in the same terms.

**What it includes.** ISO 31000 for the general principles and process of risk management. ISO/IEC 27005:2022 for information security risk: context establishment, risk assessment (identification, analysis, evaluation), risk treatment, communication, monitoring and review. <span data-source="nist-sp-800-30r1">NIST SP 800-30</span> Revision 1 for conducting risk assessments, with its model of threat sources, threat events, vulnerabilities and predisposing conditions, likelihood and impact. NIST IR 8286 and its companion reports for integrating cybersecurity risk into enterprise risk management. Definitions of risk appetite and tolerance taken from the enterprise, not invented by the security function.

**Why it is needed.** When security talks about vulnerabilities and the board talks about financial and operational risk, neither side can weigh security against other investments. A vocabulary rooted in the enterprise’s risk framework makes cyber risk one more risk the board knows how to govern.

The vocabulary should also distinguish risk from its ingredients. A vulnerability is not a risk, nor is a threat actor or an asset; a risk exists only when they combine in a scenario with consequences for an objective. Registers full of entries such as “unpatched servers” describe causes and cannot be prioritized against each other.

<a id="sec_4_1_2"></a>

### 4.1.2 Scenario-Based Risk Identification

**Definition.** Scenario-based identification describes risks as plausible sequences of events: a threat actor, using a method, against an asset or service, producing a consequence.

**Purpose.** Scenarios make risks concrete enough to analyse, quantify and design against.

**What it includes.** <span data-source="iso-iec-27005">ISO/IEC 27005:2022</span>’s two complementary approaches: event-based identification, starting from strategic scenarios and risk sources, and asset-based identification, starting from assets, threats and vulnerabilities. A scenario template: actor, motivation, initial access, path, asset affected, effect on attributes and business consequence. A short list of top scenarios per important business service, typically five to ten. Links to threat intelligence for actors and techniques, and to incident history.

**Why it is needed.** Asset-based identification alone produces thousands of small risks that cannot be managed; event-based identification alone misses technical detail. Scenarios combine them at a level of detail that executives can follow and architects can design against.

Good scenarios are specific enough to be falsifiable. “Cyber attack disrupts stores” is not a scenario; “ransomware delivered through a compromised supplier remote-access account encrypts store back-office systems on a Saturday, stopping card payments in more than half of the stores” is. The second can be traced through the architecture, estimated and tested.

AI systems need scenarios of their own, written in the same form. “The assistant is hacked” is not a scenario; “text hidden in a customer email steers the contact-centre assistant into issuing goodwill vouchers it should not, at a cost that grows until someone notices” is, and it points at the controls that matter: tool limits enforced outside the model, budgets per session and monitoring of redemptions. The OWASP lists for LLM and agentic applications and <span data-source="mitre-atlas-adversarial-threat">MITRE ATLAS</span> (<a href="ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">Chapter 20</a>) supply the methods, while the business consequence still comes from the service profile. The NIST AI Risk Management Framework expects AI risks to sit inside the organization’s general risk process, not in a separate register, so the retailer’s AI governance board feeds its AI scenarios into the same register, quantification and acceptance rules as every other risk.

<a id="sec_4_1_3"></a>

### 4.1.3 Linking Risk to Architecture Elements

**Definition.** Risk-to-architecture linking records, for each scenario, the architecture elements that create the exposure, the controls that reduce it and the services whose objectives it threatens.

**Purpose.** It lets architects see which designs carry which risks and which changes would reduce them.

**What it includes.** Links from scenarios to business services, applications, data, technology components, identities and suppliers in the architecture repository. Links from scenarios to controls in the common control framework. Views such as risk by service, risk by platform and risk by supplier. Updates triggered by architecture changes, such as a new integration or a platform migration.

**Why it is needed.** A risk register disconnected from the architecture cannot answer the questions designers ask: if we retire the old directory, which risks fall? If we connect this supplier, which risks rise? Linking makes those questions answerable.

The link also works in reverse during design reviews. When a design adds an element that appears in several high-rated scenarios — for example a new route into the store network — the review knows to look harder, and the design authority can require the scenario to be re-evaluated before approval.

<a id="sec_4_1_4"></a>

### 4.1.4 Risk Appetite in Design Terms

**Definition.** Risk appetite in design terms translates the board’s appetite and tolerance statements into thresholds and rules that architects can apply to designs.

**Purpose.** It lets designers know, without escalation, which residual risks are acceptable.

**What it includes.** Tolerances per important business service, such as maximum tolerable disruption and maximum acceptable data loss. Thresholds for quantified risk, such as an annualized loss expectancy above which a scenario needs executive acceptance. Design rules derived from appetite, such as “no single compromised credential may give access to more than one important service”. Escalation levels for residual risks that exceed thresholds.

**Why it is needed.** Appetite statements such as “low appetite for cyber risk” do not guide a single design decision. Translated into tolerances, thresholds and rules, they let most decisions be made within delivery teams and send only the exceptions upwards.

Appetite rules are also the most effective way to drive structural change. A rule that no single credential may reach more than one important service is easy to state and hard to meet; every design that fails it exposes a piece of debt, and the rule gives the practice a stable argument for paying it down.

<a id="sec_4_1_5"></a>

### 4.1.5 Continuous Risk Assessment

**Definition.** Continuous risk assessment updates risk estimates as their inputs change — threat intelligence, vulnerabilities, control status and architecture — rather than once a year.

**Purpose.** It keeps risk decisions current in an environment that changes weekly.

**What it includes.** Automated inputs: control coverage and effectiveness from tools, vulnerability and exposure data, threat intelligence on active campaigns, changes in the architecture repository. Triggers for reassessment, such as a new exploited vulnerability in a component on a top scenario’s path. A cadence of review for the top scenarios, typically quarterly, with the business owners. Dashboards that show trend, not just status.

**Why it is needed.** An annual risk assessment describes a past estate and a past threat landscape. Attackers exploit new vulnerabilities in days; a risk view that updates only for the audit cannot guide the response.

Automation should feed the analysis, not replace it. A tool can flag that a control on a top scenario’s path has dropped below coverage target; a person must still decide whether the scenario’s estimate has changed enough to reopen a treatment decision. Keeping that judgement explicit avoids dashboards that change colour without anyone acting.

**Example.** The reference retailer replaced its register of 61 technology risks, most written as causes, with 38 scenarios across its six important business services and the shared platforms. Each scenario was linked to the services it threatened, the architecture elements on its path and the controls that reduced it. The board’s appetite statements were translated into six design rules, including that no single compromised credential may reach more than one important service and that store sales must continue for two hours without central systems.

> [!WARNING]
>
> ### Common Pitfall
>
> Registers of causes. Entries such as “legacy systems”, “lack of awareness” or “unpatched servers” cannot be compared or traced to services. Write risks as scenarios with an actor, a path, an asset and a consequence, and record causes as vulnerabilities or debt items linked to those scenarios.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary risk identification approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Asset-based | Detailed system assessments; certification evidence | Thorough technical coverage; many small risks hard to prioritize |
> | Event-based (scenarios) | Enterprise and service-level decisions | Concise and business-readable; may miss technical detail |
> | Scenarios supported by asset-based analysis on the path | Most security architecture work | Balanced; requires linking scenarios to architecture elements |

<a id="sec-quantifying-cyber-risk"></a>

## 4.2 Quantifying Cyber Risk

Qualitative ratings are fast and familiar, but they cannot say whether a control worth one million euros is worth buying, nor compare cyber risk with other enterprise risks. Quantitative methods estimate the frequency and magnitude of loss as ranges and distributions. They are not more precise than qualitative ones; they are more honest about uncertainty and more useful for decisions. <a href="#fig-4-2">Figure 4.2</a> shows the factor structure of a quantified loss scenario.



<a id="fig-4-2"></a>

![The factor structure of a quantified loss scenario](../../assets/diagrams/rendered/ch04-fair-model.png)

*Figure 4.2: The factor structure of a quantified loss scenario*



<a id="sec_4_2_1"></a>

### 4.2.1 Why Qualitative Matrices Fall Short

**Definition.** Qualitative risk matrices rate likelihood and impact on ordinal scales, such as one to five, and combine them into a rating or a colour.

**Purpose.** They provide a quick, shared way to rank risks.

**What it includes.** Known limitations. Ordinal scales cannot be multiplied meaningfully, so a “4 × 3” and a “3 × 4” look equal while describing very different risks. Range compression puts risks that differ by orders of magnitude in the same cell. Raters interpret words such as “likely” very differently. Matrices cannot aggregate risks across scenarios or compare them with the cost of controls.

**Why it is needed.** Knowing the limits explains why matrices so often lead to poor decisions: they rank risks but cannot size them. Douglas Hubbard and others have shown that such matrices can perform worse than chance in some cases because of these distortions.

Qualitative ratings still have a role. They are adequate for triage — deciding which scenarios deserve deeper analysis — and for low-stakes decisions where the cost of quantification exceeds the value of the decision. The mistake is to use them for investment decisions they cannot support.

<a id="sec_4_2_2"></a>

### 4.2.2 The FAIR Model

**Definition.** Factor Analysis of Information Risk (FAIR), documented by Jack Freund and Jack Jones and standardized by The Open Group as its Risk Taxonomy and Risk Analysis standards, decomposes risk into measurable factors.

**Purpose.** It provides a consistent, defensible structure for estimating risk in financial terms.

**What it includes.** Risk as the probable frequency and probable magnitude of future loss. Loss event frequency, decomposed into threat event frequency (how often a threat actor acts against the asset) and vulnerability or susceptibility (the probability that the action results in loss, derived from threat capability against resistance strength). Loss magnitude, divided into primary loss, borne directly by the organization, and secondary loss, arising from reactions of other parties such as customers and regulators. Six forms of loss: productivity, response, replacement, fines and judgements, competitive advantage and reputation.

The FAIR factors decompose risk into quantities that can each be estimated from evidence, as the table summarizes.

<a id="tbl-4-1"></a>



Table 4.1: The FAIR factors and typical evidence for each

| Factor | Meaning | Typical evidence |
|:---|:---|:---|
| Threat event frequency | How often a threat actor acts against the asset | Threat intelligence, incident history |
| Vulnerability | Probability that an action results in loss | Threat capability against control strength, test results |
| Loss event frequency | How often loss occurs | Derived from the two factors above |
| Primary loss | Loss borne directly by the organization | Response, replacement and productivity costs |
| Secondary loss | Loss from reactions of customers, regulators and others | Fines, judgements, reputation and competitive effects |



**Why it is needed.** Without a model, estimates mix factors and double-count them. FAIR forces analysts to state what they are estimating and why, which makes analyses comparable and reviewable.

FAIR’s decomposition also shows where controls act. Some controls reduce threat event frequency, such as removing internet exposure; some reduce susceptibility, such as phishing-resistant authentication; some reduce loss magnitude, such as isolated backups. Modelling a control’s effect on the right factor is what makes the comparison of options meaningful.

<a id="sec_4_2_3"></a>

### 4.2.3 Estimation, Ranges and Calibration

**Definition.** Estimation in quantitative risk expresses each factor as a range with a stated confidence — typically a minimum, most likely and maximum value — rather than a single number.

**Purpose.** It captures uncertainty honestly and makes it visible to decision-makers.

**What it includes.** Calibrated estimators, trained to give ranges that contain the true value at their stated confidence. Data sources: incident history, industry loss data, insurance claims data, threat intelligence, control telemetry and expert judgement. Distributions such as PERT or lognormal for each factor. Decomposition into smaller, more estimable quantities when an estimate is too uncertain. Documented rationale for every range.

**Why it is needed.** The common objection to quantification — “we don’t have the data” — confuses uncertainty with ignorance. Experts always know something; ranges let them say what they know without claiming precision they do not have. Calibration training measurably improves the quality of those ranges.

Data is often better than expected. Incident tickets, outage records, fraud losses, insurance questionnaires and the cost of past response engagements give anchors for many factors. Where data is missing, the analysis shows which factor drives the result, which tells the organization where better data would most improve decisions.

<a id="sec_4_2_4"></a>

### 4.2.4 Simulation and Loss Exceedance Curves

**Definition.** Monte Carlo simulation samples each factor’s distribution many thousands of times to produce a distribution of annual loss, usually presented as a loss exceedance curve.

**Purpose.** It turns factor ranges into a picture of risk that decision-makers can compare with appetite.

**What it includes.** Simulation of loss event frequency and magnitude per scenario. Aggregation across scenarios into a portfolio view. Loss exceedance curves showing the probability that annual loss exceeds each amount. Comparison with a risk tolerance curve set by the board. Summary measures such as expected annual loss and the loss at a chosen percentile, for example the 90th or 95th.

**Why it is needed.** A single expected value hides the tail, which is where cyber risk usually lives: most years bring small losses, a few bring very large ones. The curve shows both and lets the board see whether the tail is within tolerance.

The tools need not be elaborate. Spreadsheets with simulation add-ins or open-source libraries are enough to start; dedicated platforms help when the number of scenarios grows. What matters is that the model, its inputs and its assumptions are documented so that another analyst can reproduce and challenge the result.

<a id="sec_4_2_5"></a>

### 4.2.5 Using Quantification in Decisions

**Definition.** Decision use of quantification compares the risk reduction of each option with its cost, and presents the result in terms that investment committees already use.

**Purpose.** It makes security investment decisions comparable with other investments.

**What it includes.** Baseline risk for the scenario. Risk after each option, modelled through the factors the option affects. Cost of each option over its life, including operating cost and friction. Return measures such as risk reduction per euro or net present value of avoided loss. Sensitivity analysis showing which assumptions change the decision. Insurance considerations: retention, limits and how controls affect premiums and coverage.

**Why it is needed.** “This control reduces risk” is true of almost every control. “This option reduces expected annual loss by about 3 million euros and the 95th-percentile loss by 15 million for an annual cost of 600,000” lets a committee choose between options and between security and other uses of money.

Quantification should be proportional. Analysing every scenario in FAIR depth is wasteful; analysing the few that drive large investments, insurance decisions or board reporting is where the effort pays. The rest can stay qualitative, with a clear rule for when a scenario is promoted to quantitative analysis.

**Example.** The reference retailer quantified its eight highest-rated scenarios with FAIR, using calibrated estimates from security operations, store operations, finance and the insurer’s claims data. The analysis showed that two scenarios, ransomware in stores and fraud through account takeover in online ordering, accounted for most of the expected annual loss, while a scenario that had been rated red for years, defacement of the corporate website, fell below the board’s reporting threshold.

> [!WARNING]
>
> ### Common Pitfall
>
> False precision. Quantitative results are presented as single figures to the euro, and executives treat them as forecasts. Present ranges and percentiles, state the main assumptions and show which input would change the decision if it were wrong.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to apply quantitative risk analysis.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Qualitative everywhere | Small organization; low investment stakes | Fast and familiar; cannot size risk or compare options |
> | Quantitative for top scenarios and large decisions | Most enterprises | Effort where decisions are large; needs trained analysts |
> | Quantitative everywhere | Mature risk function; insurance or capital models require it | Consistent portfolio view; high effort and data demands |

<a id="sec-threat-modelling-scale"></a>

## 4.3 Threat Modelling at System-of-Systems Scale

Threat modelling one application is a well-understood practice. Most real attacks, however, cross applications: an attacker enters through a supplier portal, moves through an integration platform and reaches a payment service owned by a different team. Threat modelling at system-of-systems scale finds those paths by modelling services, shared platforms and the trust relationships between them. The application-level practice in delivery is the subject of [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling); this section covers the architecture level. <a href="#fig-4-3">Figure 4.3</a> shows service threat models composed through shared components.



<a id="fig-4-3"></a>

![Service threat models composed through shared components](../../assets/diagrams/rendered/ch04-composed-models.png)

*Figure 4.3: Service threat models composed through shared components*



<a id="sec_4_3_1"></a>

### 4.3.1 The Four Questions at Every Scale

**Definition.** The four questions popularized by Adam Shostack and the Threat Modeling Manifesto — what are we working on, what can go wrong, what are we going to do about it, and did we do a good job — frame threat modelling at any scale.

**Purpose.** They keep threat modelling focused on decisions rather than on diagrams.

**What it includes.** At application scale, the system is a set of components and data flows. At service scale, it is the applications, platforms and suppliers that deliver one business service. At estate scale, it is the shared services — identity, network, integration, logging, backup — and the trust relationships that connect services. The same questions apply at each, with methods chosen to fit: STRIDE per element at application scale, attack trees and scenarios at service scale, trust and dependency analysis at estate scale.

**Why it is needed.** Teams that know only application-level methods try to apply STRIDE to an entire estate and drown in detail. The four questions let the architect choose the right level and the right method for each question.

The fourth question is the one most often skipped. Checking whether the model found what later incidents, tests and red team exercises exploited is the only way to know whether the practice works, and feeding the misses back into the method is how it improves.

<a id="sec_4_3_2"></a>

### 4.3.2 Composing Models Across Services

**Definition.** Model composition links threat models of individual services through their shared components and trust relationships, so that threats in one model become entry points in another.

**Purpose.** It reveals paths that no single team’s model can see.

**What it includes.** A standard model format with explicit interfaces: inbound trust (who can call this service and how they authenticate), outbound trust (what this service can reach with its own credentials) and shared components. An estate-level map that joins models at those interfaces. Rules for propagating assumptions, such as “assumes the caller is authenticated by the gateway”, which must be validated against the gateway’s own model. Ownership of the estate map by the security architecture practice.

**Why it is needed.** Each team’s model assumes that the services around it behave correctly. Attackers exploit exactly those assumptions. Composition checks them.

Threat modelling as code helps composition. When models are stored as structured data in repositories, next to the systems they describe, interfaces can be matched automatically, assumptions can be listed and checked, and the estate map can be regenerated when a service changes rather than redrawn once a year.

<a id="sec_4_3_3"></a>

### 4.3.3 Methods for Service and Estate Scale

**Definition.** Service- and estate-scale methods are threat modelling techniques suited to analysing many components and trust relationships at once.

**Purpose.** They provide structure where element-by-element methods become impractical.

**What it includes.** Attack trees, introduced by Bruce Schneier, which decompose an attacker goal into alternative and combined sub-goals and can be annotated with cost, skill and detectability. PASTA, the Process for Attack Simulation and Threat Analysis, a seven-stage risk-centric method that starts from business objectives. <span data-source="linddun">LINDDUN</span> for privacy threats: linking, identifying, non-repudiation, detecting, data disclosure, unawareness and non-compliance. Kill-chain and ATT&CK-based; analysis that maps scenarios to adversary tactics and techniques. Trust-boundary and dependency analysis over the architecture repository.

The methods suit different questions at service and estate scale, as the table compares.

<a id="tbl-4-2"></a>



Table 4.2: Risk analysis methods for service and estate scale

| Method | Starting point | Best for | Main output |
|:---|:---|:---|:---|
| Attack trees | An attacker goal | Comparing alternative paths by cost, skill and detectability | A decomposed goal with annotated paths |
| PASTA | Business objectives | Risk-centric analysis of an important service | Scenarios ranked by business impact |
| LINDDUN | Personal data flows | Privacy threats | Privacy threats and mitigations |
| ATT&CK-based; analysis | Adversary tactics and techniques | Control coverage along realistic paths | Coverage map of prevent, detect and contain |
| Trust-boundary and dependency analysis | The architecture repository | Shared services and trust relationships across the estate | Estate-level trust map |



**Why it is needed.** No single method fits every question. Attack trees suit one high-value goal; PASTA suits a business service with strong risk context; <span data-source="mitre-attack">ATT&CK;</span> suits detection and resilience planning; LINDDUN suits personal data. Choosing deliberately avoids forcing every problem into STRIDE.

Methods also differ in who can use them. Attack trees and ATT&CK; mapping need security expertise; STRIDE per element can be facilitated by champions. An estate-level practice therefore combines architect-led analysis of a few high-value goals with team-led modelling of individual services, joined through composition.

<a id="sec_4_3_4"></a>

### 4.3.4 Using MITRE ATT&CK; in Architecture

**Definition.** <span data-source="mitre-attack">MITRE ATT&CK;</span> is a publicly available knowledge base of adversary tactics and techniques based on real-world observations, organized into matrices for enterprise, mobile and industrial control systems.

**Purpose.** In architecture, it grounds threat models and control decisions in observed attacker behaviour.

**What it includes.** Tactics, the adversary’s goals, such as initial access, persistence, privilege escalation, lateral movement and impact, and techniques and sub-techniques for achieving them. Mappings of scenarios to techniques. Coverage analysis: for each technique on a scenario’s path, which controls prevent, detect or contain it. Mitigations and data sources listed per technique. Companion knowledge bases such as MITRE D3FEND for defensive techniques.

**Why it is needed.** Threat models built from imagination drift towards exotic attacks and miss common ones. ATT&CK; anchors them in what adversaries actually do and gives architecture, detection engineering and red teams a shared vocabulary.

ATT&CK; coverage maps are easily misused. A heat map showing that most techniques have some detection says nothing about whether those detections work, whether they cover the assets that matter, or whether the techniques are relevant to the organization’s adversaries. Coverage should be assessed for the techniques on top scenarios’ paths, and validated by testing, as [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch06-detection-engineering.md#sec-detection-coverage) describes.

<a id="sec_4_3_5"></a>

### 4.3.5 Keeping Models Alive

**Definition.** Keeping models alive means updating threat models when the system, its environment or the threat landscape changes, and verifying that their mitigations are in place.

**Purpose.** It prevents models from becoming historical documents.

**What it includes.** Triggers for update: new trust relationships, new data types, new suppliers, platform migrations, significant incidents and new attacker techniques relevant to the service. Links from each mitigation to a control and a test, so that verification is automatic where possible. Review of models in the design authority for tier 1 and tier 2 changes. A model age metric, such as the share of important services with a model reviewed in the last twelve months.

**Why it is needed.** A model that describes last year’s architecture misleads more than no model, because it gives false confidence. Triggers and verification links keep models aligned with reality at a cost proportional to change.

The best trigger is the change itself. When the architecture repository records a new interface or supplier, it can open a task to update the affected models; when a pipeline deploys a new trust relationship, it can check that the model lists it. Embedding these checks in existing workflows keeps models current without a separate programme.

**Example.** The reference retailer composed the threat models of its six important business services into one estate map, joined at 14 shared components, including the workforce directory, the integration platform, the store enclave gateways and the backup system. Composition found that three service models assumed the integration platform authenticated every caller, while the platform’s own model showed that two legacy store interfaces used a shared static key. The interfaces were moved to mutual TLS within one quarter.

> [!WARNING]
>
> ### Common Pitfall
>
> Islands of threat models. Each team models its own service carefully, assumes its neighbours are trustworthy and never checks. Use a common model format with explicit inbound and outbound trust, compose models at shared components and validate every assumption against the neighbour’s model.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who owns estate-level threat modelling.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central security architecture | Few services; strong central practice | Consistent; may lag behind changes in teams |
> | Teams own service models, practice owns composition | Federated organization with champions | Scales and stays current; needs a common format |
> | Red team or offensive security | Mature organization with in-house offensive capability | Realistic paths; less systematic coverage |

<a id="sec-attack-paths"></a>

## 4.4 Attack Paths and Crown Jewels

Attackers do not attack risks; they follow paths. A path begins at an entry point, crosses identities, hosts, networks and applications, and ends at an asset worth reaching. Identifying the assets that matter most, the paths that lead to them and the choke points where a few controls cut many paths is one of the highest-return activities in security architecture. <a href="#fig-4-4">Figure 4.4</a> shows an attack path from initial access to the crown jewels.



<a id="fig-4-4"></a>

![An attack path from initial access to the crown jewels](../../assets/diagrams/rendered/ch04-attack-path.png)

*Figure 4.4: An attack path from initial access to the crown jewels*



<a id="sec_4_4_1"></a>

### 4.4.1 Identifying Crown Jewels

**Definition.** Crown jewels are the assets whose compromise would cause the greatest harm to the organization’s mission, as determined by business impact rather than by technical importance.

**Purpose.** They focus protection, detection and recovery effort where it matters most.

**What it includes.** A short list, typically ten to thirty assets, derived from the important business services and their attribute profiles. Asset types: data sets such as customer records and payment tokens, systems such as the ERP and the pricing engine, and control planes such as the identity provider, the cloud management plane and the backup system. Impact statements per asset. Approaches such as MITRE’s Crown Jewels Analysis, which traces mission dependencies to cyber assets.

**Why it is needed.** Organizations that protect everything equally protect nothing well. A crown jewels list concentrates the scarce resources — monitoring, segmentation, privileged access controls, testing — on the assets whose loss would matter.

Control planes are the most frequently missed crown jewels. The directory, the cloud management console, the deployment pipeline and the backup system rarely appear in business impact analyses because they deliver no business function directly; yet compromising any of them gives an attacker every asset that depends on it.

<a id="sec_4_4_2"></a>

### 4.4.2 Attack Path Analysis

**Definition.** Attack path analysis enumerates the sequences of steps an attacker could take from entry points to crown jewels, using the organization’s real identities, permissions, network reachability and vulnerabilities.

**Purpose.** It shows which paths exist today and which controls would cut them.

**What it includes.** Entry points: internet-facing services, user endpoints, supplier access, physical access in sites. Edges: credentials and sessions that can be reused, permissions that allow escalation, network reachability, trust relationships and vulnerabilities. Graph analysis over these edges, manual for small estates and automated through identity and exposure analysis tools for large ones. Ranking of paths by length, attacker effort and detectability.

**Why it is needed.** Architecture diagrams show intended flows; attackers use the unintended ones: an administrator session left on a shared server, a service account with rights in two domains, a firewall rule added for a migration and never removed. Path analysis finds them.

The output is most useful when expressed as a short list of paths with a choke point for each. “Any user who can log on to these 40 servers can obtain domain administrator rights within three steps” is a finding that an operations director can act on; a graph with ten thousand edges is not.

<a id="sec_4_4_3"></a>

### 4.4.3 Choke Points and Defensive Design

**Definition.** A choke point is an architectural element that many attack paths cross, where a control can cut or detect a large share of paths at once.

**Purpose.** It directs investment to the controls with the greatest effect per euro.

**What it includes.** Typical choke points: privileged identities and the systems where they are used, tier boundaries between control planes and workloads, remote access gateways, the integration platform, egress points and backup administration. Defensive patterns: administrative tiering, privileged access workstations, just-in-time elevation, segmentation of control planes, removal of standing trust, and detection placed at choke points. Re-analysis after changes to confirm that paths are cut.

**Why it is needed.** Fixing paths one at a time is endless. Cutting choke points removes whole families of paths and changes the economics for the attacker.

Choke points are also natural places for detection. A sensor at a choke point sees every path that crosses it, which makes detection engineering more efficient than spreading sensors evenly across the estate. Architecture and detection teams should agree the choke point list together.

<a id="sec_4_4_4"></a>

### 4.4.4 Validating Paths by Testing

**Definition.** Path validation tests whether analysed attack paths are exploitable and whether controls cut or detect them, using penetration testing, red teaming, purple teaming and breach and attack simulation.

**Purpose.** It replaces assumptions about controls with evidence.

**What it includes.** Objective-based red team exercises that target crown jewels. Purple team exercises in which attackers and defenders work together to test detection along specific paths. Automated breach and attack simulation that repeats known techniques regularly. Assumed-breach tests that start from a compromised endpoint or account. Findings fed back into path analysis, threat models and the debt register.

**Why it is needed.** Many controls look effective on paper and fail in practice: an exception lets traffic through, an alert is suppressed, a service account was missed. Testing finds these failures before attackers do.

Tests should be scoped by paths, not by systems. A penetration test of one application finds its vulnerabilities; an assumed-breach exercise that starts from a store back-office PC and tries to reach the payment tokens tests the architecture. The second kind is rarer and more valuable, as <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>’s purple team exercise showed.

<a id="sec_4_4_5"></a>

### 4.4.5 Measuring Exposure

**Definition.** Exposure measurement tracks the number, length and difficulty of attack paths to crown jewels over time.

**Purpose.** It gives a direct, architecture-level measure of whether the estate is becoming harder to attack.

**What it includes.** Metrics such as the number of identities with a path to domain-level control, the shortest path length from an internet-facing entry point to each crown jewel, the number of standing privileged accounts, and the share of crown jewels behind at least two independent controls. Trend over time. Linkage to continuous threat exposure management programmes that combine asset discovery, vulnerability prioritization and validation.

**Why it is needed.** Counts of vulnerabilities rise and fall with scanner coverage and say little about attackability. Path metrics measure what matters: how hard it is to get from the outside to the assets that would hurt.

Path metrics are also persuasive. A chart showing that the number of accounts able to reach domain control fell from several thousand to a few dozen is easier for executives to understand than any compliance score, and it rewards structural work that other measures miss.

**Example.** The reference retailer listed 19 crown jewels, including the payment tokenization interface, the customer data product, the ERP, the pricing engine, the workforce directory, the cloud management plane, the deployment pipelines and the backup system. Identity path analysis found 2,140 identities with a path to domain administrator rights, mainly through administrators logging on to store back-office PCs and shared servers. Administrative tiering, privileged access workstations and removal of local administrator rights reduced that number to 37 within nine months.

> [!WARNING]
>
> ### Common Pitfall
>
> Leaving control planes off the crown jewels list. The list contains business systems and data, while the directory, the backup system and the pipelines that can reach all of them are treated as infrastructure. Include every control plane that grants broad access, and analyse paths to it first.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to analyse attack paths.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual analysis in workshops | Small estate; few crown jewels | Cheap; misses unintended paths in identity and permissions |
> | Automated graph analysis of identities and exposure | Large directory and hybrid estate | Finds real paths at scale; needs tooling and careful data handling |
> | Testing only (red and purple teams) | Mature offensive capability | Realistic; coverage limited to what testers try |

<a id="sec-risk-treatment"></a>

## 4.5 Risk Treatment and Residual Risk

Analysis ends in decisions. For each significant scenario the organization chooses how to treat it, accepts the residual risk explicitly and monitors whether the treatment works. The architecture’s role is to offer treatment options with their costs and effects, and to make sure that accepted risks are visible, owned and revisited. <a href="#fig-4-5">Figure 4.5</a> shows risk treatment options and accepted residual risk.



<a id="fig-4-5"></a>

![Risk treatment options and accepted residual risk](../../assets/diagrams/rendered/ch04-treatment-options.png)

*Figure 4.5: Risk treatment options and accepted residual risk*



<a id="sec_4_5_1"></a>

### 4.5.1 Treatment Options

**Definition.** Risk treatment selects and implements options to modify risk: reducing it through controls, avoiding it by not doing the activity, sharing it with others, or retaining it.

**Purpose.** It ensures that every significant risk has a deliberate response.

**What it includes.** <span data-source="iso-iec-27005">ISO/IEC 27005:2022</span>’s options: risk modification, retention, avoidance and sharing. Architectural modification, such as segmentation or removing an integration, versus control addition, such as monitoring. Avoidance, such as not storing card data at all through tokenization. Sharing through insurance, contracts and outsourcing, recognizing that accountability is not transferred. Retention within appetite. Combinations, since most scenarios need several.

**Why it is needed.** Without explicit options, treatment defaults to “add a control”, which accumulates cost and complexity. Avoidance and architectural change are often cheaper over time; sharing is often misunderstood as removing risk.

Avoidance deserves more attention than it gets. The most effective risk decisions in many organizations were to stop holding data they did not need, to retire systems nobody used and to remove integrations that served one report. These decisions remove whole scenarios rather than reducing them.

<a id="sec_4_5_2"></a>

### 4.5.2 Choosing Between Options

**Definition.** Choosing between treatment options compares their effect on risk, their cost, their side effects and their time to implement.

**Purpose.** It makes treatment decisions defensible and comparable.

**What it includes.** Effect on the scenario’s factors, quantified where the scenario is quantified. Total cost of ownership, including licences, people, operating effort and user friction. Side effects on other attributes, such as availability or usability. Time to effect, including interim measures. Alignment with the target architecture and the roadmap, preferring options that also reduce debt. Dependencies on other initiatives.

**Why it is needed.** The cheapest option on paper is often the most expensive in operation, and the most effective option may take two years. A structured comparison makes these trade-offs explicit so the risk owner decides knowingly.

Interim measures matter when the preferred option is slow. A segmentation programme that takes two years leaves the risk high meanwhile; a compensating detection rule or a temporary restriction can bring it within tolerance until the structural fix is complete. The treatment plan should show both, and the date when the interim measure can be removed.

<a id="sec_4_5_3"></a>

### 4.5.3 Residual Risk and Acceptance

**Definition.** Residual risk is the risk remaining after treatment; acceptance is the documented decision by an authorized owner to retain it.

**Purpose.** It makes the remaining risk visible and owned rather than forgotten.

**What it includes.** A statement of the residual risk, quantified or rated. The owner, who must have authority over the business objective at risk, not a security manager. The basis for acceptance: within appetite, or treatment cost disproportionate. An expiry date. Conditions that void the acceptance, such as a drop in a control’s coverage below a threshold or a change in the threat landscape. Escalation levels by size of residual risk.

**Why it is needed.** Informal acceptance is the most common way serious risks persist: someone agreed in a meeting years ago, the person left, and the risk remains. Documented acceptance with an owner, expiry and conditions forces periodic reconsideration.

Conditions make acceptances live. An acceptance that lapses automatically when endpoint protection coverage in stores drops below 98% — as the reference retailer’s store payments acceptance did in <a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a> — turns a static signature into a monitored commitment, and the control framework can alert when the condition is breached.

<a id="sec_4_5_4"></a>

### 4.5.4 Risk Treatment Plans and the Roadmap

**Definition.** A risk treatment plan lists the treatments chosen for each scenario, with owners, milestones and expected risk reduction; the security architecture roadmap sequences them.

**Purpose.** It connects risk decisions to delivery.

**What it includes.** Treatments grouped into initiatives, since many treatments serve several scenarios. Expected risk reduction per initiative, used to prioritize. Milestones and interim measures. Dependencies on the enterprise architecture roadmap and on platform changes. Tracking of delivered risk reduction against plan. Reporting to the risk committee in the same terms as the risk register.

**Why it is needed.** Treatment decisions that do not reach a roadmap remain intentions. Linking each initiative to the scenarios it treats also lets the organization see what risk it is buying with each budget line and what remains if a line is cut.

The plan should be honest about delivered reduction. When an initiative completes, the affected scenarios are re-estimated with the new control data; if the expected reduction did not materialize, the plan says so. This feedback improves estimates for the next round and builds credibility with the committee.

<a id="sec_4_5_5"></a>

### 4.5.5 Monitoring and Reporting Risk

**Definition.** Risk monitoring tracks scenarios, treatments, acceptances and key risk indicators; reporting presents them to owners, executives and the board.

**Purpose.** It keeps risk decisions current and governance informed.

**What it includes.** Key risk indicators per scenario, such as phishing-resistant authentication coverage, standing privileged accounts or backup restoration success. Status of treatments and acceptances, including those near expiry or with breached conditions. Changes in the threat landscape relevant to top scenarios. A board view with a few scenarios, their trend and their position against appetite, and a management view with detail.

**Why it is needed.** Boards are increasingly accountable for cyber risk oversight under regulations and governance codes. They need a concise, stable view that shows whether risk is within appetite and moving in the right direction, not lists of findings.

Reports should show change, not only state. A board that sees the same red scenarios every quarter learns nothing; a board that sees which scenarios moved, why, and what decision is needed from it can govern. Each report should end with the decisions requested.

**Example.** The reference retailer’s risk committee received a one-page report each quarter: the eight quantified scenarios with their 90th-percentile annual loss against tolerance, the trend since the last quarter, the treatments delivered, the acceptances expiring in the next quarter and the decisions needed. Every acceptance had an owner at business director level, an expiry of at most 12 months and at least one monitored condition.

> [!WARNING]
>
> ### Common Pitfall
>
> Acceptance by the wrong person. Residual risks are accepted by a security or IT manager who does not own the business objective at risk and cannot weigh it against other business concerns. Require acceptance by the owner of the affected service, with an expiry and monitored conditions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle a high residual risk whose structural fix takes years.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Accept until the fix is delivered | Risk within tolerance; fix funded and scheduled | No interim cost; exposure continues for the whole period |
> | Interim compensating controls plus structural fix | Risk above tolerance; fix slow | Risk within tolerance sooner; temporary controls to build and remove |
> | Avoid by suspending the activity | Risk far above tolerance; activity not essential | Immediate reduction; business impact of stopping |

<a id="sec-risk-worked-example"></a>

## 4.6 Worked Example — Quantifying Ransomware Risk for Store Operations

**Context and constraints.** The FAIR analysis of <a href="#sec-quantifying-cyber-risk">Section 4.2</a> identified ransomware in stores as the largest contributor to the reference retailer’s expected cyber loss. The scenario was specific: an attacker gains access through a phishing-compromised store account or a supplier’s remote-access account, moves laterally to store back-office PCs and servers, and encrypts them, stopping card payments, stock lookup and click-and-collect in a large share of stores. The store sales service’s tolerance was two hours of offline tills before material harm. Earlier work had already segmented payment terminals and introduced phishing-resistant authentication for employees, but supplier remote access, store servers and backup administration still depended on the shared workforce directory. The security architecture practice was asked to recommend one of three investment options to the risk committee, with a budget ceiling of 2.5 million euros over two years.

**Alternatives considered.** The baseline and three options were modelled.

<a id="tbl-4-3"></a>



Table 4.3: Ransomware options modelled: cost and 90th-percentile annual loss

| Option | Main factors affected | Two-year cost (million euros) | 90th-percentile annual loss (million euros) |
|:---|:---|:---|:---|
| Baseline (no change) | — | 0 | 21 |
| A: Endpoint detection and response upgrade with a managed 24×7 service | Susceptibility, response loss | 1.6 | 14 |
| B: Isolated, immutable store backups and a tested two-hour store restore | Productivity and replacement loss | 1.2 | 11 |
| C: Supplier access through the zero trust gateway, store server tiering, separate backup identity domain, plus B | Threat event frequency, susceptibility and loss magnitude | 2.3 | 5 |



**Outcome.** Calibrated estimates came from security operations (attempt frequency and detection rates), store operations and finance (sales lost per store-hour, by day of week), the insurer (claims data for retail ransomware) and the incident response retainer provider (response costs). Baseline threat event frequency was estimated at between 0.5 and 3 attempts a year reaching store systems, with susceptibility between 10% and 35%. The simulation showed that option C reduced the 90th-percentile annual loss from about 21 million to about 5 million euros, within the board’s tolerance of 8 million, while options A and B alone did not reach tolerance. The committee approved option C; option A’s managed service was deferred to the following year’s budget. <a href="#fig-4-6">Figure 4.6</a> shows treatment options for store ransomware and their modelled loss.



<a id="fig-4-6"></a>

![Treatment options for store ransomware and their modelled loss](../../assets/diagrams/rendered/ch04-ransomware-quant.png)

*Figure 4.6: Treatment options for store ransomware and their modelled loss*



**Costs and measures.** Option C cost about 2.3 million euros over two years, against an expected annual loss reduction of about 3.4 million. After delivery, the retailer measured the factors rather than assuming them: all supplier remote access passed through the gateway with per-session approval; store servers were administered only from privileged access workstations; backup administration moved to a separate identity domain; and quarterly restore tests brought a sample store’s back-office systems back in 1 hour 40 minutes. The re-estimated 90th-percentile loss was about 6 million euros, slightly above the modelled 5 million because restore times in the largest stores were longer than assumed. The cyber insurer reduced the ransomware retention after reviewing the evidence.

**Failure scenario.** Six months after delivery, a purple team exercise starting from a compromised supplier laptop found that a monitoring tool installed on every store server still used one shared service account with administrator rights, created years earlier by the supplier and not recorded in the directory analysis because it was a local account. The account was a path around the tiering. The tool’s deployment was changed to per-server managed identities, local accounts were added to the identity path analysis, and the scenario’s susceptibility estimate was raised until the fix was verified. The practice recorded that path analysis based only on the directory had a blind spot, and added local account discovery to the quarterly exposure measurement.

> [!NOTE]
>
> ### Review Checklist — Security Risk Engineering
>
> - □ Risks are written as scenarios linked to services, architecture elements and controls.
> - □ Board appetite is translated into tolerances, thresholds and design rules.
> - □ The scenarios that drive large decisions are quantified with ranges, calibrated estimates and documented assumptions.
> - □ Service threat models are composed at shared components, and their assumptions are validated.
> - □ Crown jewels include control planes, and attack paths to them are analysed and measured.
> - □ Treatment options include avoidance and architectural change, compared on cost, effect and time.
> - □ Every acceptance has a business owner, an expiry and monitored conditions.

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- A risk-based architecture chooses and places controls according to the risks they treat, not according to a checklist or a product catalogue.
- Quantitative methods estimate frequency and magnitude of loss as ranges, which lets the organization judge whether a control is worth its cost.
- Most real attacks cross applications, so threat modelling must also work at system-of-systems scale, with teams owning service models and the practice owning their composition.
- Attackers follow paths from entry points through identities, hosts, networks and applications to crown jewels; analysing those paths shows where controls cut the most risk.
- Each significant scenario ends in a treatment decision, an explicit acceptance of residual risk and monitoring of whether the treatment works.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  What is the difference between asset-based and event-based risk identification, and why does the chapter combine them (<a href="#sec-risk-based-architecture">Section 4.1</a>)?
2.  Where is quantitative risk analysis worth its effort, and what can it answer that qualitative ratings cannot (<a href="#sec-quantifying-cyber-risk">Section 4.2</a>)?
3.  Who should own threat modelling across many systems, and what does the composition of service models add (<a href="#sec-threat-modelling-scale">Section 4.3</a>)?
4.  What are the trade-offs between manual workshops, automated graph analysis and testing for analysing attack paths (<a href="#sec-attack-paths">Section 4.4</a>)?
5.  In the store ransomware example, what blind spot did the purple team exercise reveal in the identity path analysis, and how was it closed (<a href="#sec-risk-worked-example">Section 4.6</a>)?

<a id="sec_4_8"></a>

## 4.8 Further Reading

<!-- library:further-reading ch04 -->

- ISO/IEC 27005:2022. *Guidance on Managing Information Security Risks*.
- Joint Task Force Transformation Initiative. *Guide for Conducting Risk Assessments*. NIST Special Publication 800-30 Revision 1, 2012.
- Freund, J. and Jones, J. *Measuring and Managing Information Risk: A FAIR Approach*, 2nd edition. Elsevier, 2025.
- Hubbard, D. W. and Seiersen, R. *How to Measure Anything in Cybersecurity Risk*, 2nd ed. Wiley,
  2023. 
- Shostack, A. *Threat Modeling: Designing for Security*. Wiley, 2014.
- Tarandach, I. and Coles, M. J. *Threat Modeling: A Practical Guide for Development Teams*. O’Reilly, 2020.
- MITRE. *ATT&CK;: Adversarial Tactics, Techniques and Common Knowledge*. MITRE, current version.

<!-- /library -->

---

← [3. Security Frameworks and Reference Architectures](ch03-security-frameworks-and-reference-architectures.md) · [Contents](../../README.md) · [5. Security Requirements and Control Design](ch05-security-requirements-and-control-design.md) →
