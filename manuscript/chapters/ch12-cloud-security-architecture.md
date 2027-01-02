← [11. Network Security Architecture](ch11-network-security-architecture.md) · [Contents](../../README.md) · [13. Platform and Workload Security](ch13-platform-and-workload-security.md) →

<a id="sec-cloud-security-architecture"></a>

# 12. Cloud Security Architecture

Cloud changes how security is built more than what it must achieve. The objectives are the same — protect identities, data and workloads, detect and recover — but the means are different. Infrastructure is created by API calls in seconds, configuration is code, the control plane is reachable from the internet, responsibility is shared with a provider, and the most common cause of cloud incidents is not a sophisticated exploit but a misconfiguration or an over-privileged identity. A cloud security architecture therefore relies on guardrails built into the platform, on entitlements governed as carefully as network rules once were, and on continuous posture management that compares what exists with what should. The *Enterprise Architecture Handbook* covers cloud strategy, landing zones and sovereignty at enterprise level in [Section 14.2](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-landing-zones); the *Solutions Architecture Handbook* covers cloud foundations for one solution in [Section 12.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_1) and tenancy and guardrails on a shared platform in [Section 17.6](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_17_6) and [Section 17.7](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_17_7). This chapter supplies the security architecture beneath those decisions. [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security) covers infrastructure as code and the delivery of guardrails through pipelines.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams create cloud accounts and resources faster than security can review them.
> - Storage, databases or management interfaces have been exposed to the internet by mistake.
> - Nobody can say who holds administrative permissions across the cloud estate.
> - Posture tools report thousands of findings that nobody acts on.
> - Regulators, customers or the board ask where data is stored and who can access it.

> [!TIP]
>
> ### Key Takeaway
>
> Make responsibilities explicit per service model, build security into the landing zone as preventive organization policies, govern cloud entitlements as the new perimeter, run posture management as an engineering loop with owners and auto-remediation, and address sovereignty with data location, key control and tested exit rather than slogans.

<a id="sec-shared-responsibility"></a>

## 12.1 Shared Responsibility in Practice

Every cloud service divides security responsibilities between the provider and the customer. The division differs by service model and by service, and most cloud incidents arise on the customer’s side of it. A shared responsibility model is useful only when it is translated into concrete duties for named teams. <a href="#fig-12-1">Figure 12.1</a> shows what always stays with the customer across service models.



<a id="fig-12-1"></a>

![What always stays with the customer across service models](../../assets/diagrams/rendered/ch12-shared-responsibility.png)

*Figure 12.1: What always stays with the customer across service models*



<a id="sec_12_1_1"></a>

### 12.1.1 The Model by Service Type

**Definition.** The shared responsibility model describes which security responsibilities the cloud provider carries and which the customer carries, for each type of service.

**Purpose.** It prevents gaps in which each side assumes the other is responsible.

**What it includes.** Infrastructure as a service, where the provider secures facilities, hardware and virtualization and the customer secures operating systems, applications, data, identities and network configuration. Platform as a service and managed services, where the provider also secures the runtime and middleware, and the customer secures configuration, identities, data and application code. Software as a service, where the customer remains responsible for identities, access, data classification, configuration of security features and use. Responsibilities that always stay with the customer: identities and access, data, and configuration choices.

The customer’s share of responsibility shrinks as the service model rises, but never disappears, as the table shows.

<a id="tbl-12-1"></a>



Table 12.1: Shared responsibility by cloud service model

| Layer | IaaS | PaaS and managed services | SaaS |
|:---|:---|:---|:---|
| Facilities, hardware, virtualization | Provider | Provider | Provider |
| Operating system, runtime, middleware | Customer | Provider | Provider |
| Application code | Customer | Customer | Provider |
| Configuration of security features | Customer | Customer | Customer |
| Identities, access and data | Customer | Customer | Customer |



**Why it is needed.** Customers who believe “the cloud is secure” leave storage public, keys unrotated and logs disabled. Providers secure their part well; the customer’s part is where breaches happen.

The model is per service, not per provider. Two database services from the same provider may divide responsibilities differently: one may patch the engine automatically, the other may leave it to the customer. Architects should record responsibilities for each service in use, not for the provider as a whole.

<a id="sec_12_1_2"></a>

### 12.1.2 Responsibility Matrices for Teams

**Definition.** A responsibility matrix assigns each customer-side cloud security responsibility to a team within the organization: the platform team, product teams, security teams or operations.

**Purpose.** It turns the provider’s model into internal accountability.

**What it includes.** Responsibilities such as account and organization structure, identity integration, network foundations, logging, key management, guardrails, posture management, workload hardening, data classification and application security. For each: the accountable team, the consulted teams and the evidence produced. Differences between platform-provided services, where the platform team carries most duties, and services teams use directly. Links to the landing zone and paved roads (<a href="#sec-secure-landing-zones">Section 12.2</a>).

**Why it is needed.** Inside the customer’s half of the model, responsibilities must be divided again. Without a matrix, platform and product teams each assume the other handles logging, patching or key rotation.

The *Enterprise Architecture Handbook* describes the platform team as provider of landing zones and shared services. The security architecture adds which controls the platform guarantees to every workload and which each product team must still implement. Publishing that boundary in the service catalogue avoids both gaps and duplicated effort.

<a id="sec_12_1_3"></a>

### 12.1.3 Provider Assurance

**Definition.** Provider assurance is the evidence that the cloud provider fulfils its share of security responsibilities.

**Purpose.** It lets the organization rely on the provider’s controls with justified confidence.

**What it includes.** Independent reports and certifications, such as SOC 2 Type 2 reports, <span data-source="iso-iec-27001">ISO/IEC 27001</span> certification with ISO/IEC 27017 for cloud services and ISO/IEC 27018 for personal data, <span data-source="pci-dss-4-0-1">PCI DSS</span> attestations for relevant services, and sector or national certifications. The Cloud Security Alliance’s Security, Trust, Assurance and Risk registry. Provider documentation of shared responsibilities, incident notification and vulnerability handling. Contractual commitments on security, audit rights and notification.

