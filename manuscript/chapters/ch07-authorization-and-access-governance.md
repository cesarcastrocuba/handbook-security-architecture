← [6. Identity Architecture](ch06-identity-architecture.md) · [Contents](../../README.md) · [8. Customer and Partner Identity](ch08-customer-and-partner-identity.md) →

<a id="sec-authorization-access-governance"></a>

# 7. Authorization and Access Governance

Authentication says who is acting; authorization decides what they may do. In practice, most damaging incidents involve an identity doing something it should never have been allowed to do: an employee who kept the rights of three previous roles, a service account with administrator rights everywhere, a supplier whose access outlived the contract, or an application that checked whether a user was logged in but not whether the order belonged to them. Authorization architecture decides how permissions are modelled, where decisions are made and enforced, and how the organization governs who has which access over time. This chapter covers authorization models from roles to relationships, externalized policy engines, identity governance and administration, privileged and just-in-time access, and access for third parties. The *Solutions Architecture Handbook* introduces authorization models and privileged access for one solution in [Section 13.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_3), and the *Software Architecture Handbook* covers enforcement points inside an application in [Section 18.4.2](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec_18_4_2). This chapter gives the enterprise design: one coherent approach to authorization and its governance across hundreds of applications.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Each application implements authorization its own way, and nobody can say who can do what.
> - Access reviews are rubber-stamped spreadsheets that managers approve without reading.
> - Administrators hold permanent, broad privileges “just in case”.
> - Movers accumulate access from every role they have held.
> - Suppliers and partners keep access long after their work ends.

> [!TIP]
>
> ### Key Takeaway
>
> Choose authorization models by the shape of the permission problem, externalize policy where many applications share it, drive access from authoritative lifecycle events, remove standing privilege in favour of just-in-time elevation, and give every third-party access a sponsor, a scope and an end date.

<a id="sec-authorization-models"></a>

## 7.1 Authorization Models

An authorization model is the way permissions are expressed and evaluated: by role, by attribute, by relationship or by scope. Each fits a different kind of problem, and most estates need more than one. The architect’s job is to match model to problem and to keep the combination understandable. <a href="#fig-7-1">Figure 7.1</a> shows authorization models feeding a per-request decision.



<a id="fig-7-1"></a>

![Authorization models feeding a per-request decision](../../assets/diagrams/rendered/ch07-authz-models.png)

*Figure 7.1: Authorization models feeding a per-request decision*



<a id="sec_7_1_1"></a>

### 7.1.1 Role-Based Access Control

**Definition.** Role-based access control (RBAC) grants permissions to roles and assigns roles to subjects, so that a subject’s permissions are the union of its roles’ permissions.

**Purpose.** It simplifies administration by managing permissions for groups of people with similar duties rather than for individuals.

**What it includes.** Roles derived from job functions, such as store manager, store associate or finance clerk. Role hierarchies, in which senior roles inherit junior roles’ permissions. Constraints, including static separation of duties, which prevents assigning conflicting roles, and dynamic separation, which prevents activating them in the same session. The NIST RBAC model, standardized as ANSI INCITS 359, with its core, hierarchical and constrained components. Business roles, which bundle application roles across systems, and application roles, which map to permissions inside one system.

**Why it is needed.** RBAC matches how organizations think about work and is supported by almost every application and governance tool. It makes access reviews tractable: a manager can judge whether someone should be a store manager more easily than whether they should hold 140 individual permissions.

RBAC’s weakness is role explosion. When every variation of location, department and seniority becomes a new role, an organization ends up with more roles than people, and the model stops simplifying anything. The remedy is usually to keep roles coarse and to move context such as location or ownership into attributes or relationships, as the next units describe.

<a id="sec_7_1_2"></a>

### 7.1.2 Attribute-Based Access Control

**Definition.** Attribute-based access control (ABAC) decides access by evaluating policies over attributes of the subject, the resource, the action and the environment.

**Purpose.** It expresses context-dependent rules that roles alone cannot express without explosion.

**What it includes.** Subject attributes, such as role, department, location and clearance. Resource attributes, such as owner, classification and store number. Action attributes, such as read, approve or refund. Environmental attributes, such as time, device posture and network zone. Policies such as “a store manager may approve refunds up to the threshold for orders placed in their own store, from a managed device”. <span data-source="nist-sp-800-162">NIST SP 800-162</span>, *Guide to Attribute Based Access Control (ABAC) Definition and Considerations*, for concepts and design considerations.

**Why it is needed.** Many real rules depend on context: the same role may act on its own store’s data but not another’s, or approve during shifts but not after. ABAC states those rules once rather than creating a role for every combination.

ABAC moves complexity from roles to attributes. Its decisions are only as good as the attributes they use: a stale store assignment or a wrong classification produces wrong decisions at scale. ABAC therefore depends on the attribute and claims architecture of <a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>, with known sources, freshness and quality for each attribute used in policy.

<a id="sec_7_1_3"></a>

### 7.1.3 Relationship-Based Access Control

**Definition.** Relationship-based access control (ReBAC) decides access from relationships between subjects and resources, such as owner, member, parent or delegate, often stored as a graph.

**Purpose.** It models permissions that follow organizational or data structures, such as sharing, hierarchy and delegation.

**What it includes.** Relationship tuples, such as “user A is a member of team B” and “team B is an editor of folder C”. Rules that derive permissions through relationships, such as “editors of a folder may edit its documents”. Hierarchical inheritance through parent relationships. Systems inspired by Google’s Zanzibar paper, which described a global relationship-based authorization service, and open-source implementations as labelled examples. Consistency mechanisms that prevent decisions on stale relationships.

**Why it is needed.** Applications with sharing, ownership and nested structures — documents, projects, customer accounts with household members, franchise hierarchies — are awkward to model with roles or attributes. Relationships express them naturally and scale to large numbers of objects.

