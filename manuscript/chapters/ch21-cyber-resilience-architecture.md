← [20. Security Architecture for AI Systems](ch20-security-architecture-for-ai-systems.md) · [Contents](../../README.md) · [22. Security Governance, Compliance and Regulation](ch22-security-governance-compliance-and-regulation.md) →

<a id="sec-cyber-resilience-architecture"></a>

# 21. Cyber Resilience Architecture

Every control in this book can fail. Credentials are phished, suppliers are compromised, vulnerabilities are exploited before patches exist, and administrators make mistakes. Cyber resilience architecture accepts that some attacks will succeed and designs the organization to keep its most important services running, limit how far an attacker can reach, and recover quickly and cleanly even from attacks designed to destroy data and backups. It differs from traditional disaster recovery, which assumes that failures are accidental and that backups and recovery systems are trustworthy; in a cyber attack, the attacker may have been inside for weeks, may control administrator accounts and may have deleted or encrypted the backups first. This chapter covers assume-breach design and blast radius, cyber recovery with immutable backups, vaults and clean rooms, ransomware-resilient design, the minimum viable company, and testing resilience. The *Enterprise Architecture Handbook* covers operational resilience and continuity at enterprise level in [Section 15.6](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience); the *Solutions Architecture Handbook* covers availability, recovery and continuity for one solution in [Section 12.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_4). [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch15-containment-eradication-recovery.md#sec-containment-eradication-recovery) covers how incidents are detected and handled; this chapter covers the architecture that makes containment and recovery possible.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A single compromised administrator account could reach every system, including the backups.
> - Disaster recovery replicates data to a second site, including any corruption or encryption.
> - Nobody knows how long it would take to rebuild identity, networks and core services from scratch.
> - The business has never defined which services must run first, and how, if everything is down.
> - Restore tests cover individual servers, not the recovery of a whole business service after an attack.

> [!TIP]
>
> ### Key Takeaway
>
> Design as if attackers are already inside: limit the blast radius of any identity, system or site; keep immutable, isolated copies of what the important services need, under a separate identity domain; prepare clean environments and a tested recovery sequence that starts with identity; define the minimum viable company and its manual fallbacks with the business; and prove recovery through regular, realistic exercises.

<a id="sec-assume-breach-blast-radius"></a>

## 21.1 Assume Breach and Blast Radius

Assume breach is a design stance: every component is designed on the assumption that its neighbours, its network or its administrators may be compromised. Blast radius is the measure of how much damage a single compromise can cause. <a href="#fig-21-1">Figure 21.1</a> shows cells and protected accounts that limit blast radius.



<a id="fig-21-1"></a>

![Cells and protected accounts that limit blast radius](../../assets/diagrams/rendered/ch21-blast-radius.png)

*Figure 21.1: Cells and protected accounts that limit blast radius*



<a id="sec_21_1_1"></a>

### 21.1.1 Assume-Breach Design

**Definition.** Assume-breach design builds systems so that the compromise of any single component, identity or network segment has limited, detectable and recoverable consequences.

**Purpose.** It shifts the goal from perfect prevention, which is unattainable, to bounded impact.

**What it includes.** No implicit trust between components, as in the zero trust architecture of <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>. Least privilege for every identity, human and machine. Segmentation that contains lateral movement (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Detection at boundaries and on high-value actions. Data protection that limits what a compromised component can read (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Recovery capabilities independent of the systems they recover. Design reviews that ask “what if this component is compromised?” for every element.

**Why it is needed.** Most serious incidents involve an attacker who has bypassed the perimeter. Designs that assume the inside is safe collapse once that happens.

Assume breach is a question asked in every review rather than a separate control. For each component, the reviewer asks what an attacker who controlled it could reach, change or destroy, and whether that is acceptable. The answers drive segmentation, privilege and recovery decisions more directly than any checklist.

<a id="sec_21_1_2"></a>

### 21.1.2 Blast Radius Analysis

**Definition.** Blast radius analysis estimates the systems, data, sites and business services that a single compromise could affect.

**Purpose.** It identifies the compromises with the largest potential impact and directs effort to reducing them.

**What it includes.** Analysis per identity, component and site of what each can reach. Attack path analysis through directories, cloud permissions and network routes (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Mapping of reachable assets to important business services. Identification of shared components whose compromise affects many services, such as identity providers, management tools, backup systems and software distribution. Measures such as the number of identities with a path to domain administration. Tracking of blast radius over time.

**Why it is needed.** Without analysis, organizations underestimate how far a single compromise can reach, especially through management tools and service accounts.

Management planes have the largest blast radius. An endpoint management tool, a backup console, a hypervisor manager or a cloud organization administrator can affect every system at once. These deserve the strongest protection in the architecture: privileged access workstations, phishing-resistant authentication, separation of duties and monitoring, as in <a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>.

<a id="sec_21_1_3"></a>

### 21.1.3 Cells, Partitions and Isolation

**Definition.** Cell-based architecture divides a system into independent units, each serving a subset of users, sites or functions, so that a failure or compromise in one cell does not spread to others.

**Purpose.** It limits the impact of failures and attacks to a fraction of the service.

**What it includes.** Cells by geography, store group, customer segment or function. Independent infrastructure, data and deployment per cell where practical. Routing that directs users to their cell. Limits on cross-cell communication. Staged deployment of changes cell by cell. For stores, each store as a cell that can operate alone (<a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a>). For cloud, separate accounts and regions per environment and domain (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>).

**Why it is needed.** Monolithic systems fail or are compromised as a whole. Cells turn total outages into partial ones.

Retail has a natural cell: the store. A store that can sell offline, with its own cached data and credentials, is a cell whose failure affects one location and whose isolation during an incident stops spread without stopping trade. Extending that idea to distribution centres, regions of the online platform and groups of stores gives the architecture natural containment boundaries.

<a id="sec_21_1_4"></a>

### 21.1.4 Identity Blast Radius

**Definition.** Identity blast radius is the set of systems and data that a compromised identity, or the compromise of an identity system, can affect.

**Purpose.** Reducing it addresses the most common way attackers expand their reach: through credentials and directory permissions.

**What it includes.** Tiered administration that separates identity, server and workstation administration (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Removal of standing privileges through just-in-time access. Separate identity domains for recovery systems, such as backups. Reduction of paths to domain and cloud administration. Protection of identity providers and their signing keys (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Break-glass accounts outside normal identity, stored securely and monitored.

**Why it is needed.** Attackers who reach a directory administrator can control almost everything. Identity systems are both the most valuable target and the hardest dependency to recover.

The separate identity domain for backups is one of the highest-value resilience measures. If backup administration uses the production directory, an attacker with domain administration can delete backups before deploying ransomware. A separate domain, with its own credentials, hardware keys and administrators, means that compromising production identity does not compromise recovery.

<a id="sec_21_1_5"></a>

### 21.1.5 Control Plane Resilience

**Definition.** Control plane resilience protects and preserves the ability to manage infrastructure — cloud management, configuration, deployment and orchestration — during and after an attack.

**Purpose.** It ensures that responders can still change, isolate and rebuild systems when attackers have targeted management tools.

**What it includes.** Infrastructure as code stored in protected repositories, with copies outside production. Cloud organization policies that protect logging, security tooling and backup accounts from deletion (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>). Break-glass access to cloud organizations and identity providers. Out-of-band management networks for critical infrastructure. Pipelines able to rebuild environments from code. Protection against mass deletion, such as deletion protection and retention locks.

**Why it is needed.** Destructive attacks often target management planes: deleting cloud resources, wiping hypervisors or corrupting configuration repositories. Without a resilient control plane, rebuilding is manual and slow.

Infrastructure as code is a recovery asset as much as a delivery practice. An environment that can be rebuilt from code and images in hours turns a destructive attack on infrastructure into a redeployment. That requires the code, images and pipelines themselves to be protected and copied somewhere the attacker cannot reach (<a href="#sec_21_2_3">21.2.3</a>).

**Example.** The reference retailer added an assume-breach question to its review templates and measured blast radius quarterly. Identities with a path to domain administration had fallen from 2,140 to 37 (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Backup administration moved to a separate identity domain with hardware keys. Each store was treated as a cell able to trade offline for 2 hours (<a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a>), and the online platform was split into two cells by region with staged deployments. Cloud organization policies prevented deletion of the logging, security tooling and backup accounts, even by organization administrators, without a two-person break-glass procedure.

> [!WARNING]
>
> ### Common Pitfall
>
> Backups administered from the production directory. Backups are immutable on paper, but the backup console uses the same domain accounts as everything else, and an attacker with domain administration shortens retention or deletes the vault before deploying ransomware. Administer backups from a separate identity domain with its own strong authentication.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to limit blast radius in a large platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Segmentation and least privilege within one platform | Moderate scale; strong identity and network controls | Lower cost; a platform-wide compromise remains possible |
> | Cells with independent infrastructure | Large scale or strict tolerances for partial outage | Contained failures and attacks; duplication and routing complexity |
> | Separate platforms per domain or business unit | Regulatory or acquisition boundaries | Strong isolation; inconsistent controls and higher operating cost |

<a id="sec-cyber-recovery"></a>

## 21.2 Cyber Recovery: Immutable Backups, Vaults and Clean Rooms

Cyber recovery is the ability to restore services after an attack that has compromised production, its administrators and possibly its backups. It needs copies the attacker cannot change, environments the attacker cannot reach, and a sequence that rebuilds trust before restoring data. <a href="#fig-21-2">Figure 21.2</a> shows recovery from a cyber recovery vault through a clean room.



<a id="fig-21-2"></a>

![Recovery from a cyber recovery vault through a clean room](../../assets/diagrams/rendered/ch21-recovery-vault.png)

*Figure 21.2: Recovery from a cyber recovery vault through a clean room*



<a id="sec_21_2_1"></a>

### 21.2.1 From Disaster Recovery to Cyber Recovery

**Definition.** Disaster recovery restores services after accidental failures or site loss; cyber recovery restores services after malicious attacks, assuming that production systems, credentials and recent data may be compromised.

**Purpose.** Distinguishing them ensures that recovery plans address the threat that most often causes total outages today.

**What it includes.** Disaster recovery features such as replication, failover regions and snapshots, which copy whatever production contains, including encryption and malware. Cyber recovery features: immutable copies, isolation, separate identity, integrity verification, clean environments and longer retention to reach a point before compromise. Different recovery objectives for the two scenarios. Plans that cover both.

Disaster recovery and cyber recovery answer different scenarios, as the table compares.

<a id="tbl-21-1"></a>



Table 21.1: Disaster recovery and cyber recovery compared

| Aspect | Disaster recovery | Cyber recovery |
|:---|:---|:---|
| Scenario | Site, region or component failure | Deliberate destruction or encryption by an attacker |
| Copies | Replicas and snapshots of current production | Immutable, isolated copies |
| What copies contain | Whatever production contains, including malware | A point before the compromise, verified for integrity |
| Identity and administration | Shared with production | Separate identity domain and administrators |
| Recovery target | Short, often minutes to hours | Longer and realistic, including investigation and clean rebuild |



**Why it is needed.** Replication protects against a lost data centre, not against an attacker who encrypts data that then replicates. Many organizations discover this during their first ransomware attack.

Recovery point objectives also change meaning. In disaster recovery, the most recent copy is best. In cyber recovery, the most recent copy may contain the attacker’s changes or dormant malware, so recovery may need to go back days or weeks to a known clean point and then replay or re-enter data. Retention long enough to reach before the likely dwell time of an attacker is a cyber recovery requirement.

<a id="sec_21_2_2"></a>

### 21.2.2 Immutable Backups

**Definition.** Immutable backups are copies that cannot be modified or deleted, by anyone, for a defined retention period.

**Purpose.** They guarantee that a recoverable copy exists even if attackers gain full administrative control of production and backup systems.

**What it includes.** Object storage with retention locks in compliance mode, which even administrators cannot shorten. Write-once storage or backup appliances with hardened immutability. Retention periods sized to attacker dwell time and business needs. Protection of backup catalogues and encryption keys with the same rigour (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>). Monitoring of backup success, retention settings and unusual deletion attempts. Coverage of SaaS data, configurations and infrastructure code, not only databases and files.

**Why it is needed.** Attackers routinely target backups before deploying ransomware. Backups that administrators can delete are backups that attackers can delete.

Immutability is only as strong as its weakest setting. A retention lock in governance mode can be removed by privileged users; a backup appliance with an exposed management interface can be reset; encryption keys held in production key services can be destroyed. Immutable backup design must cover storage, catalogue, keys and administration together.

<a id="sec_21_2_3"></a>

### 21.2.3 Cyber Recovery Vaults

**Definition.** A cyber recovery vault is an isolated environment holding immutable copies of the data, configurations and tools needed to recover important services, separated from production by network, identity and administration.

**Purpose.** It provides a last line of recovery that survives even a complete compromise of production and its regular backups.

**What it includes.** A separate cloud organization, account set or physical environment. Separate identity domain and administrators, with hardware-bound authentication. Network isolation, with copies pulled into the vault rather than pushed from production. Immutable storage. Copies of critical data, infrastructure code, golden images, secrets and keys in escrow, PKI materials and recovery runbooks. Integrity scanning of copies for malware and corruption. Monitoring independent of production.

**Why it is needed.** Regular backups share infrastructure, networks or identities with production to some degree. A vault removes those shared dependencies for the assets that matter most.

The vault should hold what is needed to rebuild, not only data. Restoring a database is useless if the identity provider, certificates, secrets and infrastructure code needed to run the application are gone. Scoping the vault from the recovery sequence (<a href="#sec_21_2_5">21.2.5</a>) for each important service ensures that it contains everything the sequence requires.

<a id="sec_21_2_4"></a>

### 21.2.4 Clean Rooms and Isolated Recovery Environments

**Definition.** A clean room, or isolated recovery environment, is a trusted environment in which systems are restored, verified and rebuilt before being returned to production.

**Purpose.** It prevents recovery from reintroducing the attacker’s access or malware.

**What it includes.** Environments built from infrastructure code and trusted images, with no connection to compromised production. Forensic tooling to examine restored systems. Scanning of restored data and systems for indicators of compromise. Rebuilding of identity and credentials before applications. Staged reconnection to networks once systems are verified. Templates that create the clean room on demand in a separate account or region.

**Why it is needed.** Restoring directly into compromised infrastructure, or restoring systems that still contain the attacker’s backdoors, leads to reinfection, sometimes within hours.

Clean rooms should be ready before they are needed. Building one during an incident, while executives ask when the shop will reopen, invites shortcuts. A templated clean room that can be deployed in hours, exercised regularly, turns recovery into a rehearsed procedure. [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch15-containment-eradication-recovery.md#sec-eradication-rebuild) covers the forensic and eradication work done inside it.

<a id="sec_21_2_5"></a>

### 21.2.5 Recovery Sequencing and Dependencies

**Definition.** Recovery sequencing is the order in which infrastructure, platforms and applications are restored, determined by their dependencies.

**Purpose.** It makes recovery efficient and avoids restoring applications that cannot run because their dependencies are missing.

**What it includes.** Dependency maps from the application repository and service mapping (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>). A typical order: identity and directory, DNS and network services, PKI and secrets, security tooling and logging, platforms, data stores, then applications in order of business priority. Recovery runbooks per step with owners and estimated times. Automation for repeatable steps. Decision points, such as choosing the recovery point after forensic analysis. Measures of recovery time per step from exercises.

**Why it is needed.** Without sequencing, teams restore applications in parallel and discover that none can authenticate, resolve names or obtain certificates.

Identity always comes first and takes longest. Every other system depends on authentication, and a compromised directory must be rebuilt or thoroughly cleaned before it can be trusted. Measuring how long identity recovery takes, and reducing it through preparation, often has more effect on total recovery time than any other step.

**Example.** The reference retailer’s store back-office systems had immutable backups under a separate identity domain, and quarterly tests restored a sample store in 1 hour 40 minutes (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Central systems used cloud backups with retention locks in compliance mode for 35 days. A dependency map for each of the 6 important business services showed that all depended on workforce identity, PKI and the secrets manager, which became the first steps of every recovery runbook. The vault and clean room for central systems are described in the worked example.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating replication as backup. The disaster recovery region receives every write within seconds, so it also receives the ransomware’s encryption within seconds. Keep replication for availability, and add immutable, isolated copies with retention long enough to reach a point before the compromise.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the cyber recovery capability for an important service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Immutable backups in the production environment | Moderate impact; separate backup identity in place | Lower cost; shares some infrastructure with production |
> | Cyber recovery vault with separate identity | Important services and crown jewels | Survives full production compromise; cost and operational discipline |
> | Recovery-as-a-service from a specialist provider | Limited in-house capacity; standard platforms | Expertise and tested environments; dependency and data in provider custody |

<a id="sec-ransomware-resilient-design"></a>

## 21.3 Ransomware-Resilient Design

Ransomware is the threat that most often turns a security incident into a business crisis. It combines intrusion, privilege escalation, data theft, destruction of backups and encryption at scale. Architecture can disrupt each stage. <a href="#fig-21-3">Figure 21.3</a> shows the ransomware attack chain and the design controls that break it.



<a id="fig-21-3"></a>

![The ransomware attack chain and the design controls that break it](../../assets/diagrams/rendered/ch21-ransomware-chain.png)

*Figure 21.3: The ransomware attack chain and the design controls that break it*



<a id="sec_21_3_1"></a>

### 21.3.1 The Ransomware Attack Chain

**Definition.** The ransomware attack chain is the sequence of stages in a typical ransomware operation, from initial access to extortion.

**Purpose.** Mapping architectural controls to each stage shows where the organization can stop or limit an attack.

**What it includes.** Initial access through phishing, stolen credentials, exposed services or suppliers. Establishment of persistence and command and control. Privilege escalation through directory weaknesses and credential theft. Lateral movement to servers and management tools. Discovery of backups and data. Exfiltration of data for extortion. Destruction of backups and security tools. Encryption, often through management tools or hypervisors. Extortion and leak threats.

**Why it is needed.** Each stage is an opportunity. Controls that stop privilege escalation or protect backups can turn a full encryption into a contained intrusion.

The controls are mostly those of earlier chapters, seen through one scenario: phishing-resistant authentication (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>), privileged access tiers (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>), segmentation and egress control (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>), hardened and allow-listed servers (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>), supplier access patterns (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>) and immutable backups (<a href="#sec-cyber-recovery">21.2</a>). Mapping them to the chain, and testing the chain end to end, shows which gaps matter most.

<a id="sec_21_3_2"></a>

### 21.3.2 Protecting Backup and Management Systems

**Definition.** Protecting backup and management systems hardens the tools attackers use to destroy recovery options and to deploy ransomware at scale.

**Purpose.** It removes the attacker’s most effective levers.

**What it includes.** Backup systems administered from a separate identity domain, with multi-person approval for retention changes and deletions. Hypervisor and virtualization management isolated, with no directory integration that production administrators can abuse. Endpoint and software distribution tools protected as tier 0 systems (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Tamper protection on endpoint security agents. Monitoring of mass changes, such as many hosts receiving the same script. Separate credentials for each management system.

**Why it is needed.** Ransomware operators favour management tools because they reach every system at once, and backup consoles because destroying backups forces payment.

Hypervisors have become a favourite target because encrypting a host encrypts all its virtual machines at once and bypasses endpoint agents inside them. Isolating hypervisor management on its own network, with separate accounts and no web interfaces exposed to user networks, removes a path that many organizations leave open.

<a id="sec_21_3_3"></a>

### 21.3.3 Containment by Design

**Definition.** Containment by design builds the ability to isolate sites, segments, identities and systems quickly into the architecture, so that responders can stop spread without improvising.

**Purpose.** It gives responders reliable, rehearsed levers to limit an active attack.

**What it includes.** Pre-defined isolation actions per site and zone, such as cutting stores off from the central network while they trade offline. Network policies that can be switched to restrictive modes. Ability to disable groups of accounts, revoke tokens and rotate credentials at scale. Disconnection of supplier access in minutes (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>). Clear authority to trigger each action. Runbooks tested in exercises. Understanding of the business impact of each action.

**Why it is needed.** During an active attack, minutes matter. Responders who must design isolation on the fly either act too late or break more than necessary.

Containment actions must be business-safe to be used. If isolating stores stops all sales, executives will hesitate; if stores keep trading offline for two hours, isolation becomes an easy decision. The offline capabilities of <a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a> and the cells of <a href="#sec_21_1_3">21.1.3</a> are therefore containment enablers as well as resilience features.

<a id="sec_21_3_4"></a>

### 21.3.4 Exfiltration and Extortion

**Definition.** Exfiltration and extortion are the theft of data and the threat to publish it, which most ransomware operations now combine with encryption.

**Purpose.** Addressing them recognizes that good backups alone no longer remove the attacker’s leverage.

**What it includes.** Egress controls that limit where servers can send data (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Volume baselines that detect large transfers. Data minimization and retention, so less data can be stolen (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Encryption and tokenization that make stolen data less useful. Data inventories that let the organization assess quickly what was taken. Legal, regulatory and communication preparation for notification.

**Why it is needed.** Organizations that can restore from backups still face extortion over stolen data, with regulatory notification and reputational consequences.

Knowing what was taken is the hardest part. An organization that cannot tell whether customer records left its network must assume the worst for notification. Egress logs, data access audit (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>) and the data inventory let responders bound the exposure, which can make the difference between notifying millions and notifying none.

<a id="sec_21_3_5"></a>

### 21.3.5 Crisis Decision Support

**Definition.** Crisis decision support prepares the information, authority and policies that executives need to make decisions during a severe cyber incident.

**Purpose.** It ensures that decisions about isolation, recovery, payment, notification and communication are made quickly and soundly.

**What it includes.** A crisis management structure with named decision makers. Pre-agreed positions, such as the organization’s stance on ransom payment and the legal and sanctions constraints on it. Impact information per important service and per containment action. Insurance requirements and notification duties. Regulatory notification timelines, such as <span data-source="eu-directive-2022-2555">NIS2</span> early warning within 24 hours. Templates for internal and external communication. Exercises with executives.

**Why it is needed.** Severe incidents force decisions under pressure with incomplete information. Preparation turns them from improvisation into execution of agreed policy.

The ransom question is best answered in advance. Paying does not guarantee recovery, may be prohibited where sanctions apply, and funds further attacks. An organization whose board has agreed a position, and whose architecture makes recovery without payment credible, avoids debating it at three in the morning.

**Example.** The reference retailer mapped its controls against the ransomware attack chain and found the weakest stage was hypervisor management in its remaining data centre, which was isolated on a dedicated network with separate accounts. Backup retention changes needed approval by two administrators of the backup domain. Containment runbooks defined store isolation, supplier access revocation and mass token revocation, each with an authorized decision maker. The board agreed a position against paying ransoms except under conditions decided by the crisis committee with legal advice, and the cyber insurer reviewed the evidence (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Planning for encryption but not theft. Immutable backups are in place, and the organization believes it is ransomware-proof, until the attacker publishes stolen customer data instead. Add egress control, data minimization and data access audit, and prepare notification and communication for extortion.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how stores are handled when ransomware is detected centrally.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep stores connected and monitor | No sign of spread towards stores; strong segmentation | Normal trading; risk if spread is detected late |
> | Isolate stores and trade offline | Spread possible; stores can trade offline within tolerance | Contains spread; offline limits on refunds and promotions apply |
> | Close affected stores | Store systems compromised or offline mode unavailable | Stops harm; direct revenue loss and customer impact |

<a id="sec-minimum-viable-company"></a>

## 21.4 Minimum Viable Company

When everything is down, the organization must decide what it needs first to keep operating. The minimum viable company is that smallest set of services, data, people and infrastructure, defined in advance with the business. <a href="#fig-21-4">Figure 21.4</a> shows the minimum viable company and what it depends on.



<a id="fig-21-4"></a>

![The minimum viable company and what it depends on](../../assets/diagrams/rendered/ch21-mvc.png)

*Figure 21.4: The minimum viable company and what it depends on*



<a id="sec_21_4_1"></a>

### 21.4.1 Defining the Minimum Viable Company

**Definition.** The minimum viable company is the smallest set of capabilities that allows the organization to keep trading, meet its essential obligations and recover the rest.

**Purpose.** It gives recovery a clear first target and focuses preparation on what matters most.

**What it includes.** The important business services and the minimum level of each, such as stores selling with cash and cards, online ordering for a reduced range, and paying suppliers and staff. Supporting capabilities, such as identity, communication and finance. Essential obligations, such as food safety, payroll and regulatory reporting. Agreement by business leaders on priorities. Links to impact tolerances and recovery objectives.

**Why it is needed.** Recovering 150 applications at once is impossible. Without agreed priorities, recovery follows whoever shouts loudest.

Defining the minimum viable company is a business exercise led by architecture. Business leaders decide what must work; architects trace what that requires, often discovering that a “minor” system such as a label printing service or a price file distribution job is essential to the minimum. The exercise usually changes the recovery order and reveals missing fallbacks.

<a id="sec_21_4_2"></a>

### 21.4.2 Minimum Viable Services and Data

**Definition.** Minimum viable services and data are the technical components and datasets that the minimum viable company needs, traced through dependencies.

**Purpose.** They define the scope of priority recovery and of the cyber recovery vault.

**What it includes.** Applications, platforms and infrastructure for each minimum business capability. Data needed to operate, such as product, price, stock, customer orders, supplier and payroll data. Reference data that is easy to overlook, such as tax rules, store configurations and certificates. Dependency maps and recovery sequence (<a href="#sec_21_2_5">21.2.5</a>). Mapping to the crown jewels of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>. Regular review as systems change.

**Why it is needed.** The minimum viable company is only as recoverable as its least protected dependency.

Data currency matters as much as data presence. Product and price data restored from three days ago can be used with known corrections; payroll data from last month cannot pay this month’s staff correctly. For each dataset, the minimum viable definition should state how current it must be and how missing changes will be recovered, for example by re-entry from suppliers or stores.

<a id="sec_21_4_3"></a>

### 21.4.3 Manual and Degraded Operations

**Definition.** Manual and degraded operations are procedures that let the business continue at reduced capacity without some or all of its systems.

**Purpose.** They buy time for recovery and reduce the pressure that leads to unsafe shortcuts.

**What it includes.** Offline store trading with cached data (<a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a>). Paper-based or spreadsheet processes for picking, receiving and ordering. Manual payment of critical suppliers and staff with bank fallback procedures. Customer service scripts for when systems are unavailable. Printed or offline copies of essential information. Training and periodic exercise of each procedure. Defined limits of each degraded mode.

Each degraded mode keeps one minimum capability running and has its own limits, as the table summarizes.

<a id="tbl-21-2"></a>



Table 21.2: Degraded modes for minimum capabilities

| Capability | Degraded mode | Depends on |
|:---|:---|:---|
| Store sales | Offline trading with cached prices, products and staff credentials | Till caches and offline card limits agreed with the acquirer |
| Picking, receiving and ordering | Paper or spreadsheet processes | Printed or offline reference data |
| Paying suppliers and staff | Manual payment through bank fallback procedures | Offline contact lists and bank channels |
| Customer service | Scripts for when systems are unavailable | Out-of-band communication channels |



**Why it is needed.** Recovery of complex systems takes days. Organizations that can operate manually during that time lose far less than those that must stop.

Degraded modes must be practised. A paper picking process documented years ago, with forms nobody can find and staff who have never used it, will not work under pressure. Exercising each procedure at least yearly, with the people who would run it, keeps it alive, as the reference retailer did for its distribution centres (<a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a>).

Services that depend on AI need a degraded mode too. If the model provider is unavailable, or an assistant must be switched off because it is being manipulated, customers and staff still need a route. The retailer’s customer assistant can be disabled at the model gateway without a release, and contacts then go to the contact centre as they did before the assistant existed. Designing that switch, and testing that the service works without the model, matters more as agents take over work that people used to do: an organization that has let the manual skill lapse cannot fall back to it.

<a id="sec_21_4_4"></a>

### 21.4.4 Crisis Communication and Infrastructure

**Definition.** Crisis communication infrastructure provides the means for responders, executives, staff and partners to communicate when normal systems are compromised or unavailable.

**Purpose.** It ensures that coordination continues during an incident without relying on systems the attacker may control.

**What it includes.** Out-of-band communication channels independent of the corporate identity and email, such as a separate collaboration tenant or messaging service. Contact lists held offline. Pre-provisioned accounts for responders and executives. Communication templates. Channels to stores and distribution centres that work without central systems. Arrangements with external parties, such as incident response firms, insurers and regulators.

**Why it is needed.** Attackers often read the email and chat of their victims during incidents. Responders who coordinate in compromised channels reveal their plans.

The out-of-band channel must be used in exercises, or it will not be used in a crisis. Accounts expire, people forget how to join, and the channel itself may not have been tested at scale. Running every major exercise on the out-of-band channel keeps it ready.

<a id="sec_21_4_5"></a>

### 21.4.5 Recovery Objectives and Tolerances

**Definition.** Recovery objectives define the target time and data loss for restoring each service; impact tolerances define the maximum tolerable disruption of important business services.

**Purpose.** They set measurable goals for resilience design and testing.

**What it includes.** Impact tolerances for important business services, such as 2 hours for store sales and 4 hours for online ordering (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>). Recovery time and recovery point objectives per system for ordinary disruptions. Separate, realistic objectives for severe cyber scenarios, agreed with the board. Measured recovery times from exercises. Gaps between objectives and measured performance, with plans to close them.

**Why it is needed.** Objectives set without measurement are wishes. Tolerances defined only for ordinary outages give a false picture of resilience against destructive attacks.

Severe cyber scenarios need honest objectives. Restoring identity and core platforms from a vault after a full compromise takes longer than failing over to a second region. Agreeing a separate objective for the minimum viable company in such scenarios — and the degraded operations that cover the gap — is more useful than claiming the ordinary tolerance applies to every case.

**Example.** The reference retailer’s business leaders defined the minimum viable company as stores trading with cards and cash, online ordering for the core range with home delivery, store replenishment from the two largest distribution centres, customer refunds in stores, and payment of suppliers and staff. Tracing dependencies added the price file distribution, the label printing service and the bank connectivity gateway to the priority list. The board agreed a severe-scenario objective of 24 hours to restore the minimum viable company, with degraded operations covering the gap. An out-of-band collaboration tenant with pre-provisioned accounts was used in every major exercise.

> [!WARNING]
>
> ### Common Pitfall
>
> Defining the minimum viable company in IT alone. Architects list the systems they consider critical, and the first real exercise shows that stores cannot open without a label printing service or a price file job nobody listed. Define the minimum with business leaders, then trace every dependency of what they choose.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to cover the gap between severe-scenario recovery time and business tolerance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Invest to shorten recovery | Gap is large and degraded operation is impractical | Faster recovery; cost of vaults, automation and duplicated capacity |
> | Degraded and manual operations | Business can operate at reduced capacity for days | Lower technical cost; requires training, exercises and staff time |
> | Accept the gap with insurance and board decision | Residual scenario is rare and impact within appetite | Lowest cost; real losses if the scenario occurs |

<a id="sec-testing-resilience"></a>

## 21.5 Testing Resilience

Resilience that has not been tested is a hypothesis. Testing ranges from restoring a single backup to rebuilding the minimum viable company in a clean room, and from tabletop discussions to adversary emulation. <a href="#fig-21-5">Figure 21.5</a> shows kinds of resilience testing feeding one learning loop.



<a id="fig-21-5"></a>

![Kinds of resilience testing feeding one learning loop](../../assets/diagrams/rendered/ch21-resilience-testing.png)

*Figure 21.5: Kinds of resilience testing feeding one learning loop*



<a id="sec_21_5_1"></a>

### 21.5.1 Restore Testing

**Definition.** Restore testing verifies that backups and vault copies can be restored to working systems within objectives.

**Purpose.** It proves that recovery assets are complete, uncorrupted and usable.

**What it includes.** Regular automated restores of samples of backups. Full restores of important services into isolated environments. Restores using only vault assets, escrowed keys and documented procedures, without access to production. Measurement of restore times against objectives. Verification of data integrity and application function after restore. Tracking of failures and fixes.

**Why it is needed.** Backups fail silently: jobs report success while missing data, keys are lost, catalogues are corrupted or restores take far longer than assumed.

The most valuable restore tests remove assumptions. Restoring with production available tests the backup; restoring without production, using only what the vault holds, tests the recovery. The difference often reveals missing keys, certificates, configuration or knowledge, as the worked example shows.

<a id="sec_21_5_2"></a>

### 21.5.2 Scenario Exercises

**Definition.** Scenario exercises walk teams and executives through realistic incidents to test plans, decisions and coordination.

**Purpose.** They test the human and organizational side of resilience, which technical tests do not cover.

**What it includes.** Tabletop exercises for executives, crisis teams and technical responders. Scenarios drawn from the risk analysis (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>), such as store ransomware, a compromised supplier or an identity provider outage. Injects that force decisions on isolation, payment, notification and communication. Participation of business, legal, communication and suppliers. Use of the out-of-band channel. Findings and improvement actions with owners.

**Why it is needed.** Plans that have never been discussed under pressure contain gaps in authority, information and coordination that only exercises reveal.

Exercises should be uncomfortable. A scenario that the team handles easily teaches little; one that forces trade-offs between revenue and containment, or reveals that nobody knows who can authorize store isolation, produces improvements. [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch20-exercises-adversary-emulation.md#sec-tabletop-exercises) covers the design and running of exercises in detail.

<a id="sec_21_5_3"></a>

### 21.5.3 Adversary Emulation and Purple Teaming

**Definition.** Adversary emulation reproduces the tactics of real attackers against the organization’s environment; purple teaming runs such exercises jointly with defenders to improve detection and response.

**Purpose.** It tests whether architecture and detection actually stop or reveal the attack paths that matter.

**What it includes.** Scenarios based on threat intelligence and frameworks such as <span data-source="mitre-attack">MITRE ATT&CK;</span>. Emulation of the ransomware chain from realistic initial access, such as a compromised supplier laptop. Testing of privilege escalation paths, backup access and containment actions. Joint review with defenders after each step. Findings that feed architecture and detection improvements. Safe limits for production environments.

**Why it is needed.** Attack path analysis on paper misses paths that only appear when someone tries them, such as local accounts or forgotten service accounts.

The reference retailer’s purple team exercise that found a shared local administrator account on store servers (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>) is typical. The architecture said such paths had been removed; the exercise showed one remained. Regular adversary emulation keeps the gap between design and reality small.

<a id="sec_21_5_4"></a>

### 21.5.4 Failure Injection

**Definition.** Failure injection deliberately introduces faults, such as lost dependencies, network partitions or unavailable services, to test how systems behave.

**Purpose.** It verifies that resilience mechanisms such as cells, fallbacks and offline modes work as designed.

**What it includes.** Planned tests that disconnect a store from central systems to verify offline trading. Simulated unavailability of the identity provider to test cached policies (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Shutdown of a region or cell. Expiry of certificates in test environments. Gradual expansion from test to production with safeguards. Measurement and learning from each test.

**Why it is needed.** Fallbacks decay. Caches expire, offline modes break after upgrades, and failover paths are never exercised until needed.

Failure injection in retail must respect trading. Testing offline mode in a store during a quiet hour, with staff briefed and a rollback plan, verifies the capability without risking sales. Over time, routine tests build confidence that the capability will work when it is needed.

<a id="sec_21_5_5"></a>

### 21.5.5 Learning from Tests and Incidents

**Definition.** Learning from tests and incidents turns findings from exercises, tests and real events into changes in architecture, procedures and objectives.

**Purpose.** It makes resilience improve over time instead of repeating the same failures.

**What it includes.** Blameless reviews of exercises and incidents. Findings recorded with owners and dates. Updates to architecture, runbooks, recovery sequences and objectives. Tracking of recurring findings. Reporting of resilience test results to the board risk committee. Sharing of lessons with suppliers and peers where appropriate.

**Why it is needed.** Exercises and incidents are expensive. Their value is lost if findings are not acted on.

Every failure scenario in this book’s worked examples ends with a change: a check added, a design altered, a procedure introduced. That is the pattern resilience learning should follow. Measuring how many findings from the previous year’s exercises were closed is a simple and revealing indicator of a resilience programme’s health.

**Example.** The reference retailer ran automated restore tests weekly on samples of central backups and quarterly full restores of one important service. Executive tabletop exercises ran twice a year, one of them on a ransomware scenario using the out-of-band channel. A purple team exercise each year emulated the ransomware chain from a supplier laptop. Offline trading was tested monthly in one store per region during quiet hours. Of 34 findings from the first year’s exercises, 29 were closed within the year.

> [!WARNING]
>
> ### Common Pitfall
>
> Restore tests that use production. Backups are restored into an environment that can still reach the production directory, key service and secrets manager, so the test passes. In a real attack those are gone. Test recovery using only the assets the vault holds and the procedures that are written down.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of resilience testing for an important service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Component restore tests | Lower-impact services; frequent automated checks | Cheap and frequent; does not test end-to-end recovery |
> | Full service recovery in an isolated environment | Important services, at least yearly | Realistic evidence of recovery time; significant effort |
> | Combined technical and executive exercise | Severe scenarios affecting several services | Tests decisions and coordination too; most expensive and disruptive |

<a id="sec-resilience-worked-example"></a>

## 21.6 Worked Example — A Cyber Recovery Vault for Important Business Services

**Context and constraints.** After store back-office recovery was addressed (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>), the risk committee asked how the central systems would recover from a destructive attack. Central backups used retention locks, but replication to the second region would copy any encryption, some backup policies were administered through the cloud organization that production administrators could reach, and encryption keys for the order database and customer data product lived only in the production key service. A recovery exercise estimated that rebuilding workforce identity, PKI, the secrets manager, the order platform and the payment integration after a full compromise would take about five days, far beyond the 24-hour severe-scenario objective for the minimum viable company. The vault had to cover the minimum viable company’s systems without duplicating the whole estate.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-21-3"></a>



Table 21.3: Options considered for a cyber recovery vault

| Option | Description | Main drawback |
|:---|:---|:---|
| Strengthen existing backups | Compliance-mode retention everywhere and stricter cloud organization policies | Still shares the cloud organization and identity with production |
| Recovery-as-a-service provider | Specialist provider holds copies and provides recovery environments | Dependency on the provider; crown-jewel data held in provider custody |
| Own cyber recovery vault and clean room | Separate cloud organization and identity, pulled immutable copies, escrowed keys, templated clean room, automated recovery sequence | Build and run cost; discipline to keep vault scope current |



**Outcome.** The retailer built its own vault in a separate cloud organization with its own identity provider, administered by four custodians using hardware security keys, any two of whom could approve changes. A collector inside the vault pulled daily copies of the minimum viable company’s data, including the order database, the customer data product, product, price and stock data, and finance and payroll exports, into storage with compliance-mode retention for 35 days, plus monthly copies kept for a year. The vault also held infrastructure code, golden images, the directory and identity provider configuration, PKI materials and escrowed copies of the keys needed to decrypt the copied data, in a dedicated HSM partition. Copies were scanned for malware and compared with expected volumes before being marked clean. A clean room template could be deployed inside the vault organization in about two hours. The recovery sequence was automated where possible: identity, DNS, PKI and secrets, logging, platforms, data, then the order platform, payment integration and supplier payment. <a href="#fig-21-6">Figure 21.6</a> shows the recovery sequence measured in the second exercise.



<a id="fig-21-6"></a>

![The recovery sequence measured in the second exercise](../../assets/diagrams/rendered/ch21-recovery-sequence.png)

*Figure 21.6: The recovery sequence measured in the second exercise*



**Costs and measures.** The vault took about ten months to build and cost about 1.9 million euros, with running costs of about 420,000 euros a year. In the second full exercise, the team restored the minimum viable company’s central systems in about 22 hours using only vault assets: identity in 6 hours, PKI and secrets in 3, platforms and data in 7 and applications in 6, with online ordering taking its first orders at hour 20. Stores can trade offline for only two of these hours, so the manual procedures of <a href="#sec_21_4_3">Section 21.4.3</a> have to cover the rest. Exercises ran twice a year, and the vault’s scope was reviewed whenever an important service gained a dependency.

**Failure scenario.** The first full exercise stopped for about nine hours at the data step. The order database copies had been taken correctly, but they were encrypted under a customer-managed key held only in the production key service, which the scenario treated as destroyed, and the key had not been included in escrow because it was created after the vault’s scope was set. The team restored the exercise by simulating access to production keys, recorded the gap, and changed the process: every customer-managed key protecting data in the vault’s scope was escrowed automatically to the vault’s HSM partition when created. Such keys are generated in an HSM and imported into the key service, because a key generated inside a cloud key service normally cannot be exported. A daily check compared keys used by copied data with keys in escrow, and the restore test of the customer data product with escrowed keys (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>) became part of every exercise.

> [!NOTE]
>
> ### Review Checklist — Cyber Resilience Architecture
>
> - □ Every design is reviewed for blast radius, and management planes are protected as the highest-value targets.
> - □ Stores, regions and platforms are designed as cells that can operate and be isolated independently.
> - □ Backups are immutable in compliance mode and administered from a separate identity domain.
> - □ A cyber recovery vault holds data, code, images, configuration and escrowed keys for the minimum viable company.
> - □ Clean room templates and an automated recovery sequence starting with identity are ready and exercised.
> - □ The minimum viable company, its degraded operations and its severe-scenario objective are agreed with the business and board.
> - □ Restore tests use only vault assets, and findings from exercises are tracked to closure.

*Developed as a case:* [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html).

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Assume breach is a design stance: each component is designed as if its neighbours, network or administrators may be compromised, and blast radius measures the damage.
- Cyber recovery needs copies the attacker cannot reach, an identity separate from production and a clean place to restore into.
- Ransomware combines intrusion, privilege escalation, data theft, destruction of backups and encryption at scale, and design must limit each of these stages.
- The minimum viable company is the smallest set of services, data, people and infrastructure needed to keep operating, defined in advance.
- Resilience that has not been tested is a hypothesis; tests range from single restores to rebuilding the minimum viable company in a clean room.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  When are cells with independent infrastructure worth their cost compared with segmentation within one platform (<a href="#sec-assume-breach-blast-radius">Section 21.1</a>)?
2.  What does a cyber recovery vault with separate identity give that immutable backups in production do not (<a href="#sec-cyber-recovery">Section 21.2</a>)?
3.  How should stores be handled when ransomware is detected centrally, and what does each option cost (<a href="#sec-ransomware-resilient-design">Section 21.3</a>)?
4.  How can the gap between severe-scenario recovery time and business tolerance be covered (<a href="#sec-minimum-viable-company">Section 21.4</a>)?
5.  In the first full vault exercise, why did recovery stop at the data step, and which key escrow and checks were added (<a href="#sec-resilience-worked-example">Section 21.6</a>)?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- Ross, R., Pillitteri, V., Graubart, R., Bodeau, D. and McQuaid, R. *Developing Cyber-Resilient Systems: A Systems Security Engineering Approach*. NIST Special Publication 800-160 Volume 2 Revision 1, 2021.
- Bartock, M. et al. *Guide for Cybersecurity Event Recovery*. NIST Special Publication 800-184,
  2016. 
- ISO 22301:2019. *Security and Resilience — Business Continuity Management Systems — Requirements*, with Amendment 1:2024 (climate action changes).
- Atchison, L. *Architecting for Scale: How to Maintain High Availability and Manage Risk in the Cloud*. 2nd edition. O’Reilly, 2020.
- MITRE. *ATT&CK;: Adversarial Tactics, Techniques and Common Knowledge*. MITRE, current version.

<!-- /library -->

- Section 21.2 in the data trilogy: *Data Architecture Handbook*, [Section 18.3, Immutable Backups and Ransomware](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-immutable-backups-and-ransomware); *Data Governance Handbook*, [Section 17.3, Immutable and Isolated Copies](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.md#sec-immutable-and-isolated-copies).

---

← [20. Security Architecture for AI Systems](ch20-security-architecture-for-ai-systems.md) · [Contents](../../README.md) · [22. Security Governance, Compliance and Regulation](ch22-security-governance-compliance-and-regulation.md) →
