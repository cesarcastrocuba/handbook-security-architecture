← [The Security Architect Role](../front-matter/security-architect-role.md) · [Contents](../../README.md) · [2. The Security Architecture Practice](ch02-security-architecture-practice.md) →

<a id="sec-security-architecture-foundations"></a>

# 1. Security Architecture Foundations

Every organization has a security architecture, whether or not anyone designed it. It is the set of controls that actually exist, where they sit, which risks they treat and how they depend on each other. In most organizations that architecture grew one audit finding, one incident and one product purchase at a time, and nobody can say which business risks it covers and which it leaves open. Security architecture as a discipline replaces that accident with design: it starts from what the business must protect, derives the security services and controls that protect it, places them in the enterprise, solution and software architectures, and keeps the result traceable and measurable. This chapter defines security architecture, places it in the three levels of architecture described by the architecture trilogy, widens the security objectives beyond confidentiality, integrity and availability, sets out the core vocabulary of assets, threats, vulnerabilities and controls, and describes the lifecycle that the rest of the book follows.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Security work is driven by audits, incidents and product renewals rather than by a design.
> - Architects and security specialists use the same words — risk, control, threat — with different meanings.
> - Nobody can show which security controls protect a given business service, or why.
> - A new security architecture role or practice is being set up and needs a shared foundation.
> - Security reviews happen at the end of projects and arrive too late to change the design.

> [!TIP]
>
> ### Key Takeaway
>
> Treat security as an architecture: start from the business attributes that must be protected, derive security services and controls from the risks to them, place those controls deliberately at enterprise, solution and software level, and keep every control traceable to the risk it treats and to the evidence that it works.

<a id="sec-what-security-architecture-is"></a>

## 1.1 What Security Architecture Is

Security architecture is often confused with security products, security policies or security operations. It relates to all three but is none of them. This section defines it, separates it from its neighbours and states what it produces.

<a id="sec_1_1_1"></a>

### 1.1.1 A Definition of Security Architecture

**Definition.** Security architecture is the fundamental organization of the security of a system or an organization: the security services and controls it relies on, their relationships to each other and to the rest of the architecture, and the principles that govern their design and evolution. The definition follows the general definition of architecture in ISO/IEC/IEEE 42010, applied to the security concern.

**Purpose.** It gives security the same discipline as any other architecture concern: explicit decisions, documented structures, traceability to requirements and a lifecycle.

**What it includes.** Security principles and policies that constrain design. Security services, such as identity, key management, logging and detection, offered to many systems. Controls placed in specific components, networks and processes. Trust boundaries and the flows that cross them. The rationale that links each of these to a risk.

**Why it is needed.** Without an architecture, security becomes a collection of controls whose combined effect nobody understands. Gaps appear between products, and duplicated controls cost money without reducing risk.

In practice the definition has a test: for any control in the estate, the architecture can say which risk it treats, which principle or standard requires it, who owns it and what depends on it. Where it cannot, the control is either undocumented architecture or waste, and both are worth finding.

<a id="sec_1_1_2"></a>

### 1.1.2 What Security Architecture Is Not

**Definition.** Security architecture is distinct from security engineering, which implements and configures controls; from security operations, which runs and monitors them; from governance, risk and compliance, which sets policy and checks conformity; and from the security product portfolio.

**Purpose.** Drawing these lines prevents the security architect from becoming a product specialist, an auditor or an operator, and keeps the role focused on design decisions.

**What it includes.** Clear interfaces: architecture defines what a control must achieve and where it sits; engineering decides how; operations runs it and feeds back what it sees; governance decides how much risk is acceptable. Shared artefacts such as the control catalogue and the risk register (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>).

**Why it is needed.** When the security architect owns everything, design work is crowded out by tickets. When nobody owns design, products decide the architecture by default.

The boundaries are not walls. A security architect who never talks to operations designs controls that cannot be run, and one who never talks to governance designs controls that do not satisfy the obligations they were meant to meet. The point is clarity about who decides what, not separation.

<a id="sec_1_1_3"></a>

### 1.1.3 Products, Patterns and Architecture

**Definition.** A security product is one implementation of one or more controls; a security pattern is a reusable solution to a recurring security problem in a context; a security architecture is the arrangement of patterns and controls for a specific organization and its risks.

**Purpose.** The distinction lets architects compare products as interchangeable implementations of a pattern rather than as the design itself.

**What it includes.** Pattern catalogues, such as those described by Kristian Beckers in *Pattern and Security Requirements* and the catalogue in <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">Appendix E</a>. Product selection against the logical security services they implement. Exit plans that show which policies and data live in each product.

**Why it is needed.** Architectures defined by product names age with the products and lock the organization in. Architectures defined by services and patterns survive a change of vendor.

Patterns also make reviews faster. A design that says “external API protected by the standard gateway pattern with token validation and rate limiting” can be checked against the pattern’s known conditions in minutes, while a design that lists three product names needs a full analysis each time.