ReBAC suits applications more than enterprises. It is rarely the right model for workforce access to business applications, but it is often the right model inside a customer-facing product, where customers share lists, manage family accounts or delegate to assistants. Choosing it deliberately for those cases, and not elsewhere, keeps the estate understandable.

<a id="sec_7_1_4"></a>

### 7.1.4 Scopes, Permissions and Fine-Grained Authorization

**Definition.** Scopes are coarse-grained permissions granted to clients in OAuth 2.0 access tokens; fine-grained authorization decides access to individual resources and actions at the point of use.

**Purpose.** Distinguishing them prevents tokens from being treated as complete authorization decisions.

**What it includes.** Scopes describing what a client application may request on the user’s behalf, such as reading orders or initiating refunds. Fine-grained checks in the resource server, such as whether this user may see this order. Rich authorization requests (RFC 9396) for transaction-specific grants, such as approval of one payment. Object-level authorization to prevent insecure direct object references, the most common API vulnerability in the <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span>. Enforcement points at gateways for coarse checks and in services for fine checks.

**Why it is needed.** A token with the scope “orders:read” says that a client may read orders, not which orders. Services that stop at the scope check expose every customer’s orders to any authenticated user, a failure that has caused many large data exposures.

Fine-grained checks belong close to the data, because only the service knows which order belongs to whom. Gateways can reject requests without the right scope cheaply, but they cannot replace object-level checks. The architecture should state clearly which layer is responsible for which decision.

Actions taken by AI agents are where fine-grained checks matter most. An agent’s token may carry the scope to start returns, but whether this return, for this order and this value, may be started is a decision for the policy engine at the tool or the service, not for the model that composed the request. The retailer’s assistant tools pass each call through a policy engine with limits that the model can neither see nor change, such as one goodwill voucher per delayed order (<a href="ch20-security-architecture-for-ai-systems.md#sec-ai-worked-example">Section 20.6</a>). Rich authorization requests suit actions that need a person’s explicit approval, because the approval names the exact transaction instead of granting a scope the agent could reuse. Agents also belong in identity governance: each has an owner, appears in access reviews and is removed when its use case ends, like any other non-human identity (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>).

<a id="sec_7_1_5"></a>

### 7.1.5 Combining Models

**Definition.** Combining models uses different authorization models for different layers or domains, with clear rules for how they interact.

**Purpose.** It lets each problem use the model that fits it without creating an incoherent estate.

**What it includes.** Typical combinations: coarse roles for job function, attributes for context such as location and device, relationships for ownership and sharing inside products, and scopes for client delegation. A policy that defines which model applies where. Shared vocabularies for roles, attributes and relationships. Evaluation order and conflict rules, such as deny overriding allow. Documentation that explains the effective permission of a subject in plain language.

**Why it is needed.** Pure RBAC explodes, pure ABAC is hard to review, pure ReBAC is hard to govern for workforce access. Combinations work if their boundaries are clear; they fail when every team invents its own mix.

The ability to explain an access decision is the test of a good combination. When an auditor asks why a store associate could see a refund, the organization should be able to answer: role associate, attribute store 112, relationship to the order through the store, policy rule R-17. If the answer takes a week of investigation, the combination is too complex.

**Example.** The reference retailer standardized on coarse business roles for workforce access, such as store associate, store manager and regional manager, with attributes for store, region and device posture evaluated by policy. Inside the customer application, household accounts and shared shopping lists used relationships. The role catalogue shrank from 1,370 application-specific roles to 214 business roles and a policy set of 96 rules.

> [!WARNING]
>
> ### Common Pitfall
>
> Stopping at the scope. APIs check that the token carries the right scope and return any object the caller asks for, exposing other users’ data. Enforce object-level authorization in the service that owns the data, and test for it explicitly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary authorization model for a domain.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | RBAC | Stable job functions; workforce applications | Simple to review; explodes if context is encoded as roles |
> | ABAC | Context-dependent rules; many locations or classifications | Expressive and compact; depends on attribute quality, harder to review |
> | ReBAC | Sharing, ownership and hierarchies in products | Natural for nested data; harder to govern for workforce access |

<a id="sec-externalized-authorization"></a>

## 7.2 Externalized Authorization and Policy Engines

When every application embeds its own authorization logic, policies diverge, changes require code releases and nobody can review the whole. Externalized authorization moves decisions to a policy decision service, leaving applications to enforce them. It is the authorization counterpart of the identity platform in <a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a> and a core element of the zero trust architecture in <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>. <a href="#fig-7-2">Figure 7.2</a> shows the enforcement, decision, information and administration points of externalized authorization.



<a id="fig-7-2"></a>

![Externalized authorization: enforcement, decision, information and administration points](../../assets/diagrams/rendered/ch07-pep-pdp.png)

*Figure 7.2: Externalized authorization: enforcement, decision, information and administration points*



<a id="sec_7_2_1"></a>

### 7.2.1 Decision, Enforcement and Information Points

**Definition.** Externalized authorization separates the policy decision point (PDP), which evaluates policy; the policy enforcement point (PEP), which intercepts requests and applies decisions; the policy information point (PIP), which supplies attributes; and the policy administration point (PAP), where policies are managed.

**Purpose.** The separation lets policy change without changing applications and lets one policy serve many enforcement points.

**What it includes.** PEPs in gateways, service meshes, application middleware or code. PDPs as central services, sidecars or embedded libraries. PIPs drawing on directories, governance systems, device management and resource metadata. PAPs with version control, review and testing. The XACML 3.0 standard, which defined this architecture, and <span data-source="nist-sp-800-207">NIST SP 800-207</span>, which uses the same concepts for zero trust.

**Why it is needed.** Embedded authorization is invisible to governance and expensive to change. A policy rule such as “refunds above the threshold need a second approver” may be implemented in five applications in five different ways. Externalization states it once.

The separation also clarifies responsibility. Application teams own enforcement and the mapping of their resources and actions; the security architecture practice and policy owners own the rules; identity and data teams own the attributes. Each can change and test their part independently.