**Why it is needed.** The organization remains accountable for its data even when the provider controls the infrastructure. Regulators and auditors expect evidence that the provider’s controls are adequate.

Assurance reports must be read, not just collected. Their scope may exclude services the organization uses, and their complementary user entity controls list what the customer must do for the provider’s controls to work. Mapping those customer controls into the common control framework (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>) closes the loop.

<a id="sec_12_1_4"></a>

### 12.1.4 Software as a Service Security

**Definition.** Software as a service (SaaS) security covers the customer-side controls for applications delivered by providers, such as productivity suites, customer relationship management and human resources systems.

**Purpose.** It protects data and access in services the organization does not operate.

**What it includes.** Identity integration through federation and provisioning (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Configuration baselines for each important SaaS application, covering sharing, external access, logging and data retention. SaaS security posture management tools that compare configurations with baselines. Control of third-party applications and integrations connected to SaaS platforms through OAuth grants. Data protection features, such as classification labels and data loss prevention. Supplier assessment (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>).

**Why it is needed.** SaaS applications hold much of an organization’s most sensitive data, and their security settings are configured by business administrators who may not understand the consequences. Many breaches have exploited permissive sharing, missing multi-factor authentication or over-privileged integrations in SaaS platforms.

Integrations are the growing SaaS risk. Each third-party application connected to a SaaS platform through an OAuth grant may read or write data with broad permissions, and a compromise of that application’s provider exposes every customer who connected it. Reviewing grants, restricting which integrations users may approve, and monitoring integration activity are core SaaS controls.

<a id="sec_12_1_5"></a>

### 12.1.5 Cloud Security Frameworks

**Definition.** Cloud security frameworks provide structured guidance and control sets for securing cloud use.

**Purpose.** They give the organization tested structures for cloud controls and a common language with providers and auditors.

**What it includes.** The Cloud Security Alliance’s Security Guidance for Critical Areas of Focus in Cloud Computing version 5, organized in domains from governance to incident response. The CSA Cloud Controls Matrix version 4.1 (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). ISO/IEC 27017:2026, which aligns its cloud guidance with ISO/IEC 27002:2022 for both providers and customers. Providers’ security benchmarks and well-architected frameworks, as labelled examples. <span data-source="cis-benchmarks">CIS Benchmarks</span> for cloud platforms (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>).

The large providers publish their own security reference architectures and benchmarks. They play the role that well-architected frameworks play for the whole workload.

<a id="tbl-12-2"></a>



Table 12.2: Market examples of cloud reference architectures and benchmarks (December 2026)

| Provider or body | Reference architecture | Benchmark or control set |
|:---|:---|:---|
| Amazon Web Services | <span data-source="amazon-web-services-aws-security-reference">AWS Security Reference Architecture</span> | AWS Foundational Security Best Practices |
| Center for Internet Security | Not applicable | <span data-source="cis-benchmarks">CIS Benchmarks</span> for each major cloud platform |
| Google Cloud | <span data-source="google-cloud-enterprise-foundations-blueprint">Enterprise foundations blueprint</span> | Security foundations guidance and <span data-product="google-security-command-center">Security Command Center</span> findings |
| Microsoft | <span data-source="microsoft-microsoft-cybersecurity-reference">Microsoft Cybersecurity Reference Architectures</span> (MCRA) | Microsoft cloud security benchmark |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

A reference architecture shows how the provider’s own services fit together: separate accounts for logging and security tooling, central identity, guardrail policies and detection. A benchmark is a list of settings that can be checked automatically, and posture tools (<a href="#sec_12_4_1">Section 12.4.1</a>) report against it. The CIS Benchmarks are written by a community and cover each provider in a similar way, which makes them the usual choice for a common baseline across clouds. The providers’ own benchmarks go deeper into their services and follow their changes faster. A multi-cloud estate typically uses the CIS Benchmarks for the common baseline and each provider’s reference architecture for the design inside that cloud.

**Why it is needed.** Cloud introduces control areas — organization policies, identity federation for workloads, control plane logging — that general frameworks treat briefly. Cloud-specific frameworks fill those gaps.

Providers’ benchmarks are the most concrete and the most vendor-specific. A pragmatic approach is to adopt vendor-neutral control objectives from the CSA and ISO/IEC 27017 in the common control framework and to implement them using each provider’s benchmark as the technical baseline, so that a second provider can be added without rewriting the control set.

**Example.** The reference retailer published a responsibility matrix for 31 cloud and SaaS services in use, distinguishing duties carried by the provider, the platform team and product teams. Reviewing provider assurance reports revealed 22 complementary customer controls, of which four were not implemented, including customer-managed key rotation for one storage service. SaaS posture management found that external sharing was enabled by default in the collaboration suite and that 140 third-party integrations had been approved by users with access to mail and files; 96 were revoked.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming the provider secures the configuration. Teams rely on the provider’s certifications while leaving storage public, logging disabled or keys unmanaged on their side of the model. Map customer responsibilities per service, assign them to teams and verify them through posture management.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who carries customer-side responsibilities for a cloud service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Platform team, offered as a managed internal service | Common service used by many teams | Consistent controls; platform team becomes a bottleneck if under-resourced |
> | Product teams, within guardrails | Specialized service used by one team | Autonomy; relies on guardrails and posture management to catch gaps |
> | Shared, with an explicit matrix | Services used in many ways | Flexible; requires clear documentation and verification |

<a id="sec-secure-landing-zones"></a>

## 12.2 Secure Landing Zones and Organization Policies

A landing zone is the governed foundation into which every cloud workload is deployed: account structure, identity, network, logging, security services and policies. Security that is built into the landing zone applies to every workload automatically; security left to each workload is applied inconsistently. <a href="#fig-12-2">Figure 12.2</a> shows a secure landing zone.



<a id="fig-12-2"></a>

![A secure landing zone](../../assets/diagrams/rendered/ch12-landing-zone.png)

*Figure 12.2: A secure landing zone*



<a id="sec_12_2_1"></a>

### 12.2.1 Account and Resource Hierarchy

**Definition.** The account and resource hierarchy organizes cloud accounts, subscriptions or projects into a structure of organizational units or folders, to which policies and permissions are applied.

**Purpose.** It isolates workloads and environments and lets policies be applied at the right level.

**What it includes.** Separate accounts per workload or domain and per environment, limiting the blast radius of compromise. Dedicated accounts for security tooling, log archives, identity, networking and shared services. Organizational units by environment and sensitivity, such as production, non-production, sandbox and regulated workloads. A management account used only for organization administration, with minimal access. Automated account provisioning with baseline configuration.

**Why it is needed.** A small number of large shared accounts mixes environments and teams, so a compromise or mistake in one affects all. Many small accounts in a structured hierarchy contain incidents and make policies easier to apply.

The log archive and security tooling accounts deserve special protection. If an attacker who compromises a workload account can delete or alter logs, investigations fail. Logs should flow to an archive account that workload administrators cannot access, with immutable storage and its own access controls.

<a id="sec_12_2_2"></a>

### 12.2.2 Preventive Organization Policies

**Definition.** Preventive organization policies are rules applied at the organization or organizational unit level that deny actions or configurations regardless of permissions granted within accounts.

**Purpose.** They make certain mistakes and attacks impossible, rather than detecting them afterwards.

**What it includes.** Policies such as: deny public access to storage; restrict resources to approved regions; deny creation of long-lived access keys for users; require encryption at rest; prevent disabling of audit logging and security services; deny changes to the security tooling and log archive accounts; restrict which services may be used in regulated organizational units; protect guardrail roles from modification. Exceptions handled through separate organizational units or explicit tags with approval.

**Why it is needed.** Detection after the fact leaves a window in which data can be exposed. A preventive policy closes the window entirely for the most damaging misconfigurations.

Preventive policies must be designed carefully because they can break legitimate work. A region restriction that ignores global services, or a public-access denial that blocks the one bucket meant to serve public content, will cause outages or pressure for exceptions. Testing policies in a non-production organizational unit and maintaining a designed path for legitimate exceptions makes them sustainable.

<a id="sec_12_2_3"></a>

### 12.2.3 Network and Identity Foundations

**Definition.** Network and identity foundations are the landing zone components that connect accounts to each other, to on-premises sites and to the organization’s identity provider.

**Purpose.** They provide secure, consistent connectivity and access for every workload.

**What it includes.** A hub network or transit service with central inspection where required, and spokes for workload accounts (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Private endpoints for provider services. No default internet access for workload networks. Federation of human access from the workforce identity provider, with no local cloud users for people (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Workload identity for services (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Break-glass accounts for the organization root, secured and monitored (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>).

**Why it is needed.** Workloads deployed with their own networks and identities replicate the same mistakes many times. Foundations provided by the landing zone get them right once.

Root and management account protection is the foundation of the foundation. The organization’s root credentials can override every policy; they should be protected with hardware-bound authentication, used only in emergencies, monitored for any use and stored under the break-glass procedures of <a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>.

<a id="sec_12_2_4"></a>

### 12.2.4 Logging and Security Services by Default

**Definition.** Default logging and security services are the audit, detection and protection capabilities enabled automatically in every account by the landing zone.

**Purpose.** They ensure that no account lacks visibility or baseline protection.

**What it includes.** Control plane audit logs for all accounts and regions, delivered to the log archive. Data access logs for sensitive services. Network flow logs. Provider threat detection services enabled organization-wide. Configuration recording for posture management. Integration with the organization’s security operations platform. Retention matching legal and investigative needs. Protection of logs from deletion and alteration.

**Why it is needed.** Investigations of cloud incidents often fail because logs were not enabled in the affected account or region, or were deleted by the attacker. Default, protected logging prevents both.

Unused regions need logging too. Attackers who gain access to an account sometimes create resources in regions the organization does not use, expecting them to be unmonitored. Region restriction policies and organization-wide logging together prevent and detect such activity.

<a id="sec_12_2_5"></a>

### 12.2.5 The Landing Zone as Code and as a Product

**Definition.** The landing zone as code defines accounts, policies, networks and security services in version-controlled definitions deployed by pipelines; as a product, it has an owner, a roadmap and consumers.

**Purpose.** It keeps the landing zone consistent, auditable and evolving with demand.

**What it includes.** Infrastructure-as-code definitions for organization structure, policies and baseline resources. Pipelines with review, tests and staged rollout across organizational units. Drift detection that alerts on manual changes. Versioned releases with change logs. A product owner, service levels for account provisioning and a backlog shaped by consumer teams and security requirements. Documentation of what each account receives by default.

**Why it is needed.** Manually configured landing zones drift and cannot be reproduced. Treating the landing zone as code makes every change reviewable and every account consistent; treating it as a product keeps it useful enough that teams do not route around it.

The *Enterprise Architecture Handbook* describes the landing zone as a product in its own right. From a security perspective, the decisive property is that guardrails are changed through the same reviewed pipeline as everything else, so that a weakened policy is visible in a pull request rather than discovered in an incident.

**Example.** The reference retailer’s landing zone organized its accounts into organizational units for production, non-production, sandbox, payment-related and shared services, with dedicated security tooling and log archive accounts. The 14 organization-level guardrails described in the *Enterprise Architecture Handbook* became 21 preventive policies after the security review, including denial of user access keys, protection of the log archive and restriction of the payment-related unit to approved services. Every account received control plane logging, flow logs and provider threat detection by default.

> [!WARNING]
>
> ### Common Pitfall
>
> Logs in the same account as the workload. Audit logs are stored where the workload’s administrators can delete them, so an attacker with those rights erases the trail. Send logs to a separate archive account with immutable storage and access limited to security operations.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to enforce a cloud security rule.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Preventive organization policy | Misconfiguration is severe and rarely legitimate | Impossible to violate; can block legitimate work without an exception path |
> | Detective rule with auto-remediation | Violations are clear but exceptions exist | Fast correction; brief exposure window and risk of breaking workloads |
> | Detective rule with ticket to owner | Context needed to judge each case | Flexible; slower and depends on owner response |

<a id="sec-cloud-entitlements"></a>

## 12.3 Cloud Entitlements

In cloud, permissions are the perimeter. An identity with the right permissions can read any data, change any network and disable any control through the provider’s API, from anywhere. Cloud entitlements are numerous, fine-grained and combined in ways that make effective permissions hard to see. Governing them is one of the central tasks of cloud security architecture. <a href="#fig-12-3">Figure 12.3</a> shows managing cloud entitlements towards least privilege.



<a id="fig-12-3"></a>

![Managing cloud entitlements towards least privilege](../../assets/diagrams/rendered/ch12-entitlements.png)

*Figure 12.3: Managing cloud entitlements towards least privilege*



<a id="sec_12_3_1"></a>

### 12.3.1 The Cloud Permission Model

**Definition.** The cloud permission model is the set of mechanisms by which providers grant identities the right to perform actions on resources: identity-based policies, resource-based policies, roles, permission boundaries, organization policies and conditions.

**Purpose.** Understanding it lets architects reason about who can do what.

**What it includes.** Identity-based policies attached to users, groups, roles or service identities. Resource-based policies attached to resources, which may grant access to identities in other accounts. Roles assumed temporarily by people, workloads or other accounts. Permission boundaries and organization policies that cap what can be granted. Conditions on source network, device, time, tags or authentication strength. Thousands of distinct actions across hundreds of services, with wildcards that grant many at once.

**Why it is needed.** Effective permissions result from the combination of all these mechanisms, and small details, such as a wildcard action or a resource policy that trusts another account, change the outcome dramatically.

Resource-based policies are the most often overlooked. A storage bucket or key whose policy grants access to an external account, or to “any authenticated user of the provider”, exposes data regardless of how carefully identity-based permissions are managed. Posture management should analyse resource policies for external and public access as a priority.

<a id="sec_12_3_2"></a>

### 12.3.2 Least Privilege at Cloud Scale

**Definition.** Least privilege at cloud scale grants each identity only the permissions it needs, using role design, usage analysis and automation.

**Purpose.** It reduces the impact of compromised identities and mistakes.

**What it includes.** Role templates for common job functions and workload types. Avoidance of provider-managed broad roles, such as full administrator, except for break-glass. Permission generation from observed usage, refined by review. Conditions that restrict roles to the organization’s devices and networks where possible. Separation of read, write and administrative roles. Regular removal of unused permissions. Just-in-time elevation for administrative roles (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>).

**Why it is needed.** Cloud identities typically hold far more permissions than they use. Analyses regularly show that most granted permissions are never exercised, and each unused permission is an opportunity for an attacker.

Least privilege must be balanced with productivity. Engineers who cannot experiment in development accounts will find workarounds. A common pattern grants broader permissions in sandbox and development accounts, bounded by organization policies, and tight, usage-based permissions in production, where changes go through pipelines rather than people.

<a id="sec_12_3_3"></a>

### 12.3.3 Cross-Account Trust

**Definition.** Cross-account trust allows identities in one account to access resources in another, through role assumption or resource policies.

**Purpose.** It enables shared services, central security tooling and deployment pipelines across accounts.

**What it includes.** Trust policies stating which external identities may assume a role, with conditions such as external identifiers for third-party services. Central roles for security tooling and pipelines. Inventory of all trust relationships, including those with third parties such as monitoring vendors. Analysis of trust chains that let an identity move through several accounts. Review and removal of unused trusts.

**Why it is needed.** Trust relationships are paths. A compromised account trusted by others, or a third-party service with a role in every account, can become a route to the whole estate.

Third-party roles deserve special care. Monitoring, backup and cost management services often request roles in every account with broad read access, and sometimes write access. Each such role is a dependency on the third party’s security. Scoping these roles narrowly, requiring external identifiers and reviewing them regularly reduces the exposure.

<a id="sec_12_3_4"></a>

### 12.3.4 Cloud Infrastructure Entitlement Management

**Definition.** Cloud infrastructure entitlement management (CIEM) analyses permissions across cloud accounts and providers to find excessive, unused and risky entitlements.

**Purpose.** It makes effective permissions visible and actionable.

**What it includes.** Computation of effective permissions from all policy types. Identification of unused permissions and identities. Detection of privilege escalation paths, such as permissions to modify one’s own policies or to pass a privileged role to a new resource. Detection of external and public access through resource policies. Recommendations for right-sized policies. Integration with identity governance and attack-path analysis (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>).

**Why it is needed.** Effective permissions cannot be understood by reading policies one at a time. CIEM analyses the combination and finds escalation paths that reviewers miss.

Privilege escalation paths are the most important CIEM finding. An identity that can attach policies to itself, create access keys for other users or launch compute with a privileged role can become an administrator in a few steps. These paths should be treated like the domain administrator paths in <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> and removed systematically.

<a id="sec_12_3_5"></a>

### 12.3.5 Human Access to Cloud Consoles and APIs

**Definition.** Human access to cloud consoles and APIs is the way engineers and administrators interact with cloud control planes directly, outside pipelines.

**Purpose.** It must be strongly authenticated, limited and recorded, because human access bypasses pipeline controls.

**What it includes.** Federation from the workforce identity provider with phishing-resistant authentication. No long-lived access keys for people; short-lived credentials from federation for command-line use. Read-only access by default in production, with just-in-time elevation for changes. Access only from managed devices or privileged access workstations for production administration. Session logging through control plane audit logs. Break-glass procedures.

**Why it is needed.** Long-lived access keys on developer laptops have caused many cloud breaches. Human write access to production also bypasses the review and testing that pipelines provide.

The goal is that routine production changes happen only through pipelines, and humans have read access and emergency elevation. This makes every change reviewable and makes human write access rare enough to monitor closely.

**Example.** The reference retailer’s entitlement analysis found 61 human users with administrative roles across its accounts, 380 long-lived access keys, of which 112 had not been used for 90 days, and 23 privilege escalation paths. Within six months, human administrative roles became eligible assignments with just-in-time activation, all human access keys were removed in favour of federated short-lived credentials, and the escalation paths were closed. Production write access for people dropped to break-glass and three just-in-time roles.

> [!WARNING]
>
> ### Common Pitfall
>
> Ignoring resource policies. Identity permissions are reviewed carefully, while bucket and key policies grant access to external accounts or to any authenticated user of the provider. Analyse resource policies for external and public access continuously, and deny public access by organization policy.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how engineers change production cloud resources.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct console and command-line access | Small team; early stage | Fast; unreviewed changes and broad standing access |
> | Pipelines only, with read-only human access and just-in-time elevation | Most organizations | Reviewed, repeatable changes; emergency path must be reliable |
> | Pipelines only, no human write access at all | Highly regulated workloads; mature automation | Strongest control; incidents need break-glass for any manual fix |

<a id="sec-posture-management"></a>

## 12.4 Posture Management and Cloud-Native Protection

Cloud environments change continuously. Posture management compares their actual configuration with the intended state and with security baselines; cloud-native protection secures the workloads running in them. Together they form the detective and protective layer that complements the preventive guardrails of the landing zone. <a href="#fig-12-4">Figure 12.4</a> shows posture management from code to runtime.



<a id="fig-12-4"></a>

![Posture management from code to runtime](../../assets/diagrams/rendered/ch12-posture.png)

*Figure 12.4: Posture management from code to runtime*



<a id="sec_12_4_1"></a>

### 12.4.1 Cloud Security Posture Management

**Definition.** Cloud security posture management (CSPM) continuously assesses cloud configurations against policies and benchmarks and reports or remediates deviations.

**Purpose.** It finds misconfigurations quickly, before they are exploited.

**What it includes.** Continuous inventory of cloud resources across accounts and providers. Rules derived from benchmarks, the common control framework and internal standards. Prioritization by exposure and data sensitivity, such as public access combined with sensitive data. Ownership mapping through tags and account metadata. Remediation guidance, tickets and automated remediation. Compliance views by framework.

**Why it is needed.** Misconfiguration is the leading cause of cloud incidents. Manual review cannot keep pace with the rate of change; continuous assessment can.

The challenge is not finding issues but acting on them. CSPM tools commonly report thousands of findings on first deployment. Without prioritization and ownership, teams ignore them. Focusing first on a small set of critical rules — public exposure, missing encryption for sensitive data, disabled logging, administrative exposure — and driving those to zero builds credibility before widening scope.

<a id="sec_12_4_2"></a>

### 12.4.2 Posture as an Engineering Loop

**Definition.** Posture as an engineering loop treats misconfiguration findings like software defects: owned, prioritized, fixed at the source and prevented from recurring.

**Purpose.** It turns posture management from reporting into improvement.

**What it includes.** Findings routed to the owning team’s backlog, not a central queue. Service levels by severity. Fixes made in infrastructure-as-code sources, not in the console, so they do not drift back. Shift-left checks in pipelines that block the same misconfiguration before deployment (as [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-scanning-iac) describes). Promotion of recurring findings to preventive organization policies. Metrics: open critical findings, time to fix and recurrence rate.

**Why it is needed.** Findings fixed manually in the console reappear at the next deployment. Fixing them in code and adding pipeline checks prevents recurrence; promoting the worst to organization policies makes them impossible.

The loop connects detective and preventive controls. Each class of finding moves through three stages: detected in production, then caught in the pipeline, then prevented by policy where possible. Tracking which classes are at which stage shows the maturity of cloud security more clearly than the total number of findings.

<a id="sec_12_4_3"></a>

### 12.4.3 Cloud Workload Protection

**Definition.** Cloud workload protection secures virtual machines, containers and serverless functions at runtime against compromise.

**Purpose.** It detects and blocks attacks on running workloads that configuration controls cannot prevent.

**What it includes.** Vulnerability scanning of images and running workloads. Runtime detection of malicious behaviour, such as unexpected processes, network connections or file changes. Endpoint detection and response for virtual machines. Admission control and runtime policies for containers (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>). Agentless scanning using snapshots where agents are impractical. Integration with security operations.

**Why it is needed.** A perfectly configured environment can still run vulnerable software or be compromised through stolen credentials. Runtime protection catches what configuration management cannot.

Agentless and agent-based approaches complement each other. Agentless scanning gives broad coverage quickly, including workloads teams forgot; agents give deeper runtime detection and response. Many organizations use agentless scanning for coverage and agents for production workloads that handle sensitive data.

<a id="sec_12_4_4"></a>

### 12.4.4 Cloud-Native Application Protection Platforms

**Definition.** A cloud-native application protection platform (CNAPP) combines posture management, workload protection, entitlement management, data security posture and infrastructure-as-code scanning in one platform with a shared view of risk.

**Purpose.** It correlates findings across layers to show which risks are exploitable.

**What it includes.** CSPM, cloud workload protection, CIEM, data security posture management (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>), Kubernetes posture management and code scanning. A resource graph linking identities, networks, workloads, data and vulnerabilities. Attack path analysis that combines, for example, an internet-exposed workload with a critical vulnerability and a role that can read sensitive data. Prioritization by combined risk rather than by individual finding.

A cloud-native application protection platform combines capabilities that answer different questions, as the table summarizes.

<a id="tbl-12-3"></a>



Table 12.3: Capabilities of a cloud-native application protection platform

| Capability | Question it answers |
|:---|:---|
| Cloud security posture management | Are resources configured against the rules? |
| Cloud workload protection | Are workloads vulnerable or behaving maliciously? |
| Cloud infrastructure entitlement management | Who can effectively do what, and which rights are unused? |
| Data security posture management | Where is sensitive data, and who can reach it? |
| Kubernetes posture management | Are clusters and their workloads configured safely? |
| Attack path analysis | Which combinations of findings lead to sensitive data? |



**Why it is needed.** Individual findings are numerous and mostly low risk on their own. A vulnerability on an internal workload with no permissions is far less urgent than the same vulnerability on an exposed workload with access to customer data. Correlation shows the difference.

Consolidation has trade-offs. A single platform simplifies correlation and operations but concentrates dependence on one vendor whose capabilities vary by layer. The architecture should decide which capabilities need best-of-breed tools and which benefit most from correlation, and ensure findings flow into the same ownership and remediation loop regardless of source.

<a id="sec_12_4_5"></a>

### 12.4.5 Cloud Detection and Response

**Definition.** Cloud detection and response identifies and responds to attacks on cloud control planes, identities and workloads.

**Purpose.** It addresses attacks that use legitimate cloud APIs and stolen credentials rather than malware.

**What it includes.** Detection rules on control plane audit logs, such as disabling logging, creating access keys, changing organization policies, sharing snapshots externally or launching resources in unused regions. Provider threat detection services. Identity-based detections, such as impossible travel or unusual API patterns for a role. Automated response playbooks: revoke sessions, disable keys, quarantine workloads, snapshot for forensics. Forensic readiness: preserved logs, snapshot procedures and investigation accounts.

**Why it is needed.** Cloud attackers often operate entirely through the control plane with valid credentials. Network and endpoint tools see little of this; control plane logs see all of it.

Forensic readiness must be designed in advance. During an incident, responders need permissions to snapshot disks, preserve logs and analyse resources in an isolated account. Creating those roles and procedures in the middle of an incident wastes hours. [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch14-digital-forensics.md#sec-endpoint-memory-cloud-forensics) covers cloud investigation in depth.

**Example.** The reference retailer deployed a CNAPP across its cloud accounts. The first scan reported about 11,000 findings; the security architecture practice defined 12 critical rules and drove them to zero in eight weeks, with findings routed to owning teams’ backlogs. Over the following year, seven recurring finding classes were added as pipeline checks and three were promoted to organization policies. Open high-severity findings fell by 82%, and median time to fix critical findings dropped from 19 days to 2.

> [!WARNING]
>
> ### Common Pitfall
>
> A central queue of thousands of findings. Posture tools report everything to the security team, which cannot fix anything itself, and the queue grows. Route findings to owning teams, start with a few critical rules, fix at the source in code and promote recurring classes to pipeline checks and policies.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the posture and protection tooling approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider-native tools only | Single provider; limited budget | Integrated and cheaper; little cross-provider correlation |
> | Consolidated CNAPP | Several accounts and providers; need for risk correlation | Unified view and prioritization; dependence on one vendor across layers |
> | Best-of-breed tools per layer | Specialized needs; strong integration team | Depth in each layer; correlation and operations effort |

<a id="sec-multicloud-sovereignty"></a>

## 12.5 Multi-Cloud and Sovereignty Controls

Organizations use several clouds by design or by accident, and they face growing questions about where data is stored, which jurisdictions can reach it and whether they can leave a provider. Sovereignty is often discussed in slogans; security architecture turns it into specific controls over location, access, keys and exit.

<a id="sec_12_5_1"></a>

### 12.5.1 Security in Multi-Cloud Estates

**Definition.** Security in multi-cloud estates applies consistent security objectives across several cloud providers while respecting the differences in their services and models.

**Purpose.** It prevents each provider from becoming a separate security island with different standards.

**What it includes.** Common control objectives in the common control framework, implemented per provider. Federated workforce identity across providers from one identity provider. Workload identity that works across providers, such as <span data-source="spiffe-spec">SPIFFE</span> (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Central logging and detection. Posture management covering all providers. Provider-specific landing zones built from common requirements. Skills and runbooks for each provider in use.

**Why it is needed.** Each additional provider multiplies the identity models, policy languages, logging formats and security services to master. Without common objectives and tools, controls diverge and gaps appear in the less familiar provider.

The *Enterprise Architecture Handbook* recommends a primary provider posture for most organizations, with others used deliberately. From a security perspective, this concentrates expertise and controls on one platform while keeping the ability to secure the others well enough. Accidental multi-cloud, where teams adopt a second provider without a landing zone, is the most dangerous pattern.

<a id="sec_12_5_2"></a>

### 12.5.2 Data Residency and Location Controls

**Definition.** Data residency controls ensure that data is stored and processed only in approved geographic locations.

**Purpose.** They meet legal, contractual and policy requirements on where data may reside.

**What it includes.** Region restriction policies at the organization level (<a href="#sec-secure-landing-zones">Section 12.2</a>). Classification of data by residency requirement. Configuration of replication, backups and disaster recovery within approved regions. Attention to services that process data globally, such as content delivery, some identity and support services and telemetry. Provider commitments on data location and support access. Monitoring and evidence of location.

**Why it is needed.** Data protection laws, sector regulations and customer contracts may require that data stays within certain jurisdictions. Region restrictions are easy to set; ensuring that backups, logs, support access and global services also respect them requires design.

Residency is not the same as protection from foreign access. Data stored in an approved region may still be accessible to the provider’s staff in other countries or subject to foreign legal orders. Residency addresses location; key control and access controls address who can actually read the data, as the next units describe.

<a id="sec_12_5_3"></a>

### 12.5.3 Cross-Border Transfers and Foreign Access

**Definition.** Cross-border transfer controls govern the movement of personal data and access to it from other jurisdictions, as required by data protection law.

**Purpose.** They keep transfers lawful and limit exposure to foreign legal access.

**What it includes.** Transfer mechanisms under the <span data-source="eu-regulation-2016-679">GDPR</span>, such as adequacy decisions, including the EU–US Data Privacy Framework adopted in 2023, standard contractual clauses and binding corporate rules. The General Court upheld the framework in September 2025 (Latombe, T-553/23); an appeal is pending, so transfer assessments should plan a fallback. Transfer impact assessments considering the laws of the destination country. Supplementary measures, such as encryption with keys held by the organization in the EU. Awareness of laws allowing foreign authorities to request data from providers, such as the United States CLOUD Act. Contractual commitments from providers on challenging requests and notifying customers.

**Why it is needed.** Courts have invalidated transfer frameworks before, and regulators have fined organizations for unlawful transfers. Architecture provides the technical measures that make transfers defensible.

Encryption with customer-controlled keys is the main technical supplementary measure. If the provider cannot decrypt data without keys it does not hold, a legal order to the provider yields ciphertext. This works only for data at rest and in transit; data processed in cleartext by the provider’s services remains accessible to it unless confidential computing is used (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>).

<a id="sec_12_5_4"></a>

### 12.5.4 Key Control and Sovereign Options

**Definition.** Key control and sovereign options are the technical and commercial arrangements that give the organization control over encryption keys and operations in cloud services.

**Purpose.** They limit what the provider or foreign authorities can access, in proportion to the sensitivity of data.

**What it includes.** Provider-managed keys, the default. Customer-managed keys in the provider’s key management service, with customer control over policies and rotation. Keys in provider-hosted dedicated hardware security modules. External key management, where keys are held outside the provider and requested for each use. Sovereign cloud offerings operated by local entities or with local staff and controls, as labelled examples. Confidential computing to protect data in use. The trade-offs of each in cost, availability and service support (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>).

**Why it is needed.** Different data needs different levels of control. Applying the strongest option everywhere is costly and limits services; applying the weakest to the most sensitive data may not satisfy regulators or customers.

External key management introduces a new availability dependency. If the external key service is unreachable, the cloud service cannot decrypt the data, and the workload stops. That may be acceptable for a sensitive archive and unacceptable for online ordering with a four-hour tolerance. The choice of key control must be made per data class and per service, with resilience designed in.

<a id="sec_12_5_5"></a>

### 12.5.5 Portability and Exit

**Definition.** Portability and exit controls ensure that the organization can move workloads and data to another provider or back on premises within an acceptable time and cost.

**Purpose.** They reduce concentration risk and strengthen negotiating and regulatory positions.

**What it includes.** Exit plans for important business services, as resilience regulations increasingly require. Data exports in open formats, tested regularly. Portable workload packaging, such as containers, where appropriate. Avoidance of security designs that cannot be reproduced elsewhere, such as dependence on one provider’s proprietary identity for workloads without an abstraction. Contractual rights, including those created by regulation; the EU <span data-source="eu-regulation-2023-2854">Data Act</span>, applicable since September 2025, includes provisions on switching between data processing services and the phasing out of switching charges. Switching charges are prohibited from 12 January 2027. Testing of restoration in an alternative environment.

**Why it is needed.** Concentration on one provider creates systemic dependency. Regulators of critical sectors ask for credible exit plans, and the organization needs options if a provider fails, changes terms or becomes unacceptable.

Security controls are often the hardest part of exit. Policies, logging, key management and identity integration are deeply provider-specific. Keeping control objectives provider-neutral in the common control framework, and documenting how each is implemented, shortens the security part of any exit.

**Example.** The reference retailer’s primary provider hosted most workloads, with a second provider used for one analytics platform inside its own landing zone. Personal data was restricted to EU regions by organization policy; backups and logs were configured to stay in the same regions. Customer data in the customer data product and the order database used customer-managed keys with rotation; the payment-related unit used dedicated hardware security modules. External key management was evaluated and rejected for online ordering because of its availability dependency, and adopted for a long-term archive of employee records.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating residency as sovereignty. Data is pinned to an EU region, and the organization assumes no foreign party can access it, while the provider holds the keys and its global support staff can reach the data. Combine residency with key control and access controls proportionate to the data’s sensitivity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the key control model for a sensitive data class in cloud.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider-managed keys | Low to moderate sensitivity | Simplest and most available; provider can decrypt |
> | Customer-managed keys in the provider’s key service | Personal and regulated data | Control over policy and rotation; provider infrastructure still holds keys |
> | External key management | Highest sensitivity; strong sovereignty requirements | Provider cannot decrypt without the organization; availability dependency and service limits |

<a id="sec-cloud-worked-example"></a>

## 12.6 Worked Example — Security Guardrails for the Second Migration Wave

**Context and constraints.** The reference retailer’s cloud strategy targeted 75% of workloads in cloud within three years, up from 35%, together with the exit from its owned data centre. The first wave had moved seven applications. The second migration wave covered 31 applications: test and development systems, internal applications such as the pricing engine, and the first SaaS cut-overs; the remaining customer-facing services, the rest of the replenishment group and the ERP core followed in later waves. The landing zone existed, with 42 accounts organized into a hierarchy, but its guardrails had been designed for new cloud-native development rather than for migrated applications with legacy dependencies. The security architecture practice had eight weeks before the first migrations, and migration teams were under pressure to meet the data centre exit schedule. Two of the applications handled personal data at scale, and one, the pricing engine, was a crown jewel.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-12-4"></a>



Table 12.4: Options considered for security in the second migration wave

| Option | Description | Main drawback |
|:---|:---|:---|
| Security review per application | Each migration reviewed individually before cut-over | Slow; inconsistent results; bottleneck for 31 applications |
| Migrate first, harden later | Lift and shift into existing accounts, then apply controls after migration | Exposure during and after migration; hardening rarely completed |
| Guardrails as a migration product | Preventive policies, detective rules with auto-remediation and migration patterns, with review only for exceptions and crown jewels | Up-front design effort; policies may block legacy designs |



**Outcome.** The retailer chose guardrails as a migration product. A new organizational unit for migrated workloads inherited the 21 preventive policies and added three: no public IP addresses on virtual machines, no management ports reachable from outside the hub, and mandatory customer-managed keys for storage tagged as personal data. Fifty-two detective rules ran in the CNAPP, of which 18 had automated remediation, such as removing public access from storage and enabling encryption. Three migration patterns — rehosted virtual machine behind the application gateway, replatformed web application on the container platform, and database moved to a managed service with private endpoints — came with infrastructure-as-code templates. Applications that fitted a pattern needed no individual review; the pricing engine and the two personal-data applications received full threat models. <a href="#fig-12-5">Figure 12.5</a> shows guardrails for the second migration wave.



<a id="fig-12-5"></a>

![Guardrails for the second migration wave](../../assets/diagrams/rendered/ch12-migration-guardrails.png)

*Figure 12.5: Guardrails for the second migration wave*



**Costs and measures.** Designing and testing the guardrails and patterns took about 120 days of effort from security and platform engineers. All 31 applications migrated on schedule; 27 fitted a pattern and four needed exceptions, each recorded with an owner and an expiry. After the wave, posture management showed no publicly accessible storage, no exposed management ports and encryption with customer-managed keys for all personal-data storage. Critical findings in migrated accounts averaged under one per account at any time, compared with 14 per account in the pre-landing-zone accounts. The patterns were reused for the later waves with minor changes.

**Failure scenario.** In the second week, an auto-remediation rule removed public read access from a storage bucket that served product images to the website, because nothing marked the bucket as intended public content. The bucket sat in a shared-services account where public storage was still allowed by a recorded exception, so only the detective rule applied. Product images disappeared from the website for about 25 minutes until the rule’s alert was traced and the access restored. The retailer moved public content behind the content delivery network with origin access control, so that no bucket needed public access, introduced a designated-public tag with approval for the rare remaining cases, and ran every new auto-remediation rule in notification mode for two weeks before enabling remediation.

> [!NOTE]
>
> ### Review Checklist — Cloud Security Architecture
>
> - □ Customer-side responsibilities are mapped per service and assigned to teams, including SaaS configuration and integrations.
> - □ The account hierarchy isolates workloads, and logs flow to a protected archive account.
> - □ Preventive organization policies block the most damaging misconfigurations, with a designed exception path.
> - □ Human access uses federation and short-lived credentials; production changes go through pipelines.
> - □ Entitlements, resource policies, cross-account trusts and escalation paths are analysed continuously.
> - □ Posture findings are routed to owners, fixed in code and promoted to pipeline checks and policies.
> - □ Residency, key control and exit plans are decided per data class and important service.

*Developed as a case:* [Security guardrails for the second cloud migration wave](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cloud-wave-guardrails/index.html).

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- Most cloud incidents arise on the customer’s side of the shared responsibility model, so customer-side duties must be mapped per service and assigned.
- A secure landing zone builds security into the foundation of every workload: account structure, identity, network, logging, security services and policies.
- In cloud, permissions are the perimeter, so changes to production should flow through pipelines, with read-only human access and just-in-time elevation.
- Posture management compares actual configuration with intended state, and cloud-native protection secures workloads at run time.
- Multi-cloud use and sovereignty questions shape key control, residency and exit choices.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  Who should carry customer-side responsibilities for a cloud service, and why must they be explicit (<a href="#sec-shared-responsibility">Section 12.1</a>)?
2.  When should a cloud security rule be preventive, detective with auto-remediation or detective with a ticket (<a href="#sec-secure-landing-zones">Section 12.2</a>)?
3.  Why does the chapter treat permissions as the cloud perimeter, and how should engineers change production resources (<a href="#sec-cloud-entitlements">Section 12.3</a>)?
4.  What are the trade-offs of provider-native tools, a consolidated CNAPP and best-of-breed tools for posture and protection (<a href="#sec-posture-management">Section 12.4</a>)?
5.  In the second wave, why did product images disappear from the website, and how did the team change public content and new remediation rules (<a href="#sec-cloud-worked-example">Section 12.6</a>)?

<a id="sec_12_8"></a>

## 12.8 Further Reading

<!-- library:further-reading ch12 -->

- Cloud Security Alliance. *Security Guidance for Critical Areas of Focus in Cloud Computing, Version 5*. CSA, 2024.
- Cloud Security Alliance. *Cloud Controls Matrix (CCM)* and *Consensus Assessments Initiative Questionnaire (CAIQ)*.
- Briggs, B. and Kassner, E. *Enterprise Cloud Strategy*, 2nd edition. Microsoft Press, 2017.
- ISO/IEC 27017:2026. *Information Security, Cybersecurity and Privacy Protection — Information Security Controls Based on ISO/IEC 27002 for Cloud Services*.
- ISO/IEC 27018:2025. *Information Security, Cybersecurity and Privacy Protection — Code of Practice for Protection of PII in Public Clouds Acting as PII Processors*.
- Regulation (EU) 2023/2854. *Data Act*. 2023.
- Kief Morris. *Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age*, 3rd edition. O’Reilly Media, 2025.
- Center for Internet Security. *CIS Benchmarks*. Consulted December 2026.

<!-- /library -->

---

← [11. Network Security Architecture](ch11-network-security-architecture.md) · [Contents](../../README.md) · [13. Platform and Workload Security](ch13-platform-and-workload-security.md) →