<a id="sec_1_1_4"></a>

### 1.1.4 Outputs of Security Architecture

**Definition.** The outputs of security architecture are the artefacts and decisions through which it influences the organization.

**Purpose.** Naming the outputs makes the work visible and reviewable.

**What it includes.** Security principles and standards. A catalogue of security services with owners and service levels. Reference architectures and patterns for recurring designs. Security architecture documents for important systems, using the schema in <a href="../appendices/appendix-b-artifact-schemas.md#sec_app_b">Appendix B</a>. Security decision records. Threat models and risk assessments for designs. A security architecture roadmap.

**Why it is needed.** A practice that produces only reviews and advice is invisible and hard to fund. Explicit outputs can be reused, measured and improved.

Each output has a reader. Principles and standards serve delivery teams; the services catalogue serves platform and product owners; reference architectures serve solution architects; roadmaps and risk statements serve executives and the board. An output without a reader is a candidate for removal.

<a id="sec_1_1_5"></a>

### 1.1.5 Principles of Secure Design

**Definition.** Principles of secure design are general rules that guide security decisions across designs, such as least privilege, defence in depth, secure by default, fail securely, complete mediation, separation of duties, economy of mechanism and minimizing the attack surface.

**Purpose.** They make many small design decisions consistent without a review for each.

**What it includes.** A short list of principles adopted by the organization, each with a rationale and implications, in the format of enterprise principles (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>). Mapping of principles to patterns and standards. Recognition of the tensions between principles, such as defence in depth against economy of mechanism.

**Why it is needed.** Principles that are only quoted in slides do not change designs. Principles with implications and examples become a tool that teams use without the architect present.

Principles also need an owner and a review cycle. A principle such as “no standing privileged access” will meet exceptions — emergency access, legacy systems — and the exception process (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>) is where the organization learns whether the principle is realistic or needs refinement.

**Example.** The reference retailer’s security architecture before the programme described in this book consisted of a list of 27 security products, a policy set inherited from an earlier audit and no catalogue of security services. The first output of its new practice was a one-page statement of nine security principles and a catalogue of the eight shared security services that the *Enterprise Architecture Handbook* introduces in [Section 15.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-sabsa). Mapping the 27 products to those services showed that four services were covered by two or three overlapping products each, while secrets management and data discovery had no product and no owner at all.

> [!WARNING]
>
> ### Common Pitfall
>
> The product diagram. The “security architecture” is a picture of the firewalls, gateways and agents the organization owns. It shows what was bought, not what must be protected or why. Describe the security services and controls first, then show which products implement them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to place the security architecture function.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Inside the architecture practice | Architecture practice is established; design integration matters most | Security part of every design; may lose closeness to operations |
> | Inside the security function | Strong CISO organization; compliance-driven | Close to risk and operations; risk of late, separate reviews |
> | Dual reporting | Large organization with both functions mature | Best integration; needs clear decision rights |

<a id="sec-security-three-levels"></a>

## 1.2 Security at Enterprise, Solution and Software Level

The architecture trilogy distinguishes enterprise, solution and software architecture by scope and time horizon. Security architecture exists at each of the three levels, with different questions, artefacts and partners, and many security failures happen at the boundary between levels. <a href="#fig-1-1">Figure 1.1</a> shows security architecture at enterprise, solution and software level.



<a id="fig-1-1"></a>

![Security architecture at enterprise, solution and software level](../../assets/diagrams/rendered/ch01-three-levels.png)

*Figure 1.1: Security architecture at enterprise, solution and software level*



<a id="sec_1_2_1"></a>

### 1.2.1 Enterprise Security Architecture

**Definition.** Enterprise security architecture sets the security direction for the whole organization: risk appetite translated into principles, shared security services, control frameworks, target states and roadmaps.

**Purpose.** It makes security decisions once for the enterprise instead of once per project.

**What it includes.** Security principles, policies and standards. The security services catalogue. The common control framework that maps obligations to controls (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). The zero trust and resilience strategies. Security views in the enterprise repository. The security roadmap.

**Why it is needed.** Each project that chooses its own identity provider, encryption approach or logging stack adds cost and gaps. The *Enterprise Architecture Handbook* places this work in the enterprise landscape in [Chapter 15](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk); this book provides the security design depth.

Enterprise security architecture also decides what not to standardize. Mandating one product for every case slows teams where the risk is low; leaving everything open multiplies technologies where the risk is high. The art is to standardize the services and interfaces that carry most risk and leave the rest to solution teams.

<a id="sec_1_2_2"></a>

### 1.2.2 Solution Security Architecture

**Definition.** Solution security architecture applies enterprise security direction to one solution that spans several systems and teams, deciding trust boundaries, flows, controls and residual risks for that solution.

**Purpose.** It ensures that each solution uses the shared services correctly and adds the specific controls its risks require.

**What it includes.** A threat model of the solution. Trust boundaries and data flows with classifications. Selection of shared services and patterns. Solution-specific controls and their placement. Security requirements in the solution’s requirements set. A residual risk statement for the owner.

