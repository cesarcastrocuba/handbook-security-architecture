← [9. Workload and Machine Identity](ch09-workload-and-machine-identity.md) · [Contents](../../README.md) · [11. Network Security Architecture](ch11-network-security-architecture.md) →

<a id="sec-zero-trust-architecture"></a>

# 10. Zero Trust Architecture in Depth

Zero trust is easy to state and hard to build. The principle — no implicit trust from network location or ownership, and an explicit decision for every access to a resource — fits on one line. The architecture behind it does not. Someone must decide which signals feed each decision, where the decision is taken, where it is enforced, what happens when a signal is missing or a decision point is unreachable, and how hundreds of access policies are written, tested and changed without locking out the business. This chapter treats zero trust as an architecture, not as a strategy or a product: its logical components and policy decisions, the maturity models used to plan it, device trust and posture, the network access models that implement it, and the migration from perimeter-based designs. It closes Part II, which has already established the identities, authorization models and workload identities on which every zero trust decision depends.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A zero trust programme has a strategy and a maturity target but no agreed logical architecture.
> - Different teams buy access gateways, device agents and identity-aware proxies that do not share policies or signals.
> - Access policies live in many consoles, are not versioned and cannot be tested before a change.
> - Nobody can say what happens to store or warehouse operations when the policy service is unreachable.
> - Auditors or regulators ask how access decisions are taken, logged and reviewed.

> [!TIP]
>
> ### Key Takeaway
>
> Separate the decision from its enforcement: one logical policy decision service, fed by explicit signals and governed as code, and many enforcement points placed as close to each resource as its deployment allows. Decide in advance, per resource, whether a missing signal or an unreachable decision point fails open or closed, and log every decision so that detection and audit can use it.

<a id="sec-zt-logical-components"></a>

## 10.1 Logical Components and Policy Decisions

A zero trust architecture has a small number of logical roles: something decides, something enforces and many things inform the decision. Naming those roles, and keeping them separate even when one product plays several of them, is what turns a collection of access tools into an architecture that can be reasoned about, tested and audited. <a href="#fig-10-1">Figure 10.1</a> shows logical components of a zero trust architecture.



<a id="fig-10-1"></a>

![Logical components of a zero trust architecture](../../assets/diagrams/rendered/ch10-zt-components.png)

*Figure 10.1: Logical components of a zero trust architecture*



<a id="sec_10_1_1"></a>

### 10.1.1 The Zero Trust Logical Model

**Definition.** The zero trust logical model, as set out in NIST Special Publication 800-207, *Zero Trust Architecture*, divides access control into a control plane, where a policy decision point decides whether a subject may access a resource, and a data plane, where a policy enforcement point lets the session through or blocks it. The decision point has two parts: the policy engine, which takes the decision, and the policy administrator, which carries it out by setting up or tearing down the session.

**Purpose.** The model gives architects a shared vocabulary that is independent of products, so that designs from different teams and vendors can be compared and combined.

**What it includes.** The subject: a user, a device, a workload or an AI agent acting for one of them (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). The resource: an application, an API, a data set or a device. The policy engine, the policy administrator and the policy enforcement point. The supporting systems that feed the engine with signals, described in <a href="#sec_10_1_4">Section 10.1.4</a>. A trust boundary drawn around each enforcement point and the resource behind it, which <span data-source="nist-sp-800-207">NIST SP 800-207</span> calls an implicit trust zone and which the design keeps as small as possible.

**Why it is needed.** Without the model, zero trust designs describe products rather than responsibilities. Two gateways that each decide and enforce with their own policies produce two inconsistent answers to the same access request, and nobody can say which one is authoritative.

The security chapter of the *Solutions Architecture Handbook* introduces zero trust and segmentation for one solution in [Section 13.4.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_4_1), and the *Enterprise Architecture Handbook* treats zero trust as a multi-year enterprise strategy in [Section 15.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-zero-trust). This chapter goes one level deeper, into the components and decisions that both of them assume.

<a id="sec_10_1_2"></a>

### 10.1.2 The Policy Engine and the Trust Algorithm

**Definition.** The policy engine is the component that evaluates an access request against policy and signals and returns a decision: grant, deny or grant with conditions such as step-up authentication or read-only access. The rules and logic it applies are its trust algorithm.

**Purpose.** It concentrates the decision in one place, so that the same request receives the same answer wherever it arrives and every decision can be explained afterwards.

**What it includes.** Inputs: the access request itself (subject, resource, action), subject attributes and entitlements, device identity and posture, resource sensitivity, behaviour and threat signals, and time and location. A choice between criteria-based evaluation, in which every listed condition must hold, and score-based evaluation, in which signals add up to a confidence value compared with a threshold for the resource. A choice between singular evaluation of each request in isolation and contextual evaluation, which considers the subject’s recent history, such as an unusual number of requests in the last minutes. Decision outputs with obligations, such as “log the full request” or “re-evaluate in 15 minutes”.