<a id="sec_7_2_2"></a>

### 7.2.2 Policy Languages and Engines

**Definition.** Policy languages express authorization rules in a form that engines can evaluate; policy engines evaluate those rules against requests and data.

**Purpose.** They make policy explicit, reviewable and testable.

**What it includes.** General-purpose policy languages, such as Rego used by the Open Policy Agent, and authorization-specific languages, such as Cedar, as labelled examples. Relationship-based engines that evaluate tuples and rewrite rules. Declarative rules with default deny. Support for testing, partial evaluation and explanation of decisions. Performance characteristics: latency per decision, caching and the size of data the engine must hold.

**Why it is needed.** Policies written as code can be reviewed in pull requests, tested with unit tests and deployed through pipelines, like any other code. This turns authorization from tribal knowledge into an engineered artefact.

The language matters less than the discipline around it. A team that writes policies without tests or review in the best language will produce worse results than one that tests carefully in a plainer one. Choose an engine that the organization can operate and that supports testing and explanation; then invest in the policy lifecycle.

<a id="sec_7_2_3"></a>

### 7.2.3 Deployment Patterns and Latency

**Definition.** Deployment patterns decide where policy decision points run relative to enforcement points: centrally, as sidecars, or embedded.

**Purpose.** They balance consistency, latency, availability and operational effort.

**What it includes.** Central PDP services, consistent and easy to manage but adding network latency and a dependency. Sidecar PDPs deployed next to each service, with local decisions and policies distributed from a central control plane. Embedded libraries, fastest but harder to keep consistent across languages. Decision caching, with lifetimes matched to policy and attribute change rates. Fail behaviour: fail closed for sensitive actions, fail open or use cached decisions only where the business tolerance requires it, as <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a> decided for stores.

**Why it is needed.** Authorization runs on every request. A design that adds tens of milliseconds or a new single point of failure will be bypassed by teams under performance pressure. Choosing the right pattern per tier keeps externalization acceptable.

Policy and data distribution is the hard part of decentralized patterns. Sidecars need current policies and current attributes; if attribute updates lag by an hour, a revoked role remains effective for an hour. The design should state the maximum staleness for each attribute used in policy and monitor it.

<a id="sec_7_2_4"></a>

### 7.2.4 Standard Authorization Interfaces

**Definition.** Standard authorization interfaces define how enforcement points ask decision points for decisions, independent of the engine behind them.

**Purpose.** They reduce lock-in to a particular policy engine and make enforcement points reusable.

**What it includes.** The OpenID Foundation’s AuthZEN working group, which defines an authorization API in which a PEP sends a subject, an action, a resource and context to a PDP and receives a decision. Batch and search variants, such as asking which resources a subject may access. Earlier standards such as XACML’s request and response formats. Internal facades that present one interface over several engines.

**Why it is needed.** Without a standard interface, every application integrates directly with an engine’s specific API, and changing engines means changing every application. A stable interface lets the organization evolve its engines while applications remain unchanged.

Standard interfaces also help with commercial software. Software-as-a-service applications rarely let customers plug in their own policy engine today, but interest in common interfaces is growing. Architects should prefer suppliers that can call external decision services or at least consume roles and attributes through standard provisioning, and record those that cannot as authorization debt.

<a id="sec_7_2_5"></a>

### 7.2.5 Testing and Explaining Policy

**Definition.** Policy testing verifies that policies produce the intended decisions; explanation shows why a particular decision was made.

**Purpose.** They give confidence that policy changes do not open or close access unexpectedly and let people understand decisions.

**What it includes.** Unit tests for each rule, with allowed and denied cases. Scenario suites covering business-critical decisions, such as the 140 access test scenarios in <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>. Regression tests run in pipelines before release. Decision logs with inputs, policy version and outcome. Explanation tooling that traces which rules and attributes produced a decision. Shadow evaluation of new policies against real traffic before enforcement.

**Why it is needed.** A wrong authorization rule either blocks the business or exposes data, often at scale. Testing catches errors before release; explanation shortens investigations and builds trust with auditors and users.

Shadow evaluation is particularly valuable during migration from embedded to externalized authorization. Running the new policy alongside the old logic and comparing decisions on real requests reveals differences — sometimes bugs in the new policy, sometimes undocumented behaviour in the old code — before any user is affected.

**Example.** The reference retailer externalized authorization for its order, refund and pricing services to one logical policy decision service, with sidecar decision points next to each service and policies in one repository, released weekly after tests, as in <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>. Before switching enforcement, the new refund policy ran in shadow mode for four weeks and disagreed with the embedded logic on 0.6% of requests; most disagreements revealed an undocumented exception for regional managers, which was either written into policy or removed.

> [!WARNING]
>
> ### Common Pitfall
>
> Externalizing policy without its data. Policies move to a central engine, but attributes reach it through nightly synchronization, so revoked roles stay effective for hours. Define maximum staleness for each attribute used in policy, monitor it and choose push or event-driven updates where it matters.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where policy decision points run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central PDP service | Moderate request volumes; strong consistency needed | Simple to manage; network latency and a central dependency |
> | Sidecar PDPs with central policy distribution | Microservices; low latency required | Fast local decisions; policy and data distribution to operate |
> | Embedded library | Very high volumes; one dominant language | Fastest; harder to keep consistent and to update |

<a id="sec-identity-governance"></a>

## 7.3 Identity Governance and Administration

Identity governance and administration (IGA) decides who should have access, provisions it, reviews it and removes it. It is the process side of authorization: without it, even the best model accumulates excessive access over time. <a href="#fig-7-3">Figure 7.3</a> shows joiner, mover and leaver processes driven by the HR source.



<a id="fig-7-3"></a>

![Joiner, mover and leaver processes driven by the HR source](../../assets/diagrams/rendered/ch07-jml.png)

*Figure 7.3: Joiner, mover and leaver processes driven by the HR source*



<a id="sec_7_3_1"></a>