**Why it is needed.** Enterprise standards cannot anticipate every solution. The *Solutions Architecture Handbook* covers the security of one solution in [Chapter 13](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_ch_13); this book provides the deeper treatment of each area that chapter introduces.

The solution level is also where most security trade-offs become concrete: latency against inspection, usability against authentication strength, cost against redundancy. The solution security architect records these trade-offs as decisions so that later reviewers understand why a control was placed, weakened or omitted.

<a id="sec_1_2_3"></a>

### 1.2.3 Software Security Architecture

**Definition.** Software security architecture is the security of the internal structure of one system: how its modules handle input, identity, authorization, secrets and data, and how its code and dependencies are kept secure.

**Purpose.** It turns solution-level controls into code-level designs that developers can implement and test.

**What it includes.** Component-level threat models, authorization enforcement points in the code, input-handling and data-protection designs, dependency and build security. The *Software Architecture Handbook* covers secure software design in [Chapter 18](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-secure-software-design), and the *Secure Software Delivery Handbook* covers how such software is built, verified and shipped.

**Why it is needed.** A solution design that assumes “the service checks authorization” is only as strong as the code that does it. Many breaches exploit the gap between the intended control and its implementation.

Software-level decisions are numerous and small, so they are governed mostly through standards, libraries and paved roads rather than through individual reviews. The security architect’s job at this level is to make the secure way the easy way and to review only what departs from it.

<a id="sec_1_2_4"></a>

### 1.2.4 Seams Between Levels

**Definition.** Seams are the hand-offs between levels where a security decision made at one level must be implemented or respected at another.

**Purpose.** Making seams explicit prevents controls from falling between levels.

**What it includes.** Typical seams: enterprise standards that solutions must apply; shared services that solutions consume and software integrates; solution trust boundaries that software must enforce; software-level findings that change enterprise risk. A RACI for each seam, consistent with the roles in the Security Architect Role chapter.

**Why it is needed.** “Somebody else’s control” is a common root cause. The enterprise assumes the solution enforces tenant isolation; the solution assumes the platform does; the platform assumes the application does.

Seam reviews are cheap and productive. A one-hour session that walks one end-to-end flow — for example a refund from the store tool to the payment provider — and asks at each hop which control applies and who owns it regularly finds gaps that separate reviews at each level miss.

<a id="sec_1_2_5"></a>

### 1.2.5 The Two Trilogies

**Definition.** The two trilogies are the architecture trilogy (enterprise, solutions and software architecture) and the security trilogy (security architecture, secure software delivery, and detection and incident response), which divide the security body of knowledge between them.

**Purpose.** The division tells the reader where each topic is treated and avoids repetition.

**What it includes.** The architecture books place security in each level of architecture. This book designs security in depth. The *Secure Software Delivery Handbook* builds and ships secure software. The *Detection and Incident Response Handbook* operates security under attack. Cross-references always follow this book’s own treatment.

**Why it is needed.** Security spans design, delivery and operations. A reader who knows which book covers which part can follow a topic from strategy to code to incident without gaps.

For readers, the division also suggests a path. An architect new to security can read Part I of this book, then the security chapter of the architecture book for their level, then the chapters of this book and its siblings that match their current problem, rather than reading every book from start to finish.

**Example.** In the reference retailer, the security of the online checkout was decided at three levels: the enterprise required tokenization of card data and the shared identity provider; the checkout solution placed the tokenization service and the trust boundary with the payment provider; the Order service implemented authorization of order access by customer and by store. A seam review found that refunds were authorized in the solution design but not enforced in the code of one store tool. The fix took two days in code; finding it had required a walk through the whole flow, which no single review at one level had done.

> [!WARNING]
>
> ### Common Pitfall
>
> Security architecture at one level only. An enterprise security team writes standards that no solution reads, or solution architects design controls that the code never implements. Assign an owner to each seam and check implementation at the level below.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to staff security architecture across levels.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central security architects for all levels | Small organization | Consistent; becomes a bottleneck as delivery grows |
> | Enterprise security architects plus security champions in teams | Many product teams | Scales; champions need training and time |
> | Security architects embedded per domain | Large, federated organization | Close to delivery; needs strong central standards |

<a id="sec-security-objectives"></a>

## 1.3 Security Objectives Beyond Confidentiality, Integrity and Availability

Confidentiality, integrity and availability remain the core security objectives, but they do not cover everything an organization needs from its security architecture. Authenticity, accountability, privacy, resilience and safety are objectives in their own right, with their own controls and their own trade-offs. <a href="#fig-1-2">Figure 1.2</a> shows security objectives traced through business attributes.



<a id="fig-1-2"></a>

![Security objectives traced through business attributes](../../assets/diagrams/rendered/ch01-objectives.png)

*Figure 1.2: Security objectives traced through business attributes*



<a id="sec_1_3_1"></a>

