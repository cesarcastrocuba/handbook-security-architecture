← [8. Customer and Partner Identity](ch08-customer-and-partner-identity.md) · [Contents](../../README.md) · [10. Zero Trust Architecture in Depth](ch10-zero-trust-architecture.md) →

<a id="sec-workload-machine-identity"></a>

# 9. Workload and Machine Identity

Most identities in a modern estate are not people. Services call services, pipelines deploy to clouds, batch jobs read databases, devices report telemetry, and increasingly AI agents act on behalf of users. Each of these needs an identity and a way to prove it. Historically that proof was a secret: a password in a configuration file, an API key in an environment variable, a cloud access key on a build server. Such secrets leak through code repositories, logs, images and backups, and they rarely expire. Many of the largest cloud breaches began with one. Workload and machine identity replaces stored secrets with identities issued by platforms, attested at runtime and expressed as short-lived credentials. This chapter covers the inventory of non-human identities, workload identity federation, the elimination of long-lived secrets, certificates and short-lived credentials, and identity for AI agents. The *Solutions Architecture Handbook* introduces workload authentication for one solution in [Section 13.2.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_2_5), the *Enterprise Architecture Handbook* treats machine identity as an enterprise capability in [Section 15.4.5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec_15_4_5), and the *Software Architecture Handbook* covers secrets handling in code in [Section 18.5.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec_18_5_1). *Secure Software Delivery* covers secrets in pipelines and repositories; this chapter covers the architecture that makes most of those secrets unnecessary.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say how many service accounts, API keys and certificates exist, or who owns them.
> - Secrets appear in code repositories, container images or build logs.
> - A certificate expiry has caused an outage in the last year.
> - Pipelines and services hold cloud access keys that never rotate.
> - Teams are building AI agents that call internal APIs with broad, shared credentials.

> [!TIP]
>
> ### Key Takeaway
>
> Inventory every non-human identity with an owner, let platforms issue workload identities based on attestation, federate those identities to clouds and services instead of storing keys, automate certificates with short lifetimes, keep the few remaining secrets dynamic and vaulted, and give AI agents their own scoped, delegated and auditable identities.

<a id="sec-non-human-identity-inventory"></a>

## 9.1 Non-Human Identity Inventory

Non-human identities are the service accounts, application registrations, cloud roles, API keys, certificates, tokens and device identities that systems use to authenticate. They usually outnumber human identities many times over and are governed far less. An inventory is the starting point for every improvement. <a href="#fig-9-1">Figure 9.1</a> shows kinds of non-human identity in the first inventory.



<a id="fig-9-1"></a>

![Kinds of non-human identity in the first inventory](../../assets/diagrams/rendered/ch09-nhi-inventory.png)

*Figure 9.1: Kinds of non-human identity in the first inventory*



<a id="sec_9_1_1"></a>

### 9.1.1 Types of Non-Human Identity

**Definition.** Non-human identities are identities used by software, devices or automated processes rather than by people, together with the credentials that prove them.

**Purpose.** Classifying them shows where each type lives, how it authenticates and what controls apply.

**What it includes.** Service accounts in directories and databases. Application registrations and service principals in identity providers and clouds. Cloud roles assumed by workloads. Workload identities issued by platforms such as container orchestrators and service meshes. API keys and client secrets issued by internal and external services. X.509 certificates for TLS, mutual TLS, code signing and devices. Tokens issued to pipelines and automation. Device identities for laptops, handhelds, terminals and sensors (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). AI agent identities (<a href="#sec-ai-agent-identity">Section 9.5</a>).

The types differ in who issues them and in how their credentials leak, as the table summarizes.

<a id="tbl-9-1"></a>



Table 9.1: Types of non-human identity and their main risks

| Type | Issued by | Typical credential | Main risk |
|:---|:---|:---|:---|
| Service account | Directory or database | Static password | Never rotated, shared between systems |
| Application registration or service principal | Identity provider or cloud | Client secret or certificate | Secrets copied into code and configuration |
| Cloud role or workload identity | Cloud or container platform | Short-lived token | Over-broad permissions |
| API key or client secret | Internal or external service | Static key | Leaks through repositories and logs |
| Certificate | Public or private certificate authority | Key pair | Expiry outages, weak key protection |
| Pipeline or automation token | Source control and build systems | Token | Reach into production from the pipeline |
| AI agent identity | Agent platform | Workload identity plus delegated tokens | Actions beyond the principal’s intent |



**Why it is needed.** Each type has different issuance, storage, rotation and revocation mechanisms. A programme that addresses only directory service accounts misses the cloud keys, API tokens and certificates where most current risk lies.

The credential matters more than the identity label. Two service principals with the same permissions can have very different risk if one authenticates with a federated, short-lived token and the other with a client secret that has not changed in three years. Inventories should therefore record the credential type and lifetime for every identity, not just its existence.

<a id="sec_9_1_2"></a>

### 9.1.2 Discovery Sources

**Definition.** Discovery sources are the systems from which non-human identities and their credentials can be enumerated.

**Purpose.** They make the inventory complete enough to govern.

**What it includes.** Directories and identity providers for service accounts and application registrations. Cloud provider APIs for roles, keys and workload identities. Container platforms and service meshes for workload identities and certificates. Certificate transparency logs and network scans for public and internal certificates. Secrets managers for stored secrets. Code, image and log scanning for leaked secrets. API gateways and partner portals for keys issued to clients. Configuration management databases and infrastructure-as-code repositories.

**Why it is needed.** No single source sees everything. Certificates installed by hand on appliances, keys created in a supplier’s portal and service accounts in legacy databases are found only by looking in the places they live.

Leaked secrets are a discovery source in their own right. Secret scanning across repositories, container images, build logs and collaboration tools regularly finds credentials that no inventory knew about, often for production systems. Each finding is both an incident to handle and a gap in the inventory to close.

<a id="sec_9_1_3"></a>