### 7.3.1 Joiner, Mover and Leaver Processes

**Definition.** Joiner, mover and leaver (JML) processes create, change and remove access as people join the organization, change roles and leave.

**Purpose.** They keep access aligned with each person’s current duties.

**What it includes.** Joiner provisioning triggered by the authoritative source, such as the human resources system, with birthright access for the role. Mover handling that grants new access and removes access no longer needed, with a short overlap where handover requires it. Leaver deprovisioning that disables all access promptly, including federated applications, local accounts, tokens and physical badges. Special cases: rehires, long absences, name changes, contractors converting to employees. Timeliness targets, such as disabling access within one hour of termination.

Each lifecycle event has its own trigger and its own way of failing, as the table summarizes.

<a id="tbl-7-1"></a>



Table 7.1: Joiner, mover and leaver events and their typical failures

| Event | Trigger | Access action | Typical failure |
|:---|:---|:---|:---|
| Joiner | Record created in the human resources system | Birthright access for the role | Access copied from a colleague instead of the role |
| Mover | Change of role or location | Grant new access, remove old access after a short overlap | Access accumulates across moves |
| Leaver | Termination recorded | Disable all access, tokens and badges, such as within one hour | Local accounts and tokens left active |
| Special cases | Rehire, long absence, name change, contractor conversion | Case-specific handling | Duplicate or orphaned identities |



**Why it is needed.** Movers are the main source of excessive access: people take on new roles and keep their old rights. Leavers who retain access are a persistent audit finding and a real risk. Automated JML driven by authoritative events addresses both.

The mover process is the hardest to get right because it needs judgement. Removing all old access on the day of a move breaks handovers; keeping it indefinitely creates accumulation. A practical pattern is to remove old birthright access immediately, keep requested access for a fixed period such as 30 days, and require the new manager to re-request anything still needed.

<a id="sec_7_3_2"></a>

### 7.3.2 Access Requests and Approvals

**Definition.** Access requests let people ask for access beyond their birthright; approvals decide whether to grant it.

**Purpose.** They grant additional access deliberately, with accountability.

**What it includes.** A catalogue of requestable access described in business language. Approval workflows by risk: manager approval for low-risk access, owner and security approval for sensitive access. Time-bound grants with automatic expiry. Justifications recorded with each request. Policy checks before approval, such as separation of duties. Self-service portals integrated with collaboration tools.

**Why it is needed.** Without a catalogue and workflow, access is granted through tickets and favours, with no record of who approved what and why. Time-bound grants prevent temporary needs from becoming permanent rights.

Approval quality depends on what approvers see. An approver shown “Grant APP_FIN_GRP_07” cannot judge the request; one shown “Approve supplier payments up to 50,000 euros in the finance system” can. Investing in readable entitlement descriptions is one of the cheapest ways to improve governance.

<a id="sec_7_3_3"></a>

### 7.3.3 Access Reviews and Certification

**Definition.** Access reviews periodically ask owners or managers to confirm or revoke the access held by people and accounts in their scope.

**Purpose.** They detect access that is no longer needed and provide evidence for auditors.

**What it includes.** Review campaigns by manager, by application owner or by entitlement. Frequency by risk, such as quarterly for privileged and important-service access and yearly for the rest. Risk-based focus: highlighting outliers, dormant access and toxic combinations rather than presenting everything. Automatic revocation when a reviewer removes access or fails to respond. Event-based micro-reviews, such as reviewing access after a move. Metrics: revocation rates and rubber-stamping indicators such as approval of all items in seconds.

Review campaigns can be organized in three ways, each suited to a different question, as the table compares.

<a id="tbl-7-2"></a>



Table 7.2: Ways of organizing access review campaigns

| Campaign by | Reviewer sees | Best at finding |
|:---|:---|:---|
| Manager | All access of each team member | Access that no longer fits a person’s job |
| Application owner | All users of one application | Users who should not reach that application |
| Entitlement | Everyone holding one sensitive entitlement | Excessive holders of privileged or toxic rights |



**Why it is needed.** Reviews are required by many frameworks and catch accumulation that JML misses. Badly designed reviews, however, become rubber stamps: managers approve hundreds of lines they do not understand.

Reducing what needs review is more effective than reviewing harder. Birthright access derived from role needs little review if the role is right; time-bound grants expire on their own; dormant access can be removed automatically. What remains — exceptions, privileged access, outliers — is small enough for reviewers to examine properly.

<a id="sec_7_3_4"></a>

### 7.3.4 Separation of Duties

**Definition.** Separation of duties prevents one person from holding combinations of access that would let them commit and conceal fraud or error.

**Purpose.** It reduces the risk of fraud and serious mistakes in sensitive business processes.

**What it includes.** A ruleset of toxic combinations, such as creating a supplier and approving payments to it, or changing prices and approving refunds. Preventive checks at request and provisioning time. Detective checks across applications, since toxic combinations often span systems. Mitigating controls where separation is impossible, such as small stores with one manager on shift, through independent review of transactions. Ownership of the ruleset by the business and internal control functions.

**Why it is needed.** Fraud often exploits combinations that no single application sees. A governance process that understands entitlements across systems can find and prevent them.

Small sites test separation of duties. A store with one manager on a night shift cannot have two people approve every refund; designing compensating controls, such as daily review of manager refunds by the regional office and automatic alerts on unusual patterns, keeps the control objective without stopping the store.

<a id="sec_7_3_5"></a>

### 7.3.5 Provisioning Standards and SCIM

**Definition.** Provisioning standards define how identities and entitlements are created, updated and removed in target systems; the System for Cross-domain Identity Management (SCIM), defined in <span data-source="rfc-7643">RFC 7643</span> and RFC 7644, is the main open standard for this.

**Purpose.** They make provisioning and deprovisioning automatic and reliable across many applications.