### 1.3.1 Confidentiality, Integrity and Availability Revisited

**Definition.** Confidentiality is the property that information is not disclosed to unauthorized parties; integrity, that it is not altered in an unauthorized or undetected way; availability, that it is accessible and usable when needed by authorized parties.

**Purpose.** These three properties remain the backbone of security requirements and of most control frameworks, including <span data-source="iso-iec-27001">ISO/IEC 27001</span>.

**What it includes.** Precise definitions per asset, because “integrity” of a price list, of an order and of an audit log require different controls. Targets: classification levels for confidentiality, acceptable error and detection time for integrity, service levels and impact tolerances for availability.

**Why it is needed.** Used loosely, the triad becomes a checklist: every system is “high, high, high”. Used precisely, it drives different designs for different assets.

Precision also exposes conflicts. Strong confidentiality controls such as encryption with customer-held keys can reduce availability if the keys become unreachable; strict integrity checks can block legitimate transactions. Naming the objective per asset lets the architect see and decide these conflicts instead of discovering them in production.

<a id="sec_1_3_2"></a>

### 1.3.2 Authenticity, Non-Repudiation and Accountability

**Definition.** Authenticity is the property that an entity is what it claims to be; non-repudiation, that an entity cannot credibly deny an action it took; accountability, that actions can be traced to the entity responsible.

**Purpose.** These objectives support trust in transactions, fraud prevention and regulatory obligations such as audit trails of privileged actions.

**What it includes.** Strong authentication of subjects (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Signatures on documents, artefacts and messages. Tamper-evident audit logs (the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-telemetry-retention-integrity)). Unique identities instead of shared accounts.

**Why it is needed.** Many disputes and investigations fail not because data was lost but because nobody can prove who changed a price, approved a refund or deployed a change.

Accountability depends on identity design. Shared store accounts, service accounts used by people and generic administrator logins make every log entry ambiguous. The identity chapters of Part II are therefore as much about accountability as about access control.

<a id="sec_1_3_3"></a>

### 1.3.3 Privacy as a Distinct Objective

**Definition.** Privacy is the protection of individuals’ rights and interests in the processing of their personal data, which goes beyond confidentiality to cover purpose limitation, minimization, transparency and individual rights.

**Purpose.** It makes privacy requirements visible in architecture rather than leaving them to legal review.

**What it includes.** Privacy objectives such as unlinkability, transparency and intervenability, as used in privacy engineering (<a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a>). Data minimization and retention by design. Support for data-subject rights.

**Why it is needed.** A perfectly confidential system can still violate privacy, for example by collecting more data than needed or by keeping it forever.

Privacy objectives often change the architecture more than confidentiality does: they decide whether a field is collected at all, how long a record lives, whether analytics run on pseudonymized data and how a deletion request reaches every copy. Treating privacy as part of confidentiality hides these decisions.

<a id="sec_1_3_4"></a>

### 1.3.4 Resilience and Safety

**Definition.** Cyber resilience is the ability to anticipate, withstand, recover from and adapt to adverse conditions, stresses and attacks on systems that depend on cyber resources, as defined in <span data-source="nist-sp-800-160v2r1">NIST SP 800-160 Volume 2</span>. Safety is freedom from unacceptable risk of physical harm.

**Purpose.** Resilience accepts that some attacks will succeed and designs for continued operation and recovery; safety matters wherever digital systems control physical processes.

**What it includes.** Impact tolerances for important business services. Recovery designs such as immutable backups and clean rooms (<a href="ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">Chapter 21</a>). Safety considerations for warehouse automation, cold chain and store equipment (<a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a>).

Each objective asks a different question of an asset, and each calls for different controls, as the table summarizes.

<a id="tbl-1-1"></a>



Table 1.1: The security objectives, the question each answers and typical controls

| Objective | Question it answers | Typical controls | Retail example |
|:---|:---|:---|:---|
| Confidentiality | Who may read it? | Classification, access control, encryption | Customer profiles |
| Integrity | Can it be changed without detection? | Signatures, change control, reconciliation | Price lists and orders |
| Availability | Is it there when needed, within tolerance? | Redundancy, capacity, recovery | Store tills and online ordering |
| Authenticity and accountability | Who did it, and can they deny it? | Strong authentication, unique identities, tamper-evident logs | Refunds approved in stores |
| Privacy | Is personal data used only as people expect? | Minimization, retention, data-subject rights | Loyalty programme data |
| Resilience and safety | Can the service recover, and can it harm anyone? | Immutable backups, clean rooms, safety interlocks | Cold chain and warehouse automation |



**Why it is needed.** Prevention alone fails eventually. An architecture judged only on prevention has no answer to ransomware that gets through.

Resilience changes the questions a review asks. Instead of only “how do we stop this attack?”, it adds “how far can it spread?”, “how fast do we know?” and “how do we restore a trustworthy state?”. Safety adds a further question for cyber-physical systems: “what is the safe state when a control fails?”