### 9.1.3 Ownership and Purpose

**Definition.** Ownership assigns each non-human identity to an accountable team and records the purpose it serves.

**Purpose.** It ensures that every identity can be reviewed, rotated, changed or removed by someone who understands it.

**What it includes.** An owning team, not an individual, so ownership survives staff changes. A purpose statement linking the identity to the system and function that uses it. Links to the architecture repository for the consuming and target systems. Creation through pipelines or platform requests that capture ownership at birth. Handling of orphans: identities without owners are restricted, then disabled after notice.

**Why it is needed.** Unowned identities cannot be safely changed: nobody knows what breaks if their permissions are reduced or their credential is rotated. They therefore keep their excessive privileges indefinitely and become ideal persistence for attackers.

Capturing ownership at creation is far cheaper than reconstructing it later. Platforms that create service identities only through requests or pipelines, and that require an owning team and purpose as mandatory fields, prevent the orphan problem from recurring after the initial clean-up.

<a id="sec_9_1_4"></a>

### 9.1.4 Privilege and Usage Analysis

**Definition.** Privilege and usage analysis compares the permissions each non-human identity holds with the permissions it actually uses.

**Purpose.** It finds over-privileged identities and supports least privilege.

**What it includes.** Permission inventories from clouds, directories and applications. Usage data from access logs and cloud activity records over a representative period. Identification of unused permissions, unused identities and identities with administrative rights. Recommendations for reduced permission sets. Attack-path analysis that includes non-human identities, since service accounts often bridge tiers and environments (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>).

**Why it is needed.** Service identities are often granted broad permissions at creation, “to make it work”, and never reduced. They frequently hold more privilege than any individual administrator and are watched far less.

Usage-based reduction must allow for rare but legitimate operations. A disaster recovery job may run once a quarter; a year-end batch once a year. Analysis periods should cover these cycles, and reductions should be tested in lower environments or applied with monitoring and a fast rollback.

<a id="sec_9_1_5"></a>

### 9.1.5 Lifecycle and Governance

**Definition.** Non-human identity lifecycle governs creation, credential rotation, review and retirement of non-human identities.

**Purpose.** It applies to machines the same discipline that joiner, mover and leaver processes apply to people.

**What it includes.** Creation through platforms and pipelines with ownership, purpose and least privilege. Credential policies by type: federation preferred, short-lived certificates next, vaulted dynamic secrets after that, static secrets only by exception. Rotation schedules and automated rotation where static credentials remain. Periodic owner attestation. Retirement when the consuming system is decommissioned, triggered from the architecture repository. Metrics: share of identities with owners, share using federated or short-lived credentials, number of static secrets older than policy.

**Why it is needed.** Without lifecycle governance, non-human identities accumulate with every project and are never removed. Decommissioned systems leave behind identities that still work.

Decommissioning is the gap most often missed. When a system is retired, its own accounts are usually disabled, but identities it held in other systems — a database login, an API key at a partner, a role in a cloud account — often remain. Linking each identity to its consuming system in the architecture repository lets retirement trigger a complete clean-up.

**Example.** The reference retailer’s first non-human identity inventory found about 9,400 identities: 2,100 directory service accounts, 1,700 cloud roles and service principals, 3,100 certificates, 1,900 API keys and client secrets and about 600 database logins. About 31% had no identifiable owner. Over a year, 2,300 unused identities were removed, every remaining identity received an owning team, and new service identities could be created only through platform requests or pipelines that recorded owner and purpose.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting identities but not credentials. The inventory lists service accounts and their permissions but not how they authenticate, so a federated identity and one with a three-year-old static secret look the same. Record credential type, location and age for every non-human identity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle a non-human identity with no identifiable owner.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Disable immediately | Usage data shows no recent activity | Fast clean-up; risk of breaking a rare job |
> | Restrict permissions and monitor, then disable after notice | Identity is active but unowned | Safer; takes longer and needs follow-up |
> | Assign provisional ownership to the platform team | Identity is critical and active | Keeps service running; platform team carries risk until the real owner is found |

<a id="sec-workload-identity-federation"></a>

## 9.2 Workload Identity Federation

Workload identity federation lets a workload prove who it is using a credential issued by the platform it runs on, and exchange that credential for access to other systems, without any stored secret. It is the machine equivalent of single sign-on and the core pattern of secretless architecture. <a href="#fig-9-2">Figure 9.2</a> shows workload identity federation and token exchange.



<a id="fig-9-2"></a>

![Workload identity federation and token exchange](../../assets/diagrams/rendered/ch09-workload-federation.png)

*Figure 9.2: Workload identity federation and token exchange*



<a id="sec_9_2_1"></a>

### 9.2.1 Platform-Issued Workload Identity

**Definition.** Platform-issued workload identity is an identity assigned by the runtime platform — a cloud, a container orchestrator, a service mesh or a pipeline — to a workload, with credentials the platform issues and rotates automatically.

**Purpose.** It removes the need for workloads to store secrets to prove their identity.

**What it includes.** Cloud managed identities attached to virtual machines, functions and containers. Kubernetes service account tokens projected into pods, bound to the pod, with an audience and an expiry. Service mesh identities expressed as certificates. Pipeline identities expressed as signed tokens issued by the continuous integration system for each job. An identity naming scheme that encodes environment, system and workload.

**Why it is needed.** If the platform knows which workload is running, it can vouch for it. Asking the workload to carry a secret duplicates that knowledge in a form that can be stolen.

The strength of platform identity depends on the platform’s own security. A compromised node can request identities for the workloads it hosts; a misconfigured pipeline can issue tokens to untrusted jobs. Workload identity therefore shifts the protection effort to platform hardening and attestation, covered in the next unit and in <a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>.

<a id="sec_9_2_2"></a>

### 9.2.2 Attestation

**Definition.** Attestation is the process by which a platform verifies properties of a node or workload — where it runs, what it is, what code it executes — before issuing it an identity.