**Why it is needed.** Score-based and contextual algorithms detect more misuse but are harder to explain to an auditor or a store manager who has been refused access. Criteria-based singular rules are transparent but miss slow or distributed attacks. The trust algorithm is an architecture choice with consequences for security, operations and accountability, not a product setting.

<a id="sec_10_1_3"></a>

### 10.1.3 Policy Enforcement Points and Deployment Models

**Definition.** A policy enforcement point is the component in the data path that admits, monitors and ends a session according to the decision. Its deployment model describes where it sits relative to the subject and the resource.

**Purpose.** Enforcement as close to the resource as possible keeps the implicit trust zone small, so that a subject who passes one enforcement point does not gain access to everything behind it.

**What it includes.** The deployment models described in <span data-source="nist-sp-800-207">NIST SP 800-207</span>: a device agent with a gateway in front of each resource; an enclave gateway in front of a group of resources, such as all systems of one store; a resource portal that subjects reach without an agent; and application sandboxing on the device. Enforcement in the application itself, through an authorization library or an authorization service call (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Enforcement in a service mesh sidecar or an API gateway for workloads (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Local enforcement with cached decisions for sites with intermittent connectivity.

**Why it is needed.** No single deployment model fits every resource. Managed laptops can run agents; shared handhelds, payment terminals and partner devices often cannot. Choosing the model per resource class, rather than per product, is what lets one architecture cover offices, stores, clouds and partners.

<a id="sec_10_1_4"></a>

### 10.1.4 Policy Information Points: the Signals

**Definition.** Policy information points are the systems that provide the signals the policy engine evaluates: identity and entitlement stores, device management and posture services, threat intelligence, activity and network logs, data classification and access policies, the public key infrastructure and the security analytics platform.

**Purpose.** They make decisions depend on current facts rather than on assumptions fixed when an account or a firewall rule was created.

**What it includes.** A signal catalogue that lists, for each signal, its source, its owner, its freshness (for example, device posture no older than one hour), its integrity protection and its behaviour when unavailable. Interfaces from the identity provider (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>), device management (<a href="#sec-zt-device-trust">Section 10.3</a>), the workload identity service (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>) and data classification (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). A feedback loop to security operations: every decision is a log event, and detections can lower the trust of a subject or device in near real time.

**Why it is needed.** A policy that requires a “compliant device” is only as good as the posture signal behind it. A signal that is stale, forgeable or silently missing turns a strong policy into a weak one. Security operations depend on the same signals in the opposite direction: the *Detection and Incident Response Handbook* uses the decision log as one of its primary telemetry sources.

<a id="sec_10_1_5"></a>

### 10.1.5 Policy as Code and Decision Governance

**Definition.** Policy as code means writing access policies in a declarative, version-controlled form that is reviewed, tested and released like software, and decision governance means the rules for who may change a policy and how decisions are logged and reviewed.

**Purpose.** It makes access policy changes safe, reversible and auditable, and it lets the same policy be enforced at many enforcement points.

**What it includes.** A policy repository with owners per resource class. Unit tests with access requests that must be granted and requests that must be refused. A staged rollout: evaluate in audit mode, compare decisions, then enforce. A declared failure mode for each resource class: fail closed for payment and privileged administration, fail with cached decisions for store operations, fail open only where the business has accepted the risk. Decision logs with the inputs used, retained for audit. A labelled example of a general-purpose policy engine is Open Policy Agent; Jimmy Ray’s *Policy as Code* describes the practice in cloud-native settings.

**Why it is needed.** Zero trust multiplies the number of access decisions and the cost of a wrong policy. A rule edited directly in a console can lock 220 stores out of their tills in seconds, and nobody can show afterwards why a given request was granted.

**Example.** The reference retailer’s zero trust design names one logical policy decision service for workforce access, fed by eight signals in its catalogue — workforce identity, group and role entitlements, managed-device posture, shared-device identity, store network zone, session risk from the identity provider, threat intelligence on known malicious addresses, and resource classification. Three enforcement models cover its estate: an identity-aware proxy for office and cloud applications, an enclave gateway in each store and distribution centre, and in-application authorization for the order and payment services. Policies live in one repository and are released weekly after tests.

> [!WARNING]
>
> ### Common Pitfall
>
> Several decision points with no single source of policy. An access gateway, a cloud console and a device-management tool each hold their own copy of “who may reach the order back office”, and the copies drift. Keep one logical decision service and one policy repository, even when several products enforce the decisions, and test that every enforcement point returns the same answer.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the trust algorithm for a class of resources.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Criteria-based, singular | Regulated or safety-relevant resources; decisions must be explained | Transparent and testable; misses slow or distributed misuse |
> | Score-based, singular | Large user populations with varied devices | Adapts to risk; thresholds need tuning and explanation |
> | Contextual, with behaviour history | High-value data and administration | Detects misuse earlier; more data, more false refusals |

<a id="sec-zt-maturity-models"></a>

## 10.2 Maturity Models

Zero trust cannot be switched on. It is reached through many small changes across identities, devices, networks, applications and data, and maturity models give those changes an order and a measure. The security architect uses them to set targets per pillar, to sequence the logical components of <a href="#sec-zt-logical-components">Section 10.1</a> and to show progress in terms that executives and auditors recognize. <a href="#fig-10-2">Figure 10.2</a> shows zero trust maturity stages across pillars.



<a id="fig-10-2"></a>

![Zero trust maturity stages across pillars](../../assets/diagrams/rendered/ch10-maturity-pillars.png)

*Figure 10.2: Zero trust maturity stages across pillars*



<a id="sec_10_2_1"></a>

### 10.2.1 The CISA Zero Trust Maturity Model

**Definition.** The <span data-source="cisa-zero-trust-maturity-model-2">Zero Trust Maturity Model</span> of the Cybersecurity and Infrastructure Security Agency (CISA), Version 2.0 of 2023, describes zero trust across five pillars — identity, devices, networks, applications and workloads, and data — and three cross-cutting capabilities — visibility and analytics, automation and orchestration, and governance — each at one of four stages: traditional, initial, advanced and optimal.

**Purpose.** It gives a common scale for assessing where each pillar stands and for agreeing what the next stage means in concrete functions.

**What it includes.** For each pillar, functions such as authentication, risk assessment, access management or data encryption, with a description of each stage. A cross-cutting row that asks how the pillar is monitored, automated and governed. Guidance that pillars progress at different speeds and that the optimal stage is a direction rather than a fixed end state.

**Why it is needed.** Without a shared scale, one team reports “zero trust done” when every user has multi-factor authentication, while another sees no progress because workloads still trust the network. The model separates the pillars and makes the gaps visible.

<a id="sec_10_2_2"></a>

### 10.2.2 Other Models and Reference Architectures

**Definition.** Other maturity models and reference architectures structure the same journey with different pillars, activities or levels of detail, such as the Department of Defense Zero Trust Strategy and Reference Architecture, the practice builds of <span data-source="nist-sp-1800-35">NIST SP 1800-35</span> and the published adoption frameworks of cloud providers.

**Purpose.** They supply detail that the CISA model leaves open: lists of activities, example builds with real products and sequencing advice.

**What it includes.** The Department of Defense strategy of 2022, with seven pillars and a defined “target” and “advanced” level of activities. The NIST practice builds, which implement the logical model of <a href="#sec-zt-logical-components">Section 10.1</a> with commercial products and report what worked. Provider frameworks, useful as labelled examples of how one technology stack maps to the pillars.

**Why it is needed.** A maturity model says where to go; a reference architecture shows one way to get there. Using the second without the first leads to copying a build that fits another organization’s estate.

<a id="sec_10_2_3"></a>

### 10.2.3 Assessing the Current State

**Definition.** A zero trust assessment rates each pillar and cross-cutting capability against the chosen model, using evidence rather than opinion.

**Purpose.** It establishes the baseline against which targets and progress are measured.

**What it includes.** Evidence per function: identity provider reports, device-management coverage, network flow data, application inventories with their access methods, data classification coverage. A rating per pillar with the evidence attached. A list of blocking dependencies, such as “device posture cannot be used until 90% of laptops are managed”. A short narrative for executives.

**Why it is needed.** Self-assessment without evidence overstates maturity. An evidenced baseline also exposes dependencies between pillars that a roadmap must respect.

<a id="sec_10_2_4"></a>

### 10.2.4 Setting Targets per Pillar

**Definition.** Target setting chooses, for each pillar and resource class, the maturity stage to reach by a date, based on risk and on the dependencies found in the assessment.

**Purpose.** It concentrates investment where risk is highest and avoids chasing the optimal stage everywhere.

**What it includes.** Targets linked to the important business services and crown jewels of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>. Different targets for different resource classes: optimal for privileged administration, advanced for customer data, initial for low-risk internal tools. Dates aligned with the security roadmap of <a href="ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">Chapter 23</a>. Measures that show when a target is met.

**Why it is needed.** A uniform target wastes money on low-risk systems and leaves high-risk ones behind. Risk-based targets make zero trust a series of decisions rather than a slogan.

<a id="sec_10_2_5"></a>

### 10.2.5 Governing the Zero Trust Programme

**Definition.** Zero trust programme governance assigns owners to pillars and to the shared logical components, and decides how targets, exceptions and priorities change over the years the programme runs.

**Purpose.** It keeps a long programme coherent across identity, network, endpoint, application and data teams that report to different managers.

**What it includes.** An owner per pillar and a single owner of the policy decision service and the signal catalogue. A design authority, usually the security design authority of <a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>, that approves new enforcement points and product choices against the logical model. A quarterly review of pillar ratings and measures. An exception register for resources that cannot meet their target, with dates (<a href="ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a>).

**Why it is needed.** Zero trust crosses organizational lines. Without an owner for the shared components, each team optimizes its own pillar and the decisions drift apart again.

**Example.** The reference retailer’s assessment rated identity at initial, devices at traditional for shared devices and initial for laptops, networks at traditional in stores and initial in the cloud, applications at initial and data at traditional. It set three two-year targets: advanced for identity and privileged access, advanced for store networks and shared devices, and initial for data, which depended on the classification work of <a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> The maturity model as the goal. Teams optimize the score — enabling features that move a pillar to “advanced” — without checking that the attack paths of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> are closed. Tie every target to a risk it reduces and measure that reduction, not only the stage.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the reference model for the zero trust programme.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | CISA <span data-source="cisa-zero-trust-maturity-model-2">Zero Trust Maturity Model</span> | Most organizations; executive reporting | Simple and widely known; leaves activities open |
> | Detailed activity model (for example the Department of Defense strategy) | Large, regulated or defence-related estates | Precise and auditable; heavy for a mid-size organization |
> | Provider adoption framework | Estate concentrated on one cloud provider | Concrete steps; ties the plan to one stack |

<a id="sec-zt-device-trust"></a>

## 10.3 Device Trust and Posture

In a zero trust architecture the device is a subject of its own. A valid user on a compromised laptop is still a compromised session. This section covers how devices obtain an identity, how their health is measured and attested, and how devices that cannot run an agent — shared handhelds, partner laptops, payment terminals and sensors — are brought into the same decisions. <a href="#fig-10-3">Figure 10.3</a> shows device signals combined into a posture decision.



<a id="fig-10-3"></a>

![Device signals combined into a posture decision](../../assets/diagrams/rendered/ch10-device-trust.png)

*Figure 10.3: Device signals combined into a posture decision*



<a id="sec_10_3_1"></a>

### 10.3.1 Device Identity

**Definition.** Device identity is a credential bound to a specific device, ideally to a key stored in hardware such as a Trusted Platform Module or a secure enclave, that the device presents when it requests access.

**Purpose.** It lets the policy engine know which device a request comes from, independently of the user who signs in on it.

**What it includes.** Enrolment that issues a device certificate or registers a hardware-bound key. An inventory that links each device identity to its owner, type and location. Renewal and revocation, including revocation when a device is reported lost. A mapping of device identity to the workforce identity of <a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>, so that decisions can use both.

**Why it is needed.** Without device identity, “managed device” is a claim the device makes about itself. A stolen session cookie replayed from an attacker’s machine then looks the same as the original user.

<a id="sec_10_3_2"></a>

### 10.3.2 Posture Signals and Attestation

**Definition.** Device posture is the set of health attributes the policy engine evaluates, and attestation is the cryptographic evidence that those attributes were measured by trustworthy components rather than reported by software an attacker could modify.

**Purpose.** Posture turns “is this device healthy enough for this resource?” into a decision based on measured facts.

**What it includes.** Attributes such as operating-system version and patch level, disk encryption, screen lock, endpoint detection and response running and reporting, and absence of known compromise indicators. Freshness targets per attribute. Hardware-backed attestation where the platform supports it, such as measured boot. Thresholds per resource class: stricter for administration and payment, looser for low-risk tools.

**Why it is needed.** A device that was compliant at enrolment can be months out of date. Posture that is not fresh, or not attested, gives a false sense of control, as the worked example in <a href="#sec-zt-worked-example">Section 10.6</a> shows.

<a id="sec_10_3_3"></a>

### 10.3.3 Unmanaged and Personal Devices

**Definition.** Unmanaged devices are those the organization does not control, such as personal phones, contractors’ laptops and partners’ equipment, which still need access to some resources.

**Purpose.** A zero trust design defines what such devices may reach and under which controls, instead of either banning them or trusting them.

**What it includes.** Access through a resource portal or browser isolation, with no data stored on the device. Application protection policies for mobile apps that separate work data without full device management. Narrower entitlements and shorter sessions. Stronger authentication to compensate for the missing posture signal.

**Why it is needed.** Contractors and partners are often the weakest point in an access design. Treating every unmanaged device the same — fully trusted or fully blocked — pushes users to unsafe workarounds such as forwarding data to personal accounts.

<a id="sec_10_3_4"></a>

### 10.3.4 Shared and Headless Devices

**Definition.** Shared devices are used by many people in turn, such as store handhelds and back-office PCs; headless devices have no user at all, such as payment terminals, printers, cameras and sensors.

**Purpose.** The design gives them an identity and a policy even though they cannot always run an agent or carry a user session.

**What it includes.** Device certificates and kiosk or shared-device modes for shared devices, with a short user session on top. Network-based identity for headless devices, through port-based network access control (IEEE 802.1X) where supported and device profiling where not. Segmentation that limits headless devices to the few destinations they need (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a> and <a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a>). Separate policies for each device class.

Each device class proves its identity differently and gets a different access approach, as the table summarizes.

<a id="tbl-10-1"></a>



Table 10.1: Shared and headless device classes and their access approach

| Device class | Identity | Posture evidence | Access approach |
|:---|:---|:---|:---|
| Managed laptop or phone | Device certificate or hardware-bound key | Management and endpoint detection reports | Full access per policy |
| Unmanaged or personal device | None, or a registered browser | Limited | Portal, browser isolation or app protection; narrower rights |
| Shared device, such as a store handheld | Device certificate in shared mode | Management reports | Short user session on top of the device |
| Headless device, such as a sensor | IEEE 802.1X or device profiling | Network behaviour | Segmented to the few destinations it needs |



**Why it is needed.** Stores and warehouses have more shared and headless devices than users. A zero trust design that covers only laptops leaves most of the operational estate on implicit trust.

<a id="sec_10_3_5"></a>

### 10.3.5 Remediation and Graceful Refusal

**Definition.** Remediation is the path a subject follows after a refusal caused by posture, such as installing an update or re-enrolling a device, and graceful refusal is a refusal that tells the user what to do instead of only blocking.

**Purpose.** It keeps posture-based policies enforceable without flooding the service desk.

**What it includes.** Refusal messages that name the failed condition and the fix. Self-service remediation where safe, such as triggering an update. A grace period for low-risk resources with a warning before enforcement. Escalation paths for operations that cannot wait, such as a store opening, with a time-limited exception logged for review. Measures of refusals by cause.

**Why it is needed.** A posture policy that produces unexplained refusals is switched off by the business within weeks. Explained refusals with a quick path back keep the control in place.

**Example.** The reference retailer counted about 2,600 laptops, 2,900 shared handhelds, 900 store back-office PCs and several thousand headless devices, including about 1,600 payment terminals. It issued hardware-bound certificates to laptops and handhelds, put back-office PCs into shared-device mode, and placed headless devices on profiled network segments with fixed destinations.

> [!WARNING]
>
> ### Common Pitfall
>
> Posture that nobody checks for freshness. Policies demand a “compliant” device, but the compliance flag is updated once a day and is not attested, so it lags reality and can be forged. Set a freshness target per signal, prefer attested posture, and test what happens when the signal is stale.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to admit devices that cannot be fully managed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Browser isolation or resource portal | Contractors and partners on their own devices | No data at rest on the device; limited to web applications |
> | Application protection without device management | Personal phones for email and collaboration | Protects work data; less device signal |
> | Full management required | Privileged or payment access | Strongest signal; excludes some users |

<a id="sec-zt-network-access"></a>

## 10.4 Zero Trust Network Access, SSE and SASE

Most organizations meet zero trust first through the way users reach applications. Zero trust network access replaces network-level remote access with per-application access decided by the policy engine; security service edge and secure access service edge bundle it with web, cloud and network security services delivered from the provider’s points of presence. These are product categories, so this section describes them by the logical roles of <a href="#sec-zt-logical-components">Section 10.1</a> they fill. <a href="#fig-10-4">Figure 10.4</a> shows security service edge for private apps, SaaS and the internet.



<a id="fig-10-4"></a>

![Security service edge for private apps, SaaS and the internet](../../assets/diagrams/rendered/ch10-ztna-sse.png)

*Figure 10.4: Security service edge for private apps, SaaS and the internet*



<a id="sec_10_4_1"></a>

### 10.4.1 Zero Trust Network Access

**Definition.** Zero trust network access (ZTNA) gives an authenticated subject access to a specific application, not to a network, after a policy decision that uses identity, device and context.

**Purpose.** It removes the broad network reachability that a virtual private network grants and hides applications from anyone who has not been authorized.

**What it includes.** A connector next to each application that opens outbound connections only, so that the application has no inbound exposure. A broker that plays the policy enforcement role and asks the policy engine for each session. An agent on managed devices and an agentless browser mode for others. Continuous evaluation that can end a session when posture or risk changes.

Zero trust network access, the security service edge and the secure access service edge cover nested scopes, as the table compares.

<a id="tbl-10-2"></a>



Table 10.2: ZTNA, SSE and SASE compared

| Approach | Scope | Main components | What it replaces |
|:---|:---|:---|:---|
| ZTNA | Private applications | Connectors, broker, device agent or browser mode | Network VPN for application access |
| SSE | ZTNA plus internet and SaaS use | ZTNA, web filtering, SaaS visibility, inline data protection | On-premises proxies and gateways |
| SASE | SSE plus the site network | SSE with software-defined edge devices in each site | Separate WAN and security stacks |



**Why it is needed.** A user on a virtual private network can usually reach far more than the applications they need, and so can malware on their device. Per-application access shrinks the implicit trust zone to one application.

<a id="sec_10_4_2"></a>

### 10.4.2 Security Service Edge

**Definition.** Security service edge (SSE) is a set of security services delivered from a provider’s cloud: zero trust network access, a secure web gateway, a cloud access security broker and, often, data loss prevention and firewall as a service.

**Purpose.** It applies one policy to users’ access to private applications, the internet and software-as-a-service applications, wherever the user is.

**What it includes.** Traffic steering from devices and sites to the nearest point of presence. Web filtering and malware inspection. Visibility and control of software-as-a-service use, including shadow applications. Data protection policies applied in line. Logs forwarded to security operations.

**Why it is needed.** Users work from stores, homes and offices and use many cloud applications. Backhauling their traffic to a data centre for inspection adds latency and a single point of failure.

<a id="sec_10_4_3"></a>

### 10.4.3 Secure Access Service Edge

**Definition.** Secure access service edge (SASE) combines security service edge with software- defined wide-area networking, so that site connectivity and security are designed and operated as one service.

**Purpose.** It simplifies the network of organizations with many sites, such as retailers, by replacing dedicated circuits and branch firewalls with internet links managed from a central policy.

**What it includes.** Software-defined edge devices in each site that choose the best link per application. Security services applied in the provider’s cloud or on the edge device. One policy console for network and security. Options to buy both from one provider or from two integrated providers.

**Why it is needed.** A retailer with 220 stores cannot afford a full security stack in each one, and backhauling store traffic to a data centre makes stores depend on that data centre.

<a id="sec_10_4_4"></a>

### 10.4.4 Integration with the Policy Decision Service

**Definition.** Integration means connecting the access products of this section to the logical policy decision service and signals of <a href="#sec-zt-logical-components">Section 10.1</a>, rather than letting each product keep its own policy.

**Purpose.** It preserves one source of policy while products change.

**What it includes.** Identity and device signals consumed from the identity provider and device management through standard protocols. Policies authored in the shared repository where the product allows, or synchronized from it. Decision logs exported in a common schema. An exit plan that lists which policies and signals live in the product.

**Why it is needed.** Each product category arrives with its own policy engine. Without deliberate integration, the organization ends up with the several decision points the Common Pitfall of <a href="#sec-zt-logical-components">Section 10.1</a> warns against, and with a lock-in it did not decide.

<a id="sec_10_4_5"></a>

### 10.4.5 Continuous Evaluation and Session Revocation

**Definition.** Continuous evaluation is the re-assessment of an established session when its inputs change, and session revocation is the ability to end that session at every enforcement point and application within a stated time.

**Purpose.** It closes the gap between the moment access was granted and the moment the conditions that justified it stopped holding, such as a disabled account, a lost device or a detected compromise.

**What it includes.** Event sharing between the identity provider, the access products and the applications, for example through the OpenID Shared Signals Framework and its continuous access evaluation profile. Short-lived access tokens with refresh checks (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). A revocation target per resource class, such as 5 minutes for administration and payment and 60 minutes for low-risk tools. Tests that measure how long a revoked session actually survives.

**Why it is needed.** Many breaches use valid sessions after the account or device should no longer have been trusted. An architecture that decides only at sign-in leaves those sessions running for hours.

**Example.** The reference retailer replaced its virtual private network for office staff with zero trust network access in year one and connected 64 internal web applications through outbound connectors. In year two it moved its 180 own stores to a secure access service edge design with two internet links per store, keeping the enclave gateways of <a href="#sec-zt-worked-example">Section 10.6</a> for local enforcement. The 40 acquired stores followed in 2026, when they joined the group store profile.

> [!WARNING]
>
> ### Common Pitfall
>
> Virtual private network semantics in a new product. The access broker is configured to give each user group access to whole network ranges, because that was faster to migrate. The product changed but the implicit trust zone did not. Migrate application by application and refuse network-range rules except as a dated exception.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to source network access and edge security.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single-provider SASE | Many sites; small network team | One console and contract; strong lock-in |
> | Separate SSE and SD-WAN providers | Existing SD-WAN investment; need best-of-breed security | Choice per layer; integration effort |
> | ZTNA only, existing network kept | Few sites; main need is remote access | Fast to adopt; web and SaaS controls remain separate |

<a id="sec-zt-migration"></a>

## 10.5 Migrating from Perimeter Models

No organization starts zero trust on a blank page. It starts from flat networks, a virtual private network, firewall rules nobody dares to remove and applications that assume the network is safe. Migration is where most zero trust programmes stall, so it needs its own design: what to protect first, how old and new access coexist, how legacy applications are handled and how the old perimeter is finally switched off. <a href="#fig-10-5">Figure 10.5</a> shows phased migration from a perimeter model.



<a id="fig-10-5"></a>

![Phased migration from a perimeter model](../../assets/diagrams/rendered/ch10-perimeter-migration.png)

*Figure 10.5: Phased migration from a perimeter model*



<a id="sec_10_5_1"></a>

### 10.5.1 Protect Surfaces and Transaction Flows

**Definition.** A protect surface is a small set of critical data, applications, assets and services that is protected as a unit, and transaction flows are the legitimate paths by which subjects and systems reach it.

**Purpose.** Starting from protect surfaces turns zero trust from a programme about the whole network into a series of bounded projects.

**What it includes.** Selection of protect surfaces from the crown jewels and important business services of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>. Mapping of the flows to each, from network flow logs and application dependency data. An enforcement point placed as close to the protect surface as its deployment allows. Policies written for the observed legitimate flows, then tightened.

**Why it is needed.** Attempting to describe every flow in the organization before enforcing any policy takes years. Protecting one surface at a time shows value and builds the flow knowledge progressively.

<a id="sec_10_5_2"></a>

### 10.5.2 Coexistence and Phasing

**Definition.** Coexistence is the period in which perimeter-based access and zero trust access run in parallel, and phasing is the order in which user groups, sites and applications move.

**Purpose.** It lets the organization move without a big-bang cut-over that could stop operations.

**What it includes.** Phases by user group (office staff first, then stores, then partners) and by application risk. Audit-mode policies that log decisions before enforcing them. Clear rules for which access path is authoritative during coexistence. A dated plan for removing each old rule or access path.

**Why it is needed.** Coexistence without an end date becomes permanent: both access paths remain, and the old one is the one attackers use.

<a id="sec_10_5_3"></a>

### 10.5.3 Legacy Applications

**Definition.** Legacy applications are those that cannot take part in modern authentication or authorization, such as applications with local accounts, protocols without encryption or hard-coded network trust.

**Purpose.** The design brings them under zero trust decisions without rewriting them.

**What it includes.** An identity-aware proxy or application gateway in front of the application that performs modern authentication and passes a trusted header or a translated credential. Isolation of the application in its own segment, reachable only through that gateway. Privileged access management for administrative protocols (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). A modernization or retirement date from the application portfolio.

**Why it is needed.** Legacy applications are often the most sensitive — the ERP, the warehouse system — and the least able to defend themselves. Leaving them outside the design because they are hard keeps the largest risks in place.

<a id="sec_10_5_4"></a>

### 10.5.4 Measuring Progress and Switching Off the Perimeter

**Definition.** Progress measures show how much of the estate is protected by zero trust decisions, and switch-off criteria state when an old access path or network rule can be removed.

**Purpose.** They make the migration finish.

**What it includes.** Measures such as the share of applications behind identity-aware access, the share of access decisions taken with device posture, the number of broad network rules remaining and the number of users still on the virtual private network. Switch-off criteria per access path: no legitimate use in 30 days, an alternative in place, owner sign-off. Exercises that test lateral movement before and after.

**Why it is needed.** The value of zero trust comes from removing implicit trust, not from adding new access paths. A programme that adds without removing increases the attack surface.

<a id="sec_10_5_5"></a>

### 10.5.5 Workloads and East-West Traffic

**Definition.** East-west traffic is the traffic between workloads inside a data centre or cloud environment, as opposed to north-south traffic between users and applications.

**Purpose.** Extending zero trust to it limits how far an attacker who compromises one workload can move.

**What it includes.** Workload identities issued by the platform (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>) and mutual TLS between services, often through a service mesh. Authorization policies per service pair, starting in audit mode from observed traffic. Microsegmentation for workloads that cannot carry an identity (Chapter 11). A sequence that starts with the services around the protect surfaces of <a href="#sec_10_5_1">Section 10.5.1</a>.

**Why it is needed.** Programmes that stop at user access leave the internal network of the cloud estate flat. Ransomware and data theft then spread between workloads as they used to spread between desktops.

**Example.** The reference retailer chose four protect surfaces for its first year: payment and refunds, privileged administration, the customer data product and the ERP. The ERP, which supported only local accounts and an unencrypted administrative protocol, was placed behind an application gateway with modern authentication and in its own segment, reachable only through privileged access management. The office virtual private network was switched off after 14 months, when it had carried no legitimate traffic for 30 days.

> [!WARNING]
>
> ### Common Pitfall
>
> Coexistence without an end. New zero trust access is added for every application, but the virtual private network and the broad firewall rules stay “for emergencies”. Give every old access path a switch-off date and criteria, report the paths still open, and treat each extension as a risk acceptance.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the first wave of the migration.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Remote access for office staff | Large remote workforce on a virtual private network | Quick, visible win; little effect on lateral movement inside sites |
> | Protect surfaces for crown jewels | High-value systems on flat networks | Largest risk reduction; harder flow mapping |
> | Operational sites first | Sites are the main entry point in incidents | Covers the largest attack surface; depends on device identity |

<a id="sec-zt-worked-example"></a>

## 10.6 Worked Example — Zero Trust Access for Store and Warehouse Staff

**Context and constraints.** The reference retailer’s store and warehouse staff used shared handheld scanners and store back-office PCs that trusted the store network: any device on the store network could reach the store system, the stock application and the order back office. The roadmap in [Section 15.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-zero-trust) had already segmented payment terminals from all other store systems. The next step was to apply zero trust to staff access in the 180 own stores and the distribution centres without slowing a till queue or a picking wave. Store connectivity could fail for hours; store sales had an impact tolerance of 2 hours with offline tills. Most staff had no corporate mailbox and no personal corporate device, and handhelds were shared across shifts.

**Alternatives considered.** Three designs were compared.

<a id="tbl-10-3"></a>



Table 10.3: Options considered for zero trust access for store and warehouse staff

| Option | How it works | Main drawback |
|:---|:---|:---|
| Store network as the trust zone | Keep network trust; add MFA at the back-office login | Any compromised device on the store network still reaches every store system |
| Central identity-aware proxy only | Every request goes to a cloud proxy that decides and enforces | Store operations stop when the connection fails |
| Enclave gateway per site with central decisions and local cache | Central policy decision service; an enforcement gateway in each site caches decisions and device trust | More components to run; cached decisions must expire safely |



**Outcome.** The retailer chose the enclave gateway design. Each shared handheld received a device certificate at enrolment, and staff signed in to it at the start of a shift with a badge tap and a PIN; the shift session lasted at most 10 hours. The site gateway asked the central policy decision service for each new session and cached the decision and the device’s posture for 4 hours. When the connection failed, the gateway kept admitting known staff on known devices to store sales and stock functions using the cache, and refused order refunds and price changes, which were set to fail closed. Every decision, live or cached, was logged locally and forwarded when the link returned. Policies were written as code in the shared repository and tested against 140 access scenarios before each release. <a href="#fig-10-6">Figure 10.6</a> shows zero trust access for store and warehouse staff.



<a id="fig-10-6"></a>

![Zero trust access for store and warehouse staff](../../assets/diagrams/rendered/ch10-store-zt.png)

*Figure 10.6: Zero trust access for store and warehouse staff*



**Costs and measures.** The design added one enclave gateway pair per site (two for resilience) and a cache service in each distribution centre. After the rollout, every staff session in the own stores was tied to a named person and a known device. The 40 acquired stores received the same design in 2026, when they moved to the group store profile. Broad store-network rules fell from 46 to 9, and the share of store access decisions taken with device posture rose from none to 97%. Shift sign-in took about 6 seconds, within the 10 seconds store operations had set as the limit. In the next purple-team exercise, a simulated compromised back-office PC could reach only the store system’s sign-in page, where the previous design had let it reach the stock application and the order back office.

**Failure scenario.** In the first pilot region, a policy change that required a fresh posture signal for stock functions was released on a Saturday. The device-management service updated handheld posture only once a day, so by mid-morning every handheld in 30 stores was refused stock access. The cache did not help, because it is read only when the decision service cannot be reached, and the service was reachable and refusing. The rule was rolled back from the policy repository within 40 minutes. The review added a test that checks each rule against the freshness of the signals it uses, moved posture updates to hourly, and made policy releases on peak trading days require the store operations owner’s approval.

> [!NOTE]
>
> ### Review Checklist — Zero Trust Architecture
>
> - □ Policy decision and policy enforcement are separate logical components, with one authoritative source of policy.
> - □ The trust algorithm (criteria or score, singular or contextual) is chosen per resource class and documented.
> - □ Every resource class has a chosen enforcement model and a small implicit trust zone.
> - □ Each signal has a source, an owner, a freshness target and a defined behaviour when missing.
> - □ Each resource class declares whether it fails open, fails closed or uses cached decisions.
> - □ Policies are versioned, tested against grant and deny scenarios and released in stages.
> - □ Every decision is logged with its inputs and forwarded to security operations.

*Developed as a case:* [Zero trust access for store and warehouse staff](https://cesarcastrocuba.github.io/docforge-security-architecture/site/store-zero-trust/index.html).

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- A zero trust architecture separates the roles that decide, enforce and inform access, even when one product plays several of them.
- Zero trust is reached through many small changes, and maturity models give those changes an order and a measure.
- The device is a subject of its own: a valid user on a compromised device is still a compromised session.
- Zero trust network access replaces network-level remote access with per-application access decided by policy, often delivered within SSE or SASE.
- Migration starts from flat networks and old remote access, so the first wave must be chosen for risk reduction and feasibility.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  How do criteria-based, score-based and contextual trust algorithms differ, and which resources suit each (<a href="#sec-zt-logical-components">Section 10.1</a>)?
2.  What does a maturity model such as the CISA <span data-source="cisa-zero-trust-maturity-model-2">Zero Trust Maturity Model</span> give a programme, and what are its limits (<a href="#sec-zt-maturity-models">Section 10.2</a>)?
3.  How can devices that cannot be fully managed be admitted without weakening device trust (<a href="#sec-zt-device-trust">Section 10.3</a>)?
4.  What are the trade-offs between single-provider SASE, separate SSE and SD-WAN providers, and ZTNA only (<a href="#sec-zt-network-access">Section 10.4</a>)?
5.  In the store and warehouse access example, why were handhelds in 30 stores refused stock access, and which test and approval rules were added (<a href="#sec-zt-worked-example">Section 10.6</a>)?

<a id="sec_10_8"></a>

## 10.8 Further Reading

<!-- library:further-reading ch10 -->

- Rose, S., Borchert, O., Mitchell, S. and Connelly, S. *Zero Trust Architecture*. NIST Special Publication 800-207. National Institute of Standards and Technology, 2020.
- National Cybersecurity Center of Excellence. *Implementing a Zero Trust Architecture*. NIST Special Publication 1800-35.
- Cybersecurity and Infrastructure Security Agency. *Zero Trust Maturity Model*, Version 2.0, 2023.
- Rais, R., Morillo, C., Gilman, E. and Barth, D. *Zero Trust Networks: Building Secure Systems in Untrusted Networks*, 2nd ed. O’Reilly, 2024.
- Ray, J. *Policy as Code: Improving Cloud Native Security*. O’Reilly, 2024.

<!-- /library -->

---

← [9. Workload and Machine Identity](ch09-workload-and-machine-identity.md) · [Contents](../../README.md) · [11. Network Security Architecture](ch11-network-security-architecture.md) →