<a id="sec_1_3_5"></a>

### 1.3.5 Business Attributes as Security Objectives

**Definition.** Business attributes, as used in SABSA, express security objectives in business terms — such as available, accurate, auditable, private, compliant or trusted — each with a definition and a measurable target for a given business service.

**Purpose.** They let the business state what it needs without choosing technical controls.

**What it includes.** An attribute taxonomy and a profile per important business service (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>). Measures and targets per attribute. Traceability from attributes to risks and controls.

**Why it is needed.** Business owners cannot rank “integrity high” against “availability high”. They can rank “no wrong price charged at the till” against “online ordering back within 4 hours”.

Attribute profiles are also a communication tool. They give the security architect a way to discuss priorities with business owners in their language, and they give auditors a traceable link from business need to control, which most control frameworks ask for but few organizations can show.

**Example.** For its online ordering service the reference retailer profiled six attributes: available (impact tolerance of 4 hours), accurate (no order accepted at a wrong price), confidential (customer and payment data), private (data used only for the stated purposes), auditable (all price and refund changes attributable) and recoverable (restore to a known good state within the tolerance after a destructive attack). The profile replaced a rating of “high” for all three classic objectives and immediately showed that accuracy and recoverability, not confidentiality, drove most of the missing controls.

> [!WARNING]
>
> ### Common Pitfall
>
> High, high, high. Every system is rated high for confidentiality, integrity and availability, so the ratings drive no decision. Define each objective per asset in business terms, with a target, and accept that most systems are not high on everything.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to express security objectives for a service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | CIA ratings per system | Small estate; compliance-led | Simple; weak link to business needs |
> | Business attributes profile per service | Important services; mature practice | Business-traceable; takes facilitation time |
> | Requirements from a verification standard | Applications with a known risk level | Concrete and testable; little business context |

<a id="sec-security-vocabulary"></a>

## 1.4 Assets, Threats, Vulnerabilities and Controls

Architects and security specialists often use the same words with different meanings. This section fixes the vocabulary used throughout the book, consistent with ISO/IEC 27000 and NIST usage, and shows how the terms combine into risk. <a href="#fig-1-3">Figure 1.3</a> shows threat actors, threats, vulnerabilities, assets, controls and risk.



<a id="fig-1-3"></a>

![Threat actors, threats, vulnerabilities, assets, controls and risk](../../assets/diagrams/rendered/ch01-vocabulary.png)

*Figure 1.3: Threat actors, threats, vulnerabilities, assets, controls and risk*



<a id="sec_1_4_1"></a>

### 1.4.1 Assets and Their Value

**Definition.** An asset is anything of value to the organization that needs protection: information, services, software, hardware, people and their skills, and intangibles such as reputation.

**Purpose.** Assets are the starting point of every risk assessment: without knowing what has value, there is nothing to protect or to prioritize.

**What it includes.** An asset inventory linked to the enterprise architecture repository, with owners, classifications and dependencies. Primary assets (business processes and information) and supporting assets (the systems, networks and suppliers they depend on). Value expressed through business impact.

**Why it is needed.** Organizations routinely protect the server and forget the data export that leaves it every night. Asset modelling from business services down finds the supporting assets that matter.

Asset value is rarely a single number. The same customer database has value for operations, for marketing, for regulators and for criminals, and each perspective suggests different controls. Recording the impact of loss of confidentiality, integrity and availability separately keeps those perspectives visible.

<a id="sec_1_4_2"></a>

### 1.4.2 Threats and Threat Actors

**Definition.** A threat is a potential cause of an unwanted incident; a threat actor is the person, group or system that may cause it, with a capability, motivation and opportunity.

**Purpose.** Understanding threats lets architects design for the attacks that are likely rather than for all conceivable ones.

**What it includes.** Threat actor profiles relevant to the sector, such as financially motivated groups running ransomware and card fraud for retail. Threat techniques catalogued in <span data-source="mitre-attack">MITRE ATT&CK;</span>. Non-malicious threats: errors, failures and natural events. Threat intelligence from the *Detection and Incident Response Handbook*.

**Why it is needed.** A design that ignores the most likely threat actor protects the wrong things. A retailer faces card-skimming scripts and credential stuffing every day, and nation-state espionage rarely.

Threat actor profiles should be short and current. A one-page profile per relevant actor — objectives, typical techniques, recent activity in the sector — is more useful to designers than a long generic threat catalogue, and it gives the threat intelligence function of security operations a clear product to maintain.

<a id="sec_1_4_3"></a>

### 1.4.3 Vulnerabilities and Weaknesses

**Definition.** A vulnerability is a weakness of an asset or control that can be exploited by a threat; a weakness is the underlying flaw type, such as those catalogued in the Common Weakness Enumeration.

**Purpose.** Vulnerabilities connect threats to assets: no vulnerability, no exploitation.

**What it includes.** Technical vulnerabilities in software and configuration. Design weaknesses, such as missing authorization checks or flat networks. Process weaknesses, such as missing access reviews. People weaknesses, such as susceptibility to phishing.