**Purpose.** It ensures that identities are issued only to the workloads they describe.

**What it includes.** Node attestation using cloud instance identity documents, trusted platform modules or join tokens. Workload attestation using selectors such as namespace, service account, container image digest or process attributes. Policies mapping attested properties to identities. Integration with supply chain evidence, such as requiring signed images with provenance before issuing an identity to a workload (as [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch13-build-integrity-and-provenance.md#sec-verification-admission) describes). Confidential computing attestation for workloads that need hardware-backed guarantees.

**Why it is needed.** Identity without attestation is a label anyone can claim. Attestation ties the identity to verifiable facts about the workload and its environment.

Image-based attestation connects identity to the supply chain. If a workload receives its production identity only when it runs an image signed by the organization’s pipeline with verified provenance, an attacker who deploys a tampered image gets no useful identity. That link makes software supply chain controls effective at runtime.

<a id="sec_9_2_3"></a>

### 9.2.3 Federating to Clouds and Services

**Definition.** Federation to clouds and services exchanges a workload’s platform-issued token for credentials in another system, such as a cloud account, a database or a software-as-a-service API.

**Purpose.** It gives workloads access across platforms without stored keys.

**What it includes.** Cloud workload identity federation, in which a cloud trusts an external OpenID Connect issuer and exchanges its tokens for short-lived cloud credentials. Trust policies restricting which issuer, subject and audience may assume which role. Pipeline federation, in which deployment jobs exchange their per-job token for cloud credentials scoped to one environment. Token exchange (RFC 8693) for internal services. Database authentication using cloud identity tokens where supported.

**Why it is needed.** Cross-platform access is where static keys concentrate: the pipeline that deploys to the cloud, the on-premises job that reads cloud storage, the service in one cloud that calls another. Federation removes those keys.

Trust policies are the critical configuration. A policy that trusts any token from a continuous integration issuer, without restricting the repository, branch and environment, lets any project on that system assume the role. Conditions on subject claims must be specific, and they should be tested by attempting access from unauthorized repositories and branches.

<a id="sec_9_2_4"></a>

### 9.2.4 SPIFFE and Cross-Platform Identity

**Definition.** The Secure Production Identity Framework for Everyone (<span data-source="spiffe-spec">SPIFFE</span>), a graduated Cloud Native Computing Foundation project, defines a standard for workload identity across heterogeneous platforms; SPIRE is its reference implementation.

**Purpose.** It provides one identity model for workloads on clouds, containers, virtual machines and bare metal.

**What it includes.** SPIFFE IDs, URIs of the form `spiffe://trust-domain/path` that name workloads. SPIFFE Verifiable Identity Documents (SVIDs), as X.509 certificates or JWTs, short-lived and automatically rotated. The Workload API, through which workloads obtain their SVIDs locally without secrets. Trust bundles and federation between trust domains. SPIRE’s server and agents, with node and workload attestation plugins.

**Why it is needed.** Each cloud and platform has its own identity model. Organizations that run across several need a common identity for service-to-service authentication; SPIFFE provides one without tying it to a vendor.

SPIFFE is an option, not a requirement. Organizations that run almost entirely in one cloud may find its native workload identity sufficient. SPIFFE’s value grows with heterogeneity: several clouds, on-premises platforms, edge sites such as stores and distribution centres, and the need for one policy model across them.

<a id="sec_9_2_5"></a>

### 9.2.5 Service-to-Service Authorization

**Definition.** Service-to-service authorization decides which workloads may call which services and operations, based on their verified identities.

**Purpose.** It applies least privilege between services, so that one compromised workload cannot call everything.

**What it includes.** Authorization policies keyed on workload identity, enforced by service meshes, gateways or service code. Default deny between services, with explicit allow rules per caller and operation. Combination with user context where requests act on behalf of users, through token exchange (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Policies managed as code in the externalized authorization architecture of <a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>. Visibility of actual service-to-service traffic to derive and verify policies.

**Why it is needed.** Mutual authentication without authorization only tells a service who is calling; it does not stop a compromised low-value service from calling the payment API. Identity-based authorization turns workload identity into containment.

Deriving policies from observed traffic is a practical start. A service mesh or network flow analysis shows which services actually call which others; turning that into allow rules, reviewing exceptions and then switching to default deny achieves least privilege without guessing.

**Example.** The reference retailer used its cloud provider’s native workload identities for cloud services and a SPIFFE-based identity system across its container platform, its on-premises data centre and the enclave gateways in stores and distribution centres. Deployment pipelines federated to cloud accounts with trust policies restricted to protected branches of specific repositories, which removed 140 cloud access keys from the continuous integration system.

> [!WARNING]
>
> ### Common Pitfall
>
> Loose federation trust policies. A cloud role trusts every token from the continuous integration issuer, so any project, branch or fork can assume production access. Restrict trust policies by issuer, subject, repository, branch and environment, and test them with unauthorized callers.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the workload identity system for a multi-platform estate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Native identity per platform | Estate concentrated on one cloud | Simplest, well integrated; inconsistent across platforms |
> | SPIFFE-based identity across platforms | Several clouds, on-premises and edge sites | One identity model and policy; another critical system to operate |
> | Service mesh identity only | Container-centric estate | Strong within the mesh; workloads outside need another solution |

<a id="sec-eliminating-secrets"></a>

## 9.3 Eliminating Long-Lived Secrets

Even with federation, some secrets remain: legacy databases that only accept passwords, external APIs that only issue keys, devices that cannot run modern protocols. The goal is to make these few secrets dynamic, vaulted and short-lived, and to make leaks detectable and recoverable. <a href="#fig-9-3">Figure 9.3</a> shows steps towards eliminating long-lived secrets.



<a id="fig-9-3"></a>

![Steps towards eliminating long-lived secrets](../../assets/diagrams/rendered/ch09-secret-elimination.png)

*Figure 9.3: Steps towards eliminating long-lived secrets*



<a id="sec_9_3_1"></a>

### 9.3.1 The Secret Elimination Hierarchy

**Definition.** The secret elimination hierarchy orders credential options from most to least preferred: no secret through federation, short-lived certificates, dynamic secrets, vaulted static secrets with rotation, and static secrets in configuration only by exception.

**Purpose.** It gives teams a clear default and a way to justify departures.

**What it includes.** Federation and platform identity first (<a href="#sec-workload-identity-federation">Section 9.2</a>). Short-lived certificates issued automatically (<a href="#sec-certificates-short-lived">Section 9.4</a>). Dynamic secrets created on demand by a secrets manager with a short lease, such as database credentials valid for an hour. Static secrets stored in a secrets manager, retrieved at runtime and rotated automatically. Static secrets in configuration files or environment variables, permitted only with a recorded exception and a migration plan.

The hierarchy ranks credential approaches from the most to the least preferred, as the table shows.

<a id="tbl-9-2"></a>



Table 9.2: The secret elimination hierarchy

| Rank | Approach | Typical lifetime | Condition |
|:---|:---|:---|:---|
| 1 | Federation and platform identity | Minutes | Default for workloads |
| 2 | Short-lived certificates issued automatically | Hours to days | Where mutual TLS or signing is needed |
| 3 | Dynamic secrets from a secrets manager | Lease, such as one hour | Systems that accept generated credentials |
| 4 | Vaulted static secrets, rotated automatically | Rotation period | Systems that cannot use the above |
| 5 | Static secrets in configuration or environment variables | Until changed by hand | Only with a recorded exception and migration plan |



**Why it is needed.** “Use a vault” is not enough; a vault full of static, never-rotated secrets has only moved the problem. The hierarchy pushes each integration towards the strongest option it supports.

The hierarchy also guides procurement. Suppliers whose products accept only static API keys or local passwords push every integration to the bottom of the hierarchy. Requiring support for federation, certificates or at least automatable rotation in procurement criteria (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>) raises the floor over time.

<a id="sec_9_3_2"></a>

### 9.3.2 Secrets Managers and Dynamic Secrets

**Definition.** A secrets manager stores, issues, rotates and audits secrets centrally; dynamic secrets are credentials it creates on request with a limited lifetime and revokes automatically.

**Purpose.** It removes secrets from code and configuration and limits the useful life of any leaked secret.

**What it includes.** Central storage encrypted with keys in a key management service or hardware security module (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>). Authentication of workloads to the secrets manager using their platform identity, so that retrieving a secret requires no other secret. Dynamic secret engines for databases, message brokers and cloud accounts. Leases, renewal and revocation. Access policies per workload identity. Audit logs of every read. High availability, since applications depend on it at start-up and renewal.

**Why it is needed.** Secrets in configuration are copied into repositories, images, backups and logs. Retrieving them at runtime from a manager, with workload identity as the only credential, removes those copies; dynamic secrets ensure that a leaked credential expires quickly.

The secrets manager’s authentication is the keystone. If workloads authenticate to it with a static token, that token becomes the new master secret. Authenticating with platform workload identity closes the loop: no stored secret anywhere in the chain.

<a id="sec_9_3_3"></a>

### 9.3.3 Rotation and Revocation

**Definition.** Rotation replaces credentials on a schedule or after events; revocation invalidates them immediately when compromise is suspected.

**Purpose.** It limits exposure from undetected leaks and enables fast response to detected ones.

**What it includes.** Automated rotation with dual credentials or overlapping validity, so that consumers switch without outage. Rotation triggered by events such as staff departure, supplier change or suspected leak. Revocation procedures for every credential type, including external API keys and certificates. Rehearsal of mass rotation, for example after a compromise of a secrets store or a build system. Metrics: age distribution of static secrets, time to rotate after a leak.

**Why it is needed.** Rotation that is manual and risky is postponed indefinitely. When a leak occurs, organizations discover that they do not know where the secret is used and cannot rotate it without an outage.

Mass rotation is a resilience capability. After a compromise of a build system or secrets store, the organization may need to rotate thousands of credentials in hours. Few can do so unless they have automated rotation for most credentials and practised the exercise; the identity compromise recovery in <a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a> is the analogue for human identity.

<a id="sec_9_3_4"></a>

### 9.3.4 Leak Prevention and Detection

**Definition.** Leak prevention stops secrets from entering places where they can be exposed; leak detection finds secrets that have been exposed.

**Purpose.** It reduces the number of leaks and shortens the time leaked secrets remain usable.

**What it includes.** Pre-commit and server-side secret scanning in code repositories. Scanning of container images, infrastructure-as-code and build logs. Log redaction for known secret formats. Monitoring of public repositories and paste sites for the organization’s secrets. Push protection that blocks commits containing secrets. Automated response: revoke or rotate the secret, notify the owner, investigate use. Partnerships in which providers notify the organization of exposed keys in their format.

**Why it is needed.** Secrets leak through many paths despite best intentions. Attackers scan public repositories for keys within minutes of exposure. Detection and automatic revocation narrow that window.

Detection is only valuable with response. A secret scanner that opens tickets nobody handles creates a record of known exposures. Automated revocation for credential types that support it, and service levels for manual rotation of the rest, turn detection into protection. [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-secrets-in-pipelines) covers the pipeline side in depth.

<a id="sec_9_3_5"></a>

### 9.3.5 Legacy and Constrained Systems

**Definition.** Legacy and constrained systems are those that cannot use federation, certificates or dynamic secrets, such as old databases, appliances, operational technology and devices with limited resources.

**Purpose.** Designing for them prevents a few systems from blocking the elimination of secrets everywhere else.

**What it includes.** Brokers or proxies that authenticate to the legacy system with a vaulted secret and present a modern interface to callers. Vaulted static secrets with automated rotation where the system allows password changes by API. Network isolation and monitoring as compensating controls (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). Device certificates provisioned at manufacturing or enrolment for constrained devices. Migration plans linked to the debt register (<a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>).

**Why it is needed.** Every estate has systems that cannot change soon. Without a pattern for them, teams either block modernization or keep static secrets spread across many callers.

A broker concentrates the legacy secret in one place. Instead of twenty services each holding the database password, one broker holds it, rotates it and accepts calls from services authenticated by workload identity. The secret still exists, but it has one consumer, one owner and one rotation path.

**Example.** The reference retailer adopted the secret elimination hierarchy as a standard, with a secrets manager authenticated by workload identity, dynamic credentials for databases that supported them and push protection in all code repositories. In the first year, secret scanning found 412 secrets in repositories and images, 37 of them valid production credentials; all were rotated within service levels. Static secrets older than 90 days fell from about 2,600 to 310, most of them in legacy systems behind brokers.

> [!WARNING]
>
> ### Common Pitfall
>
> Moving static secrets into a vault and stopping there. Secrets are now stored centrally but never rotate, and workloads authenticate to the vault with another static token. Authenticate to the vault with workload identity, prefer dynamic secrets, and automate rotation of anything static.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how services access a legacy database that accepts only passwords.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Vaulted static password per service with automated rotation | Few consumers; database supports password change by API | Simple; secret still distributed to each consumer |
> | Dynamic credentials from the secrets manager | Database supports user creation by API | Short-lived, unique per consumer; load on the database user management |
> | Broker service holding one rotated credential | Many consumers; database cannot be changed | One secret and owner; broker becomes a critical dependency |

<a id="sec-certificates-short-lived"></a>

## 9.4 Certificates and Short-Lived Credentials

Certificates bind public keys to identities and underpin TLS, mutual TLS, code signing and device authentication. They are also a leading cause of outages, when they expire unnoticed. Short lifetimes and full automation address both security and reliability. <a href="#fig-9-4">Figure 9.4</a> shows a private PKI with automated, short-lived certificates.



<a id="fig-9-4"></a>

![A private PKI with automated, short-lived certificates](../../assets/diagrams/rendered/ch09-cert-lifecycle.png)

*Figure 9.4: A private PKI with automated, short-lived certificates*



<a id="sec_9_4_1"></a>

### 9.4.1 Public Key Infrastructure Architecture

**Definition.** Public key infrastructure (PKI) architecture defines the certificate authorities, their hierarchy, the policies under which they issue certificates and the systems that manage issuance and revocation.

**Purpose.** It provides trustworthy certificates for every use case with controlled risk.

**What it includes.** Public certificate authorities for internet-facing services, governed by the <span data-source="ca-browser-forum-tls-baseline-requirements">CA/Browser Forum Baseline Requirements</span>. Private certificate authorities for internal TLS, mutual TLS, devices and code signing. An offline root and online issuing authorities, with keys in hardware security modules (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>). Separate issuing authorities by purpose and risk, such as workloads, devices and users. Certificate policies and practice statements. Revocation through certificate revocation lists or status services, and the limits of revocation in practice.

**Why it is needed.** A single internal authority issuing every kind of certificate, with its key on an ordinary server, is a single point of compromise for the whole estate. A structured hierarchy limits the impact of any one authority’s compromise.

Revocation is weaker than it appears. Many clients do not check revocation reliably, and checking adds latency and dependencies. Short certificate lifetimes are often a more dependable way to limit the life of a compromised certificate than revocation, which is one reason the industry is moving towards them.

<a id="sec_9_4_2"></a>

### 9.4.2 Shorter Lifetimes and Automation

**Definition.** Short-lived certificates are certificates valid for days or hours rather than years, renewed automatically before expiry.

**Purpose.** They limit the window in which a compromised key is useful and force automation that prevents expiry outages.

**What it includes.** Public TLS certificate lifetimes falling under the CA/Browser Forum’s ballot SC-081, from a maximum of 398 days to 200 days from March 2026, 100 days from March 2027 and 47 days from March 2029, with shorter reuse periods for domain validation. Internal workload certificates valid for hours to days, issued by service meshes and <span data-source="spiffe-spec">SPIFFE</span> systems. Automated renewal at a fraction of the lifetime, such as half. Monitoring of upcoming expiries as a backstop. Removal of manual certificate handling from operations.

**Why it is needed.** Manual certificate management does not survive shorter lifetimes. At 47 days, an organization with thousands of certificates must renew several every day; only automation can do that reliably.

Shorter lifetimes turn certificate management from an administrative task into an availability dependency. The renewal system becomes critical: if it fails for longer than the remaining lifetime of certificates, services stop. The privileged access outage in <a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a> and the worked example in Section 9.6 both show how an expired certificate in a control system can cascade.

<a id="sec_9_4_3"></a>

### 9.4.3 ACME and Certificate Lifecycle Management

**Definition.** The Automatic Certificate Management Environment (ACME), defined in <span data-source="rfc-8555">RFC 8555</span>, is a protocol for automated certificate issuance and renewal; certificate lifecycle management covers discovery, issuance, deployment, renewal and retirement.

**Purpose.** It makes certificate operations automatic and observable.

**What it includes.** ACME clients on servers, load balancers and ingress controllers. ACME support in private certificate authorities for internal certificates. Challenge types proving control of names. Certificate inventory from discovery (<a href="#sec-non-human-identity-inventory">Section 9.1</a>). Policies for key types, lifetimes and permitted names. Deployment automation that installs renewed certificates and reloads services. Alerts for certificates not renewed on schedule. Retirement of certificates for decommissioned services.

**Why it is needed.** Most certificate outages result from certificates nobody knew about or renewal steps done by hand. ACME and lifecycle management remove both causes.

Appliances and legacy systems are the usual exceptions. Load balancers, network devices and commercial software that cannot run an ACME client need integrations through their management APIs or, as a last resort, monitored manual renewal. These exceptions should be few, inventoried and tracked as debt.

<a id="sec_9_4_4"></a>

### 9.4.4 Mutual TLS for Services and Devices

**Definition.** Mutual TLS (mTLS) authenticates both ends of a TLS connection with certificates, so that a service knows which workload or device is calling.

**Purpose.** It provides strong, cryptographic authentication between services and from devices.

**What it includes.** Service mesh mTLS with certificates issued and rotated automatically per workload. mTLS between data centres, clouds and edge sites. Device certificates for handhelds, terminals and gateways, provisioned at enrolment (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Certificate-bound access tokens (<span data-source="rfc-8705">RFC 8705</span>) linking OAuth to mTLS. Name and identity checks beyond chain validation, such as matching the <span data-source="spiffe-spec">SPIFFE</span> ID in the certificate to an authorization policy. Termination points and the trust implications of TLS-terminating proxies.

**Why it is needed.** Network location no longer identifies callers. mTLS gives each connection a verifiable identity that does not depend on IP addresses or shared keys.

Chain validation is not authorization. A service that accepts any certificate signed by the internal authority accepts every workload in the estate. Policies must check which identity is in the certificate and whether that identity may call this operation, as <a href="#sec_9_2_5">Section 9.2.5</a> describes.

<a id="sec_9_4_5"></a>

### 9.4.5 Code Signing and Artefact Identity

**Definition.** Code signing uses certificates or keys to sign software artefacts so that consumers can verify their origin and integrity.

**Purpose.** It ensures that deployed software comes from the expected source and has not been altered.

**What it includes.** Signing of container images, packages, firmware and scripts. Keyless signing using short-lived certificates bound to workload or developer identity and recorded in transparency logs. Protection of long-lived signing keys in hardware security modules where they are still required. Verification at deployment and at runtime, linked to workload attestation (<a href="#sec_9_2_2">Section 9.2.2</a>). Provenance attestations describing how artefacts were built.

**Why it is needed.** Compromised signing keys and unsigned artefacts have enabled major supply chain attacks. Signing links artefact identity to the build system’s identity, which is itself a workload.

Signing is where workload identity and supply chain security meet. The build pipeline is a workload; its identity signs the artefact; the runtime verifies the signature before issuing the deployed workload its own identity. [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch13-build-integrity-and-provenance.md#sec-signing-artifacts) covers the build side; this chapter’s concern is that each link in that chain uses identities and credentials as strong as the rest of the architecture.

**Example.** The reference retailer restructured its private PKI into an offline root and three issuing authorities for workloads, devices and users, with keys in hardware security modules. Workload certificates lived 24 hours and renewed at half their lifetime; public certificates were moved to ACME automation ahead of the 200-day limit, covering 96% of public certificates, with the rest on monitored appliance integrations. Certificate-related outages fell from seven in the previous year to one.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting any certificate from the internal authority. Services validate the chain but not the identity in the certificate, so every workload in the estate can call every service. Check the workload identity in the certificate against an authorization policy for each operation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the lifetime of internal workload certificates.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hours | Mature automation; service mesh or <span data-source="spiffe-spec">SPIFFE</span> | Minimal exposure from key theft; renewal system is critical |
> | Days | Mixed platforms; automation still maturing | Balanced; outage tolerance for renewal failures |
> | Months to a year | Appliances and legacy systems only | Tolerates manual renewal; long exposure and outage risk at expiry |

<a id="sec-ai-agent-identity"></a>

## 9.5 Identity for AI Agents

AI agents are software that plans and takes actions — calling APIs, reading data, sending messages — often on behalf of a user. They combine properties of workloads and of delegated users, and they introduce new risks: they can be manipulated through their inputs, they may chain many actions quickly, and their behaviour is less predictable than conventional code. <a href="ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">Chapter 20</a> covers AI system security more broadly; this section covers their identity. <a href="#fig-9-5">Figure 9.5</a> shows the contact centre’s order assistant acting for a staff member.



<a id="fig-9-5"></a>

![The contact centre’s order assistant acting for a staff member](../../assets/diagrams/rendered/ch09-agent-identity.png)

*Figure 9.5: The contact centre’s order assistant acting for a staff member*



<a id="sec_9_5_1"></a>

### 9.5.1 What Makes Agent Identity Different

**Definition.** Agent identity is the identity under which an AI agent authenticates and is authorized, together with the identity of the user or system on whose behalf it acts.

**Purpose.** Defining it clearly allows agents to be granted precise, accountable authority.

**What it includes.** The agent as a workload, with its own platform-issued identity. The principal on whose behalf it acts, usually a user, sometimes a system. Delegation from principal to agent, limited in scope and time. Tool and API access as the agent’s means of acting. Susceptibility to prompt injection, in which content the agent reads redirects its actions. Chains of agents calling other agents.

**Why it is needed.** Agents given a shared service account with broad permissions turn every prompt injection into a potential breach. Agents given the user’s full session inherit everything the user can do, which is often far more than the task needs.

The key design question is whose authority the agent exercises. An agent that summarizes a user’s orders should act with a narrow delegation from that user, not with the order service’s own privileges; an agent that reconciles stock across stores acts for a system process and should have only that process’s permissions. Mixing the two is the root of many agent risks.

<a id="sec_9_5_2"></a>

### 9.5.2 Delegation and On-Behalf-Of Flows

**Definition.** Delegation flows let an agent obtain tokens that represent both itself and the principal on whose behalf it acts, limited to the task.

**Purpose.** They give agents least privilege and make their actions attributable.

**What it includes.** OAuth 2.0 authorization code flows in which the user consents to an agent’s access with specific scopes. Token exchange (RFC 8693) producing tokens with an actor claim that records the agent acting for the user. Short lifetimes and narrow audiences. Rich authorization requests for specific transactions. Protocols emerging for agent access to tools, such as the Model Context Protocol’s authorization specification, which builds on OAuth 2.1 and OAuth 2.0 Protected Resource Metadata (RFC 9728), as a labelled example.

**Why it is needed.** Standard delegation lets existing authorization infrastructure govern agents: resource servers can see that a request comes from an agent acting for a user and apply policies to both.

Consent screens for agents need care. Users asked to grant broad scopes to an agent will accept without reading, just as they do for other applications. Narrow, task-specific scopes, and step-up confirmation for sensitive actions, keep delegation meaningful.

<a id="sec_9_5_3"></a>

### 9.5.3 Guardrails on Agent Actions

**Definition.** Guardrails on agent actions are controls outside the model that limit what an agent can do regardless of what it is instructed or manipulated to do.

**Purpose.** They contain the impact of prompt injection, errors and unexpected behaviour.

**What it includes.** Tool allow-lists per agent. Authorization policies on every tool call, evaluated by the policy decision service with the agent and principal identities. Limits on volume, value and rate, such as maximum refund amount or number of messages. Human confirmation for high-impact actions. Separation of read and write tools. Sandboxing of code execution. Output filtering for sensitive data. Kill switches that disable an agent’s credentials immediately.

**Why it is needed.** Model-level instructions cannot be relied on to prevent misuse, because the model processes untrusted content that can override them. Guardrails enforced by the surrounding architecture hold even when the model is manipulated.

The principle is the same as for any untrusted client: the server decides. An agent is a client whose requests may be influenced by attackers through the content it processes. Every action it requests should be authorized as if it came from an untrusted source acting with the agent’s delegated authority, no more.

<a id="sec_9_5_4"></a>

### 9.5.4 Agent Registry and Lifecycle

**Definition.** An agent registry records every agent, its owner, purpose, identity, tools, permissions and status; agent lifecycle governs creation, change and retirement.

**Purpose.** It brings agents under the same governance as other non-human identities.

**What it includes.** Registration before an agent receives credentials. Owner and purpose, risk tier and data classes accessed. Tools and APIs it may call, with permission scopes. Model and prompt versions, since behaviour changes with them. Review triggers on changes of model, tools or scope. Retirement that revokes credentials and delegations. Integration with the non-human identity inventory (<a href="#sec-non-human-identity-inventory">Section 9.1</a>).

**Why it is needed.** Agents are easy to create and are being created across organizations by many teams. Without a registry, they accumulate with broad credentials and unclear owners, repeating the service account problem at greater speed.

Model and prompt changes deserve review like code changes. An agent whose model is upgraded may use tools differently; one whose prompt changes may attempt new actions. Treating these as changes that trigger review, and testing against abuse scenarios before release, keeps agent behaviour within its approved envelope.

<a id="sec_9_5_5"></a>

### 9.5.5 Auditing and Accountability for Agents

**Definition.** Agent auditing records what agents did, on whose behalf, with which inputs and under which authority, so that actions can be reviewed and attributed.

**Purpose.** It supports investigation, accountability and continuous improvement.

**What it includes.** Logs of tool calls with agent identity, principal identity, parameters, decisions and results. Correlation with the user session and the conversation or task. Retention aligned with the sensitivity of actions. Monitoring for anomalous patterns, such as unusual tools, volumes or data access. Review of agent actions in incident response. Protection of logs that may contain sensitive data.

**Why it is needed.** When an agent takes a harmful action, the organization must be able to answer who asked, what the agent saw, why it acted and under what authority. Without detailed audit, those questions cannot be answered, and neither can regulators or customers.

Delegated identities make audit meaningful. A log entry that says “service account svc-ai performed a refund” is nearly useless; one that says “agent order-assistant acting for store employee 4471, refund of 32 euros on order 889, approved by policy R-17” supports investigation and accountability. [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-monitoring-ai) uses the same records to detect and respond to agent misuse.

**Example.** The reference retailer’s first production agent helped contact centre staff answer order questions and propose refunds. It ran under its own workload identity, obtained tokens through token exchange carrying the agent and the staff member as actor and subject, could read orders and propose but not execute refunds above 20 euros, and was registered with owner, model version, tools and limits. A red team test that planted instructions in a customer email to issue a large refund was blocked by the refund policy, and the attempt appeared in the agent audit log with full context.

> [!WARNING]
>
> ### Common Pitfall
>
> Agents running on a shared, privileged service account. An assistant is given the order service’s own credentials so it “can do anything it needs”, and a single prompt injection can issue refunds or export customer data. Give each agent its own identity, act through narrow delegations and enforce every tool call with policy outside the model.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the authority under which an AI agent acts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | User’s full session | Never for production agents | Inherits all user rights; maximal impact of manipulation |
> | Narrow delegation from the user via token exchange | Agent acts for a specific user on a task | Least privilege and clear attribution; more integration work |
> | Agent’s own workload identity with fixed permissions | Agent performs a system task without a user | Simple; permissions must be minimal and actions monitored |

*Developed as a case:* [Delegated authority for the contact-centre agent](https://cesarcastrocuba.github.io/docforge-security-architecture/site/contact-centre-agent/index.html).

<a id="sec-workload-identity-worked-example"></a>

## 9.6 Worked Example — Secretless Access from the Order Service

**Context and constraints.** The order service was central to online ordering, one of the reference retailer’s important business services, with a recovery tolerance of four hours. It ran on the container platform in the cloud and called a relational database, a message broker, cloud object storage, the payment and customer services, and the external payment provider. An audit of its configuration found 23 secrets: a database password shared by all instances, a broker password, two cloud access keys, client secrets for internal services, the payment provider’s API key and several older keys no longer used. Some had not changed in four years; one cloud access key had appeared in a build log. The service handled up to 800 orders a minute on peak days, and any change had to keep the service available.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-9-3"></a>



Table 9.3: Options considered for secretless access from the order service

| Option | Description | Main drawback |
|:---|:---|:---|
| Move all secrets into the secrets manager with rotation | Keep the same credential types, stored centrally and rotated quarterly | Secrets still exist and are retrieved by each instance; leaks remain possible |
| Full secretless design | Workload identity for every dependency; federation to the cloud; mTLS to services; dynamic database credentials; key-based client authentication to the payment provider | More change at once; depends on reliable identity and certificate issuance |
| Secretless for internal dependencies only | Federation and mTLS internally; external API key vaulted | Simpler; leaves the most valuable external credential static |



**Outcome.** The retailer chose the full secretless design. The service received a <span data-source="spiffe-spec">SPIFFE</span> identity attested by namespace, service account and signed image digest. It called the payment and customer services over mesh mTLS with authorization policies keyed on its identity, using token exchange to carry user context. Cloud storage and the message broker were accessed through workload identity federation. Database access used dynamic credentials from the secrets manager with a one-hour lease, retrieved by authenticating with the workload identity. The payment provider integration moved from an API key to private-key JWT client authentication under the FAPI 2.0 profile of <a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>, with the signing key held in the cloud key management service and never exported. Unused keys were revoked.

**Costs and measures.** The change took about 70 days of engineering effort across the order, platform and security teams, delivered in four releases over three months. Static secrets in the service fell from 23 to zero; the only credentials it handled were dynamic database credentials and workload certificates, both expiring within hours. Secret scanning findings for the service dropped to zero, and the payment provider’s security review rated the integration at its highest assurance level. The pattern became a paved road, and 41 other services adopted it in the following year.

**Failure scenario.** Five months later, an upgrade of the identity system’s node agents introduced a configuration error that stopped certificate renewal on part of the container platform. Workload certificates with a 24-hour lifetime were renewed at half their lifetime, so services kept working for about twelve hours, but nobody noticed the failed renewals. When certificates began to expire, the order service lost its database credentials and mesh connections on some nodes, and about 35 minutes of online orders failed or slowed before the agents were rolled back. Store sales were unaffected. The retailer added alerts on renewal failures at the first missed renewal, monitoring of the remaining certificate lifetime across the fleet, a staged rollout for identity system upgrades and a quarterly game day that disables renewal in a test environment.

> [!NOTE]
>
> ### Review Checklist — Workload and Machine Identity
>
> - □ Every non-human identity is inventoried with owner, purpose, credential type and age.
> - □ Workloads receive platform-issued identities based on attestation, including image provenance where possible.
> - □ Cross-platform access uses workload identity federation with specific trust policies.
> - □ The secret elimination hierarchy is a standard, and remaining static secrets are vaulted and rotated.
> - □ Certificates are automated with short lifetimes, and renewal failures are alerted on immediately.
> - □ Service-to-service calls are authorized by workload identity, not only authenticated.
> - □ AI agents have their own identities, act through narrow delegations and are registered and audited.

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- Non-human identities usually outnumber human ones, and each needs an owner in the inventory, with a defined response when no owner can be found.
- Workload identity federation lets a workload prove who it is with a platform-issued credential and exchange it for access, without a stored secret.
- The secrets that remain, such as passwords for legacy databases, should be made dynamic, short-lived or brokered.
- Certificates underpin TLS, mutual TLS and code signing, and they cause outages when they expire unnoticed; short lifetimes need automated renewal and monitoring.
- AI agents combine properties of workloads and delegated users, so the authority under which they act must be chosen deliberately.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  How should a non-human identity with no identifiable owner be handled, and why is disabling it immediately not always right (<a href="#sec-non-human-identity-inventory">Section 9.1</a>)?
2.  When does SPIFFE-based identity across platforms justify its effort compared with native identity per platform (<a href="#sec-workload-identity-federation">Section 9.2</a>)?
3.  What are the options for services that must reach a legacy database that accepts only passwords (<a href="#sec-eliminating-secrets">Section 9.3</a>)?
4.  What are the trade-offs of workload certificate lifetimes measured in hours, days or months (<a href="#sec-certificates-short-lived">Section 9.4</a>)?
5.  In the secretless order service, why did failed certificate renewals go unnoticed for hours, and which monitoring and testing changes followed (<a href="#sec-workload-identity-worked-example">Section 9.6</a>)?

<a id="sec_9_8"></a>

## 9.8 Further Reading

<!-- library:further-reading ch09 -->

- SPIFFE Project. *SPIFFE Specification*. Cloud Native Computing Foundation, current version.
- Siriwardena, P. and Dias, N. *Microservices Security in Action*. Manning, 2020.
- Rais, R., Morillo, C., Gilman, E. and Barth, D. *Zero Trust Networks: Building Secure Systems in Untrusted Networks*, 2nd ed. O’Reilly, 2024.
- CA/Browser Forum. *Baseline Requirements for the Issuance and Management of Publicly-Trusted TLS Server Certificates*. Current version.
- Barnes, R., Hoffman-Andrews, J., McCarney, D. and Kasten, J. *Automatic Certificate Management Environment (ACME)*. RFC 8555. IETF, 2019.
- Campbell, B., Bradley, J., Sakimura, N. and Lodderstedt, T. *OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens*. IETF RFC 8705, 2020.
- Jones, M., Nadalin, A., Campbell, B., Bradley, J. and Mortimore, C. *OAuth 2.0 Token Exchange*. IETF RFC 8693, 2020.

<!-- /library -->

- Section 9.5 in the AI trilogy: *AI Systems Architecture Handbook*, [Section 16.3, Agent Identity and Delegated Access](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch16-security-and-privacy-by-design.md#sec-agent-identity-access); *Enterprise AI Governance Handbook*, [Section 19.2, Agent Registry and Identity](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-agent-registry-identity).

---

← [8. Customer and Partner Identity](ch08-customer-and-partner-identity.md) · [Contents](../../README.md) · [10. Zero Trust Architecture in Depth](ch10-zero-trust-architecture.md) →