**What it includes.** SCIM’s schema for users and groups and its REST protocol for create, read, update, delete and bulk operations. Connectors for applications that do not support SCIM, using their own APIs, directory groups or, as a last resort, tickets for manual action. Reconciliation that compares the governance system’s view with each application’s actual accounts and flags differences. Just-in-time provisioning through federation for applications that create accounts at first sign-in, with deprovisioning still required.

**Why it is needed.** Manual provisioning is slow and error-prone, and manual deprovisioning is often forgotten. Standard, automatic provisioning makes JML timely and verifiable.

Reconciliation is what makes provisioning trustworthy. Accounts created outside the governance process — local administrators, test accounts, accounts created by suppliers — are invisible until reconciliation finds them. Running it regularly against every connected application turns them into findings with owners.

**Example.** The reference retailer connected 96 applications to its governance system, 61 through SCIM, and introduced quarterly reviews for privileged access and for the 23 important-service applications. By removing dormant access automatically and expiring requested access after 90 days unless renewed, it reduced the number of items in each quarterly campaign by about 70%; revocation rates in reviews rose from 2% to 11%, a sign that reviewers were looking at what mattered.

<a id="sec_7_3_6"></a>

### 7.3.6 Verifying New Hires

**Definition.** Hire verification establishes that the person who starts work, and who receives access, is the person who was interviewed and checked.

**Purpose.** It closes a path in which an attacker is hired, paid and given legitimate access.

**What it includes.** Identity proofing of the new hire at a higher assurance level, such as IAL2 in <span data-source="nist-sp-800-63-4">NIST SP 800-63-4</span>, before the first credential is issued. A live check that links the person in the video interview to the identity document. Equipment shipped only to the verified address, and an alert when it is forwarded. First sign-in from a managed device, followed by enrolment of a passkey in a supervised session. Early signals for the security team: remote-control tools installed in the first days, sign-ins from networks that do not match the stated location, salary paid to accounts that do not match the person. The same rules apply to contractors who receive internal accounts.

**Why it is needed.** Governments have warned since 2022 that operatives of at least one state apply for remote IT jobs under false identities, are hired, and use the access to earn money or steal data. Joiner processes that trust the human resources record pass the attacker’s identity on with full birthright access. Detection is the subject of the *Detection and Response Handbook*.

**Example.** The reference retailer hires about 60 remote engineers a year. After a peer company reported a fraudulent hire, it added a live identity check before the first credential and shipped laptops only to verified addresses. In the first six months, two candidates withdrew when asked to appear for the check, and one laptop forwarding attempt raised an alert. None of the three received access.

> [!WARNING]
>
> ### Common Pitfall
>
> Reviewing everything, every time. Campaigns present thousands of unreadable entitlements to managers, who approve them all to meet the deadline. Reduce what needs review through birthright roles, expiry and dormancy removal, describe entitlements in business language and focus reviews on risk.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle an application that does not support automated provisioning.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Build a custom connector | Important application; stable API | Automated JML; connector to maintain |
> | Federate with just-in-time provisioning and periodic reconciliation | Application supports federation but not provisioning | Accounts created on use; deprovisioning relies on reconciliation |
> | Manual tickets with service levels | Low-risk application; few users | No build effort; slow and error-prone deprovisioning |

<a id="sec-privileged-access"></a>

## 7.4 Privileged and Just-in-Time Access

Privileged access lets an identity change the configuration, security or data of systems at scale. Attackers seek it above all else, because it turns a foothold into control of the estate. Privileged access architecture limits who holds privilege, when, from where and under what monitoring.

<a id="sec_7_4_1"></a>

### 7.4.1 Privilege Tiers and the Control Plane

**Definition.** Privilege tiering separates administrative access into tiers by the scope of control each grants, so that credentials used in a lower tier can never be used to compromise a higher one.

**Purpose.** It contains the spread of compromise between workloads and the systems that control them.

**What it includes.** A top tier for the control plane: identity systems, management planes of clouds and virtualization, deployment pipelines, backup and key management. A middle tier for servers and business applications. A lower tier for user devices. Rules: administrators of a higher tier never sign in to lower-tier systems with higher-tier credentials; each tier has its own accounts, devices and management paths. Enterprise access models published by vendors as labelled examples of this approach.

Each tier holds different systems and keeps its own accounts, devices and management paths, as the table summarizes.

<a id="tbl-7-3"></a>



Table 7.3: Privilege tiers, what their compromise gives and the rule for each

| Tier | Systems | Compromise gives | Rule |
|:---|:---|:---|:---|
| Top: control plane | Identity systems, cloud and virtualization management, pipelines, backup, key management | Control of the whole estate | Administered only from privileged access workstations |
| Middle | Servers and business applications | Control of those systems and their data | Separate accounts from the top tier |
| Lower | User devices | Control of a user’s device and sessions | Never signed in to with higher-tier credentials |



**Why it is needed.** The most common path to full compromise is an administrator signing in to a compromised workstation or server, leaving credentials that the attacker harvests and reuses upwards. Tiering cuts that path, as the attack-path analysis in <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> demonstrated.

Tiering is a design principle, not a product. It requires changes to how support is delivered, how tools are deployed and how accounts are organized. The hardest cases are management tools installed everywhere with high privileges, such as monitoring and software distribution agents; they effectively belong to the top tier and must be protected as such.

<a id="sec_7_4_2"></a>

### 7.4.2 Privileged Access Workstations and Paths

**Definition.** A privileged access workstation (PAW) is a hardened, dedicated device used only for administrative work; a privileged access path is the controlled route from that device to the systems being administered.

**Purpose.** They protect administrative sessions from compromise of everyday devices and networks.

**What it includes.** Hardened devices with restricted software, no email or general web browsing, and phishing-resistant authentication. Jump hosts or privileged access gateways through which administrative sessions pass. Network rules that accept administrative protocols only from those paths. Cloud management access restricted to compliant devices through conditional access. Session recording on privileged paths for sensitive systems.

**Why it is needed.** An administrator’s everyday laptop is exposed to phishing, malicious websites and information-stealing malware. Credentials and sessions used from it are exposed too. A dedicated device and path remove that exposure.