**Why it is needed.** Architecture decides most design weaknesses. A flat network or a shared administrator account is a vulnerability that no patch fixes.

Design weaknesses are also the most expensive to fix later. A missing patch can be applied in hours; a network without segmentation or an application without an authorization model takes months to change. This is the economic argument for involving security architecture early.

<a id="sec_1_4_4"></a>

### 1.4.4 Controls and Security Services

**Definition.** A control is a measure that modifies risk, and a security service is a set of controls offered as a reusable capability to many systems.

**Purpose.** Controls are the architect’s instruments; services are how they are delivered at scale.

**What it includes.** Control types: preventive, detective, corrective, deterrent, recovery and compensating (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). Control layers: people, process, technology. Security services such as identity, key management, logging and vulnerability management. Mapping of controls to the risks they treat.

The control types differ in when they act relative to an incident, as the table shows with retail examples.

<a id="tbl-1-2"></a>



Table 1.2: Control types by when they act, with retail examples

| Control type | When it acts | Purpose | Retail example |
|:---|:---|:---|:---|
| Preventive | Before | Stop the event from happening | Phishing-resistant sign-in for staff |
| Detective | During | Reveal that the event is happening | Alerts on unusual refund patterns |
| Corrective | After | Limit damage and restore the correct state | Revoking a compromised account’s sessions |
| Deterrent | Before | Discourage the attempt | Visible monitoring at self-checkouts |
| Recovery | After | Restore the service | Restoring order services from immutable backups |
| Compensating | Instead | Reduce risk where the preferred control is not possible | Extra monitoring around a legacy system that cannot use single sign-on |



**Why it is needed.** Controls chosen without reference to risk become a collection; controls grouped into services become an architecture.

The same control can serve several risks, and the same risk usually needs several controls. A many-to-many mapping between risks and controls, kept in the common control framework, is what lets the architect remove a control without opening a gap and add one without duplicating another.

<a id="sec_1_4_5"></a>

### 1.4.5 Risk as the Combination

**Definition.** Risk is the effect of uncertainty on objectives, usually expressed as a combination of the likelihood of an event and its consequences.

**Purpose.** Risk is the common currency for comparing threats, choosing controls and deciding what to accept.