Virtualized and cloud-hosted workstations can reduce the cost of PAWs, but they must not run on, or be managed from, the everyday device they are meant to isolate from. The isolation property — that compromise of the everyday environment does not reach administrative credentials — is what matters, and it should be tested.

<a id="sec_7_4_3"></a>

### 7.4.3 Vaulting, Brokering and Session Control

**Definition.** Credential vaulting stores privileged credentials in a protected vault; brokering injects them into sessions without revealing them to users; session control monitors and records privileged sessions.

**Purpose.** They prevent privileged credentials from being known, shared or reused, and make privileged actions accountable.

**What it includes.** Vaults for shared and service account credentials, with automatic rotation after use or on a schedule. Brokered sessions in which the user never sees the password or key. Session recording and keystroke logging for high-risk systems, with retention and review rules. Command filtering for certain platforms. Integration with ticketing to link sessions to approved changes. Discovery of privileged accounts across systems, including local accounts.

**Why it is needed.** Shared administrator passwords written in spreadsheets, embedded in scripts or reused across systems are a common cause of large incidents. Vaulting and brokering remove them; recording provides evidence and deters misuse.

Discovery is the first and often most revealing step. Organizations routinely find several times more privileged accounts than they expected, including local administrators, embedded service accounts and supplier accounts, as the failure scenario in <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> illustrated. A vault protects only the accounts it knows about.

<a id="sec_7_4_4"></a>

### 7.4.4 Just-in-Time and Just-Enough Access

**Definition.** Just-in-time (JIT) access grants privilege only when needed and for a limited time; just-enough access (JEA) grants only the specific privileges needed for the task.

**Purpose.** They remove standing privilege, so that a compromised account has no privileges most of the time.

**What it includes.** Eligible rather than active role assignments, activated on request. Activation with justification, ticket reference and, for sensitive roles, approval. Time limits, such as one to eight hours. Fine-grained administrative roles and constrained endpoints that allow only specific commands. Automatic revocation at expiry. Pre-approved activation for routine tasks with low risk. Metrics: number of standing privileged assignments, activation volumes and approval times.

**Why it is needed.** Standing privilege means that every privileged account is a target every day. Removing it shrinks the window in which a stolen credential is useful from always to the duration of an approved task.

JIT succeeds only if activation is fast and reliable. If elevating takes an hour, administrators will lobby for exceptions; if the elevation service fails during an incident, nobody can act. Activation service levels, high availability and emergency procedures are part of the design, as the worked example in <a href="#sec-authorization-worked-example">Section 7.6</a> shows.

<a id="sec_7_4_5"></a>

### 7.4.5 Break-Glass and Emergency Access

**Definition.** Break-glass access provides emergency privileged access when normal paths fail, through accounts or procedures reserved for that purpose.

**Purpose.** It ensures the organization can recover from outages or incidents that disable normal privileged access.

**What it includes.** A small number of emergency accounts excluded from dependencies that could fail, such as conditional access tied to a failed service, with strong authentication stored securely. Sealed procedures for retrieving credentials, often requiring two people. Immediate alerts on any use. Regular tests of the procedure. Post-use review and credential rotation. Geographic distribution where sites must recover independently.

**Why it is needed.** Every control that protects privileged access can fail: the identity provider, the vault, the PAM service, the network path. Without break-glass, an outage of these controls becomes an outage of the whole estate.

Break-glass accounts are high-value targets and are often neglected. Their existence must be known only to those who need it, their use must be impossible without detection, and their procedure must be tested often enough that people can execute it under stress. An untested break-glass procedure is a hope, not a control.

**Example.** The reference retailer defined three privilege tiers, moved all top-tier administration to 42 privileged access workstations, vaulted 1,900 privileged credentials after discovery found nearly three times the expected number, and replaced standing administrative role assignments with eligible assignments activated just in time. Top-tier activation required approval by a second administrator; middle-tier activation for store systems required a linked incident or change ticket.

> [!WARNING]
>
> ### Common Pitfall
>
> Vaulting what you know. The vault holds the domain administrator and cloud root credentials, while hundreds of local administrator accounts, embedded service credentials and supplier accounts remain unknown. Run privileged account discovery across every platform, including local accounts, before declaring privileged access controlled.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how administrators obtain privilege for routine work.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Standing privileged accounts | Very small teams; no PAM capability yet | Simple; every account is a permanent target |
> | JIT activation with justification | Most administrative roles | Removes standing privilege; activation service must be fast and resilient |
> | JIT with approval and session recording | Control plane and crown-jewel systems | Strongest control and accountability; slower and costlier to operate |

<a id="sec-third-party-access"></a>

## 7.5 Third-Party and B2B Access

Suppliers, partners, contractors and customers’ businesses increasingly need access to the organization’s systems. Their access is often the least governed: created in a hurry, owned by nobody and removed late or never. Many serious incidents began with a supplier’s credentials. <a href="#fig-7-4">Figure 7.4</a> shows governed supplier access through a zero trust gateway.



<a id="fig-7-4"></a>

![Governed supplier access through a zero trust gateway](../../assets/diagrams/rendered/ch07-third-party-access.png)

*Figure 7.4: Governed supplier access through a zero trust gateway*



<a id="sec_7_5_1"></a>

### 7.5.1 Third-Party Access Patterns

**Definition.** Third-party access patterns are the ways external parties obtain access: federation from their identity provider, guest accounts in the organization’s provider, local accounts in applications, and remote access to infrastructure.

**Purpose.** Choosing patterns deliberately determines who controls the external identity and how access is governed.

**What it includes.** Federation, where the partner authenticates its own users and the organization trusts the assertion, with the partner responsible for joiners and leavers. Guest accounts, where the organization’s provider holds an account linked to the external identity. Local accounts, created inside an application, to be avoided except where nothing else is possible. Remote infrastructure access for support suppliers, through a privileged access path. API access for system-to-system integration, using client credentials and certificates (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>).

**Why it is needed.** Each pattern places responsibility differently. Federation delegates the lifecycle to the partner, which is efficient if the partner is reliable and the contract enforces it; guest accounts keep control but add administration; local accounts escape governance entirely.

The pattern should match the relationship. A large partner with mature identity management can be federated; a small supplier with three technicians may be better served by guest accounts with phishing-resistant authentication issued by the organization. The choice belongs in the supplier onboarding process, not in each application team’s improvisation.

<a id="sec_7_5_2"></a>

### 7.5.2 Sponsorship and Lifecycle

**Definition.** Sponsorship assigns an internal person accountable for each external identity and its access; the external lifecycle defines how that access starts, is reviewed and ends.

**Purpose.** It ensures every external access has an owner and an end.

**What it includes.** A sponsor for every external identity, usually the manager of the relationship. Mandatory end dates aligned with contracts or engagements. Periodic attestation by the sponsor. Automatic expiry when the end date passes or the sponsor leaves without handing over. Links to the supplier record in the third-party risk process (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>). Notification to sponsors of upcoming expiries.

**Why it is needed.** External identities have no human resources record to drive deprovisioning. Without sponsors and end dates, they persist indefinitely; audits regularly find accounts for suppliers whose contracts ended years ago.

Sponsor departure is a frequent gap. When the sponsor leaves, their external identities become orphans. The governance process should treat a sponsor’s departure as a trigger to reassign or expire every external identity they sponsored.

<a id="sec_7_5_3"></a>

### 7.5.3 Supplier Remote Access

**Definition.** Supplier remote access is the route by which external support staff reach internal systems to maintain them.

**Purpose.** It enables support while limiting what suppliers can reach and recording what they do.

**What it includes.** Access through a zero trust gateway or privileged access path rather than a network VPN, granting access to specific systems rather than networks. Per-session approval for sensitive systems, with time windows. Phishing-resistant authentication of individual supplier staff, not shared supplier accounts. Session recording and monitoring. Contractual requirements for the supplier’s own security, including endpoint protection on devices used for access.

**Why it is needed.** Supplier remote access has been the entry point for many ransomware and payment-card breaches. Network-level access lets a compromised supplier device reach far more than the system it was meant to support.

The ransomware analysis in <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> placed supplier remote access on the main path to store systems, and moving it behind the zero trust gateway with per-session approval was part of the chosen option. The same reasoning applies to any supplier with administrative access: the access should be as narrow, as short and as visible as the work allows.

<a id="sec_7_5_4"></a>

### 7.5.4 B2B Authorization and Delegated Administration

**Definition.** B2B authorization governs what a partner organization and its users may do; delegated administration lets a partner manage its own users’ access within limits set by the organization.

**Purpose.** It scales partner access without the organization administering every partner user.

**What it includes.** Organization-level entitlements: what a partner as a whole may access. Partner administrators who assign those entitlements to their own users. Limits that partners cannot exceed. Tenant or organization attributes in tokens, enforced in policy. Audit of partner administrator actions. Offboarding of a whole partner organization at contract end.

**Why it is needed.** Large partner ecosystems — franchisees, marketplace sellers, logistics providers — can involve thousands of users. Central administration does not scale; uncontrolled self-service is unsafe. Delegated administration within limits balances the two.

Organization attributes must be enforced, not just carried. A marketplace seller’s user should never see another seller’s orders, even if both hold the same role. Policies must check the organization attribute on every request, and tests should include cross-tenant attempts, as <a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a> discusses for customer and partner identity.

<a id="sec_7_5_5"></a>

### 7.5.5 Monitoring and Offboarding External Access

**Definition.** Monitoring tracks how external identities use their access; offboarding removes that access completely when the relationship ends.

**Purpose.** It detects misuse and ensures nothing remains after the end.

**What it includes.** Baselines of normal external access, such as working hours, systems and volumes. Alerts on unusual patterns. Dormancy detection and automatic suspension. Offboarding checklists covering federation trusts, guest accounts, local accounts, API credentials, certificates, VPN profiles and physical badges. Verification after offboarding that no access remains.

**Why it is needed.** External access is harder to monitor because external users are less known and their devices are outside the organization’s control. Offboarding is often partial: the guest account is removed, but an API key or local account remains.

Credentials outside the identity provider are the usual leftovers. API keys, certificates and local accounts issued to a supplier for an integration rarely appear in the governance system. Recording them against the supplier record at issuance is what makes complete offboarding possible.

**Example.** The reference retailer moved 31 support suppliers from network VPN access to the zero trust gateway, with named staff accounts, phishing-resistant authentication and per-session approval for store and payment systems. Every external identity received a sponsor and an end date; the first attestation campaign removed 1,240 of 3,900 external accounts, including 210 for suppliers whose contracts had ended.

> [!WARNING]
>
> ### Common Pitfall
>
> Shared supplier accounts. A support supplier uses one account for all its technicians, so no action can be attributed to a person and the password survives staff turnover at the supplier. Require named accounts for every external person, with phishing-resistant authentication and a sponsor.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a partner’s users authenticate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Federation from the partner’s provider | Mature partner; contract enforces lifecycle and assurance | Partner manages users; depends on the partner’s controls |
> | Guest accounts in the organization’s provider | Small partners; organization needs control | Consistent assurance; more administration and sponsorship |
> | Local accounts in the application | No other option; very low risk | Fast to set up; outside governance, likely to be orphaned |

<a id="sec-authorization-worked-example"></a>

## 7.6 Worked Example — Removing Standing Privilege from Store Systems

**Context and constraints.** The attack-path analysis of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> found 2,140 identities with a path to domain administrator rights, most of them through store systems. Store managers were local administrators of back-office PCs so they could install printer drivers and updates; the 46-person store support team held permanent administrative rights on all store servers and PCs; three suppliers maintained point-of-sale and monitoring software with shared accounts and standing rights; and 1,180 standing privileged role assignments existed across the estate. Stores could not tolerate support delays: a failed till during trading needed fixing within minutes, and the store sales service tolerated two hours offline at most. The programme had nine months to bring the identity path count below 50, the target agreed with the risk committee.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-7-4"></a>