**What it includes.** Qualitative and quantitative expressions of risk (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Inherent risk, before controls, and residual risk, after them. Risk owners who accept residual risk. The link to enterprise risk management described in the *Enterprise Architecture Handbook*.

**Why it is needed.** Without risk, every control looks necessary and every gap looks critical. Risk lets the architect say which gap to close first and which to accept.

Risk is also the language of the board. Expressing security in terms of the likelihood and impact of losing an important business service, rather than in counts of findings or controls, lets executives compare security investment with other investments and decide consciously what to accept.

**Example.** For store payments, the reference retailer modelled the asset (cardholder data in transit from payment terminals), the threat (organized groups installing memory-scraping malware on store systems), the vulnerability (store systems on the same network as payment terminals) and the controls (point-to-point encryption at the terminal, segmentation, endpoint detection). The residual risk after these controls was accepted by the chief financial officer as the risk owner, with a review date and a condition: the acceptance lapsed if endpoint detection coverage in stores fell below 98%.

> [!WARNING]
>
> ### Common Pitfall
>
> Vulnerability lists mistaken for risk assessments. A scan with thousands of findings is presented as the organization’s risk. Findings are vulnerabilities; risk needs assets, threats and consequences. Rank findings by the risk to the assets they expose.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the starting point of security analysis.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Asset-driven | Clear important services and data | Business-aligned; may underweight new attack techniques |
> | Threat-driven | Active threat actors in the sector | Realistic priorities; needs threat intelligence |
> | Control-driven (gap against a framework) | Compliance deadline | Fast and auditable; may miss business-specific risks |

<a id="sec-security-lifecycle"></a>

## 1.5 The Security Architecture Lifecycle

Security architecture is not a document produced once. It follows a lifecycle from strategy to design, implementation, operation and evolution, and each stage hands information to the next and back. This section describes the lifecycle used throughout the book. <a href="#fig-1-4">Figure 1.4</a> shows the security architecture lifecycle.



<a id="fig-1-4"></a>

![The security architecture lifecycle](../../assets/diagrams/rendered/ch01-lifecycle.png)

*Figure 1.4: The security architecture lifecycle*



<a id="sec_1_5_1"></a>

### 1.5.1 Strategy and Context

**Definition.** The strategy stage establishes the business context, risk appetite, obligations and security principles that frame all later design.

**Purpose.** It ensures that security architecture starts from what the business needs and can afford.

**What it includes.** Business drivers and important business services. Risk appetite statements (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Regulatory and contractual obligations (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>). Security principles and target profiles (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>). A view of the threat landscape.

**Why it is needed.** Design that starts without context optimizes for the wrong goals and cannot justify its cost.

The strategy stage should be short and repeated. A yearly refresh of drivers, appetite, obligations and threats, documented on a few pages and approved by the risk committee, is enough to steer design; a multi-month strategy exercise produces documents that are out of date before design starts.

<a id="sec_1_5_2"></a>

### 1.5.2 Design

**Definition.** The design stage turns context into security services, patterns, controls and their placement, at enterprise, solution and software level.

**Purpose.** It produces the decisions and artefacts that implementation follows.

**What it includes.** Threat models and risk assessments. Security requirements (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). Security architecture documents and decision records. Selection of patterns and shared services. Placement of controls on trust boundaries.

**Why it is needed.** Controls placed without design are placed where they are easiest, not where they are needed.

Design artefacts should be proportionate. A low-risk internal tool needs a short checklist against standards; an important business service needs a full threat model, a security architecture document and decision records. The triage rule that decides the depth is itself part of the design stage.

<a id="sec_1_5_3"></a>

### 1.5.3 Implementation and Assurance

**Definition.** Implementation is where engineering and delivery teams build and configure the controls; assurance is the evidence that they were built as designed and work as intended.

**Purpose.** It closes the gap between the intended architecture and the real one.

**What it includes.** Security requirements in backlogs and pipelines, covered in depth by the [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirements-backlog). Configuration baselines and policy as code. Security testing and reviews. Evidence collected automatically where possible (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>).

**Why it is needed.** Designs that are never verified drift from reality within months.

Assurance is most effective when it is continuous and automated: configuration checks against baselines, tests in pipelines, policy as code at deployment. Periodic manual assessments then focus on what automation cannot see, such as business logic and the combination of controls.

<a id="sec_1_5_4"></a>

### 1.5.4 Operation and Feedback

**Definition.** Operation is the running of controls in production, and feedback is the flow of what operations learns back into design.

**Purpose.** It makes the architecture learn from incidents, detections and failures.

**What it includes.** Telemetry that each design must produce for detection. Incident findings that change controls. Control effectiveness measures. The [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage) describes the operating side; this book defines what the design must provide to it.

**Why it is needed.** An architecture that does not produce telemetry cannot be defended, and one that ignores incidents repeats them.

Feedback also flows from operations to strategy. A pattern of incidents in one area, such as repeated credential abuse, may change the risk appetite or the priorities of the roadmap, not only the design of one control.

<a id="sec_1_5_5"></a>

### 1.5.5 Evolution

**Definition.** Evolution is the planned change of the security architecture over time, in response to new threats, technologies, regulation and business change.

**Purpose.** It keeps the architecture current and pays down security architecture debt.

**What it includes.** Security roadmaps and investment cases (<a href="ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">Chapter 23</a>). Technology lifecycle management, such as the move to post-quantum cryptography (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>). Reviews after acquisitions and major incidents. Retirement of controls that no longer treat a risk.

**Why it is needed.** Threats and technology change faster than most architectures. Without planned evolution, today’s controls become tomorrow’s legacy.

Evolution also includes retirement. Controls are rarely removed, even when the risk they treated is gone or another control covers it. A yearly review of the control catalogue that asks “which risk does this still treat?” frees budget and reduces complexity.

**Example.** The reference retailer adopted the lifecycle with explicit hand-offs: a yearly strategy refresh with the risk committee, design reviews by the security design authority, assurance evidence from pipelines, a monthly feedback session with security operations on incidents and detections, and a three-year roadmap reviewed every quarter. The monthly feedback session produced the most changes in the first year: 11 design changes came from incidents and detections, against 4 from audits.

> [!WARNING]
>
> ### Common Pitfall
>
> The lifecycle that stops at design. Security architects approve designs and never see what was built or how it behaved in production. Make assurance evidence and operational feedback inputs to the design authority, not optional reports.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how security architecture engages with delivery.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Stage gates with formal reviews | Regulated, project-based delivery | Clear evidence; slow and late |
> | Continuous engagement with guardrails | Product teams with frequent releases | Early influence; needs automation and champions |
> | Risk-tiered mix | Varied portfolio | Effort where risk is; needs a triage rule |

<a id="sec-foundations-worked-example"></a>

## 1.6 Worked Example — Scoping Security Architecture for the Retailer

**Context and constraints.** After a year in which the reference retailer faced a card-skimming script on a marketing page, a credential-stuffing campaign against customer accounts and a failed audit of privileged access, the board asked the chief information security officer for a security architecture rather than another list of projects. The retailer had about 150 applications, 180 stores, a primary cloud provider with a data-centre exit under way, an acquisition of a regional competitor in preparation and six important business services with impact tolerances. The security team had 14 people, mostly in operations; there was no security architect.

**Alternatives considered.** Three ways to scope the work were compared.

<a id="tbl-1-3"></a>



Table 1.3: Options considered for scoping the security architecture work

| Option | Scope | Main drawback |
|:---|:---|:---|
| Framework gap assessment | All <span data-source="iso-iec-27001">ISO/IEC 27001</span> controls across the estate | Months of assessment before any design; no business priority |
| Project-by-project security reviews | Only new projects | Leaves the existing estate, where the incidents happened, untouched |
| Business-service-driven scoping | The six important business services and their supporting assets first | Uneven coverage of less important systems in year one |



**Outcome.** The retailer chose business-service-driven scoping. Two security architects were hired into the architecture practice, with a dotted line to the chief information security officer. In the first quarter they profiled the six important business services with business attributes, traced 412 supporting assets in the enterprise repository, and ran threat models for online ordering and store sales. The result was a catalogue of eight shared security services, nine principles, a first common control set mapped to <span data-source="pci-dss-4-0-1">PCI DSS</span>, ISO/IEC 27001 and the <span data-source="eu-directive-2022-2555">NIS2</span> obligations of an important entity, and a three-year roadmap whose first items were tokenization, phishing-resistant authentication and payment-page script control. The architecture was reviewed by the board’s risk committee every six months. <a href="#fig-1-5">Figure 1.5</a> shows the reference retailer’s security architecture scope.



<a id="fig-1-5"></a>

![The reference retailer’s security architecture scope](../../assets/diagrams/rendered/ch01-retailer-scope.png)

*Figure 1.5: The reference retailer’s security architecture scope*



**Costs and measures.** The first year cost the two architect positions, about 30 days of business owners’ time for the attribute profiles and threat models, and no new products: the first roadmap items were funded from existing budgets that had been planned for product renewals. The practice tracked four measures, reported to the risk committee: the share of important business services with a current threat model (from none to six of six), the share of supporting assets with an owner and a classification (from 38% to 91%), the number of security services with an owner and a service level (from three to eight) and the number of open high risks without a treatment decision (from 17 to 2).

**Failure scenario.** Six months in, a review showed that the store tools used by the customer service team, which were not part of any important business service, held exports of customer data with weak access control. The scoping had excluded them because their business criticality was low, although their data sensitivity was high. The practice added data sensitivity as a second scoping criterion beside business criticality, which brought 23 additional applications into scope.

> [!NOTE]
>
> ### Review Checklist — Security Architecture Foundations
>
> - □ Security architecture has a defined scope, owner and place in the organization.
> - □ Security services and controls are described independently of the products that implement them.
> - □ Each seam between enterprise, solution and software level has an owner.
> - □ Security objectives are defined per business service, in business terms, with targets.
> - □ Assets, threats, vulnerabilities, controls and risks are used with one shared vocabulary.
> - □ The lifecycle includes assurance evidence and feedback from operations.
> - □ Scoping considers both business criticality and data sensitivity.

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Security architecture is related to security products, policies and operations but is none of them; it describes security services and controls independently of the products that implement them.
- Security architecture exists at enterprise, solution and software level, with different questions and artefacts, and many failures happen at the seams between levels.
- Confidentiality, integrity and availability remain core objectives, but authenticity, accountability, privacy, resilience and safety are objectives in their own right.
- Assets, threats, vulnerabilities and controls are used in a shared vocabulary consistent with ISO/IEC 27000 and NIST, and they combine into risk.
- Security architecture follows a lifecycle from strategy to design, implementation, operation and evolution, with information handed forward and back.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  Why is security architecture not the same as a set of security products, policies or operations, and what does it produce instead (<a href="#sec-what-security-architecture-is">Section 1.1</a>)?
2.  What questions does security architecture answer at enterprise, solution and software level, and why do failures cluster at the seams between them (<a href="#sec-security-three-levels">Section 1.2</a>)?
3.  When is a business attributes profile per service a better way to express security objectives than CIA ratings per system (<a href="#sec-security-objectives">Section 1.3</a>)?
4.  What are the strengths and limits of starting security analysis from assets, from threats or from a control framework (<a href="#sec-security-vocabulary">Section 1.4</a>)?
5.  In the retailer’s scoping work, why did customer service tools with exports of customer data fall outside the first scope, and which second scoping criterion fixed the gap (<a href="#sec-foundations-worked-example">Section 1.6</a>)?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- Sherwood, J., Clark, A. and Lynas, D. *Enterprise Security Architecture: A Business-Driven Approach*. CRC Press, 2005.
- National Institute of Standards and Technology. *The NIST Cybersecurity Framework (CSF) 2.0*. NIST CSWP 29, 2024.
- ISO/IEC 27001:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Management Systems — Requirements*.
- Ross, R., Winstead, M. and McEvilley, M. *Engineering Trustworthy Secure Systems*. NIST Special Publication 800-160 Volume 1 Revision 1, 2022.
- Johnsson, D. B., Deogun, D. and Sawano, D. *Secure by Design*. Manning, 2019.

<!-- /library -->

---

← [The Security Architect Role](../front-matter/security-architect-role.md) · [Contents](../../README.md) · [2. The Security Architecture Practice](ch02-security-architecture-practice.md) →