Table 7.4: Options considered for removing standing privilege from store systems

| Option | Description | Main drawback |
|:---|:---|:---|
| Restrict and monitor standing rights | Keep standing rights but reduce their scope and add monitoring | Paths remain; relies on detection being fast enough |
| Full PAM with approval for every elevation | Remove all standing rights; every elevation needs a second person’s approval | Too slow for store trading incidents; likely bypasses |
| Tiering, JIT with ticket-linked self-activation, approval only for top tier | Remove local admin from store staff, give support eligible roles activated against a ticket, approval for control plane only | Requires reliable PAM and ticketing integration and a strong emergency path |



**Outcome.** The retailer chose the third option. Store managers lost local administrator rights; printer drivers and common updates were delivered through software distribution and a self-service catalogue. Store support staff received eligible roles scoped by region, activated for up to four hours against an open incident or change ticket, without approval; activation was logged and sampled weekly. Supplier staff moved to named accounts on the zero trust gateway with per-session approval. Top-tier roles required approval by a second administrator and use of a privileged access workstation. Store servers became middle-tier systems, administered only through the privileged access path. <a href="#fig-7-5">Figure 7.5</a> shows just-in-time privileged access to store systems.



<a id="fig-7-5"></a>

![Just-in-time privileged access to store systems](../../assets/diagrams/rendered/ch07-jit-access.png)

*Figure 7.5: Just-in-time privileged access to store systems*



**Costs and measures.** The programme took eight months and about 1,600 days of effort, plus licences for the privileged access platform. Standing privileged role assignments fell from 1,180 to 64, most of the remainder being break-glass and service accounts under vault control. Identities with a path to domain administrator rights fell from 2,140 to 37, as <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> reported. Store support activated about 1,900 elevations a month, with a median activation time of 40 seconds; store incident resolution times did not change measurably. Self-service catalogue requests from stores replaced about 600 support tickets a month.

**Failure scenario.** On the Saturday of a major sales weekend, the privileged access platform’s activation service failed after a certificate expired. For 50 minutes, nobody in store support could elevate. Break-glass procedures existed, but the sealed credentials were kept at head office and needed two named managers to retrieve; a till configuration fault in 12 stores waited until the service was restored. The retailer automated certificate renewal and monitoring for the platform, deployed a second activation service in another region, distributed break-glass credentials to three regional offices with the same two-person rule and alerting, and added a quarterly break-glass exercise during trading hours.

> [!NOTE]
>
> ### Review Checklist — Authorization and Access Governance
>
> - □ Authorization models are chosen per domain, and every access decision can be explained.
> - □ Shared policies are externalized, versioned and tested, with defined attribute staleness.
> - □ Object-level authorization is enforced in the service that owns the data.
> - □ Joiner, mover and leaver processes are driven by authoritative events with timeliness targets.
> - □ Access reviews focus on risk, and dormant and expired access is removed automatically.
> - □ Standing privilege is replaced by tiered, just-in-time access with resilient activation and tested break-glass.
> - □ Every external identity has a sponsor, a scope and an end date, and offboarding covers credentials outside the identity provider.

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- Authorization can be expressed by role, attribute, relationship or scope; each fits a different problem, and most estates need more than one model.
- Externalized authorization moves decisions to a policy decision service, so policies can be reviewed as a whole and changed without code releases.
- Identity governance and administration decides who should have access, provisions it, reviews it and removes it; without it, access accumulates over time.
- Privileged access turns a foothold into control of the estate, so standing privilege should give way to just-in-time activation with justification and, where needed, approval.
- Third-party and B2B access is often the least governed, created in a hurry and removed late, and needs the same lifecycle as workforce access.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  When does a domain need ABAC or ReBAC rather than RBAC (<a href="#sec-authorization-models">Section 7.1</a>)?
2.  Where can policy decision points run, and what does each placement mean for latency, availability and consistency (<a href="#sec-externalized-authorization">Section 7.2</a>)?
3.  How should an application that does not support automated provisioning be governed (<a href="#sec-identity-governance">Section 7.3</a>)?
4.  What are the trade-offs between standing privileged accounts, just-in-time activation and just-in-time with approval and session recording (<a href="#sec-privileged-access">Section 7.4</a>)?
5.  In removing standing privilege from store systems, why did a certificate expiry stop store support from elevating, and what changes made the break-glass path usable (<a href="#sec-authorization-worked-example">Section 7.6</a>)?

<a id="sec_7_8"></a>

## 7.8 Further Reading

<!-- library:further-reading ch07 -->

- Hu, V. C., Ferraiolo, D., Kuhn, R., Schnitzer, A., Sandlin, K., Miller, R. and Scarfone, K. *Guide to Attribute Based Access Control (ABAC) Definition and Considerations*. NIST Special Publication 800-162, 2014.
- Ferraiolo, D. F., Kuhn, D. R. and Chandramouli, R. *Role-Based Access Control*, 2nd ed. Artech House, 2007.
- Pang, R. et al. “Zanzibar: Google’s Consistent, Global Authorization System”. *USENIX Annual Technical Conference*, 2019.
- Ray, J. *Policy as Code: Improving Cloud Native Security*. O’Reilly, 2024.
- Madden, N. *API Security in Action*. Manning, 2020.
- Hunt, P., Grizzle, K., Wahlstroem, E. and Mortimore, C. *System for Cross-domain Identity Management: Core Schema*. IETF RFC 7643, 2015.
- ISO/IEC 27002:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Controls*.

<!-- /library -->

---

← [6. Identity Architecture](ch06-identity-architecture.md) · [Contents](../../README.md) · [8. Customer and Partner Identity](ch08-customer-and-partner-identity.md) →
