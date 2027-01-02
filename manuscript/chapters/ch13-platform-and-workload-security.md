← [12. Cloud Security Architecture](ch12-cloud-security-architecture.md) · [Contents](../../README.md) · [14. Data Security Architecture](ch14-data-security-architecture.md) →

<a id="sec-platform-workload-security"></a>

# 13. Platform and Workload Security

Applications run on something: virtual machines, containers, serverless functions, managed services, laptops, handhelds and the physical buildings that house them. Each layer can be attacked, and each can undermine the controls above it. An application with perfect authorization is still exposed if its container runs as root with the host file system mounted, if its node has not been patched for a year, or if the laptop of its administrator is stolen unencrypted. Platform and workload security designs these layers so that they are hardened by default, replaced rather than repaired, isolated from each other and protected physically. This chapter covers hardening and immutable infrastructure, container and Kubernetes security architecture, serverless and managed services with tenant isolation, confidential computing, and end-user devices, media and physical security. The *Solutions Architecture Handbook* covers container and runtime platforms for one solution in [Section 12.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_3), remote access and endpoint controls in [Section 13.4.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_4_4) and physical security and media handling in [Section 13.4.6](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_4_6). [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance) covers how images and artefacts are built and verified; this chapter covers the runtime that receives them.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Servers are patched by hand, and their configuration drifts from any known baseline.
> - Containers run as root, with broad privileges, from images nobody has scanned in months.
> - Kubernetes clusters were set up quickly and never hardened.
> - Multi-tenant services share infrastructure without a clear isolation model.
> - Laptops, store devices or storage media leave the organization’s control without protection.

> [!TIP]
>
> ### Key Takeaway
>
> Build workloads from hardened, minimal images and replace them instead of patching in place; enforce restrictive defaults for containers and Kubernetes at admission; choose tenant isolation by the cost of a breach; use confidential computing where data must be protected even from the platform operator; and manage devices, media and premises with the same rigour as servers.

<a id="sec-hardening-immutable"></a>

## 13.1 Hardening and Immutable Infrastructure

Hardening reduces the attack surface of systems by removing what is not needed and configuring what remains securely. Immutable infrastructure keeps systems in their hardened state by replacing them rather than changing them in place. <a href="#fig-13-1">Figure 13.1</a> shows immutable infrastructure from hardened base to deployment.



<a id="fig-13-1"></a>

![Immutable infrastructure from hardened base to deployment](../../assets/diagrams/rendered/ch13-immutable-pipeline.png)

*Figure 13.1: Immutable infrastructure from hardened base to deployment*



<a id="sec_13_1_1"></a>

### 13.1.1 Secure Baselines

**Definition.** A secure baseline is a documented, testable configuration standard for a class of system, such as an operating system, database, network device or container image.

**Purpose.** It makes hardening consistent and verifiable across the estate.

**What it includes.** Baselines derived from public benchmarks, such as <span data-source="cis-benchmarks">CIS Benchmarks</span> at the level chosen for each environment (<a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>). Removal of unnecessary services, packages, accounts and network listeners. Secure settings for authentication, logging, file permissions and cryptography. Deviations recorded with owners and justification. Machine-readable checks for each baseline item. Versioning aligned with benchmark updates.

**Why it is needed.** Default configurations favour compatibility over security. Without baselines, each administrator hardens differently, and attackers find the weakest system.

Baselines must be tested against real workloads before enforcement. A setting that disables an old protocol may break an application that still uses it. Applying baselines first in audit mode, measuring compliance and breakage, and then enforcing them avoids outages that would discredit the programme.

<a id="sec_13_1_2"></a>

### 13.1.2 Golden Images

**Definition.** Golden images are pre-built, hardened machine or container images from which workloads are created.

**Purpose.** They ensure that every new workload starts from a known secure state.

**What it includes.** Images built automatically from code, with the baseline applied and verified. Minimal contents: only the packages needed. Security agents and configuration included. Vulnerability scanning before publication. Signing and provenance records (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). A regular rebuild cadence, such as weekly, to include patches. Deprecation of old images and tracking of workloads still using them.

**Why it is needed.** Building each server or container from scratch, or from an image of unknown origin, reintroduces vulnerabilities and misconfigurations. A small set of maintained golden images concentrates hardening effort where it is reused.

The number of images matters. An estate with dozens of base images, each maintained by a different team, cannot keep all of them current. Consolidating to a few base images per operating system and runtime, owned by the platform team, makes regular rebuilds feasible and lets vulnerability fixes reach every workload quickly.

<a id="sec_13_1_3"></a>

### 13.1.3 Immutable Infrastructure

**Definition.** Immutable infrastructure replaces servers and containers with new instances built from updated images instead of modifying running instances.

**Purpose.** It removes configuration drift, simplifies patching and limits attacker persistence.

**What it includes.** Deployment of new instances from new images for every change, including patches. No interactive administrative access to production instances in normal operation. Short instance lifetimes, so that any compromise is removed at the next replacement. Configuration delivered at start-up from code. Rollback by redeploying the previous image. Exceptions for stateful systems, which need careful design.

**Why it is needed.** Long-lived servers accumulate manual changes, unrecorded fixes and attacker footholds. Replacing instances regularly resets them to a known state and makes patching a routine deployment rather than a risky operation.

Immutability also changes incident response. Instead of cleaning a compromised server, responders preserve evidence, replace the instance and investigate the image and the access path. The question shifts from “is this server clean?” to “how did the attacker get in, and is the source fixed?”, which is the right question.

<a id="sec_13_1_4"></a>

### 13.1.4 Vulnerability and Patch Management

**Definition.** Vulnerability and patch management identifies vulnerabilities in systems and software, prioritizes them by risk and remediates them within defined times.

**Purpose.** It closes known weaknesses before attackers exploit them.

**What it includes.** Continuous scanning of hosts, images, containers and cloud services. Prioritization using severity, known exploitation, such as the CISA Known Exploited Vulnerabilities catalogue, exploitability scores and asset criticality. Remediation service levels by priority. Patching through image rebuilds and redeployment for immutable workloads. Compensating controls when patches are unavailable. Metrics: time to remediate by priority and exposure of crown jewels.

**Why it is needed.** Exploitation of known vulnerabilities remains one of the most common initial access vectors. Attackers exploit some vulnerabilities within days of disclosure.

Prioritization is the core skill. Severity scores alone produce more critical findings than any team can fix. Combining them with evidence of exploitation in the wild, exposure to the internet and the value of the asset focuses effort on the small fraction of vulnerabilities that drive real risk, as the attack-path approach of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> suggests.

<a id="sec_13_1_5"></a>

### 13.1.5 Host Protection and Integrity

**Definition.** Host protection detects and blocks malicious activity on servers; integrity controls verify that system components have not been tampered with.

**Purpose.** It catches attacks that hardening and patching did not prevent.

**What it includes.** Endpoint detection and response on servers, tuned for server workloads. Application allow-listing on high-value servers with stable software. File integrity monitoring for critical system files and configurations. Secure boot and measured boot with trusted platform modules where supported. Kernel hardening and exploit mitigations. Integration with security operations.

**Why it is needed.** Hardened, patched systems can still be compromised through stolen credentials or unknown vulnerabilities. Host protection detects post-exploitation activity such as credential dumping, persistence and lateral movement.

Allow-listing suits servers better than user devices. A database server or a store back-office server runs a known, stable set of software; allowing only that set stops most malware outright. The effort that makes allow-listing hard on laptops is much smaller on single-purpose servers.

<a id="sec_13_1_6"></a>

### 13.1.6 Preparing for Waves of Patches

**Definition.** Preparation for patch waves is the ability to install many urgent updates in a short time, without treating each one as a project.

**Purpose.** It keeps the estate protected when flaws are found faster than change boards meet.

**What it includes.** Fewer systems reachable from the internet. Automatic updates as the default, in short stages: a small group first, then the rest within hours if health checks pass, with a tested way back. Updates without a restart where the platform offers them. An emergency change that is approved in advance for named classes of system. Capacity to restart a whole fleet in one night, in groups, so that services stay available. Replacement of systems that no longer receive updates. Isolation for systems that must wait, such as operational technology (<a href="ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a>).

When not everything can be patched at once, the order matters.

<a id="tbl-13-1"></a>



Table 13.1: Order of patching when not everything can be patched at once

| Order | Systems | Reason |
|:---|:---|:---|
| First | Everything reachable from the internet | Anyone can attack it |
| Second | Security and identity systems | They protect all the others |
| Third | Shared hosts that run code from several teams or customers | One local flaw opens every workload on the host |
| Then | The remaining estate, by business value | The normal process is enough |



The first two rows follow the NCSC’s advice; the others are this handbook’s. Within each row, flaws that are already being exploited come first (<a href="#sec_13_1_4">Section 13.1.4</a>).

**Why it is needed.** Old code is being searched again with new tools. In 2026, one research team used AI agents to examine parts of the Linux kernel. Its 59 reports covered flaws that were 8.1 years old on average, and one had been there for at least 21 years. The United Kingdom’s National Cyber Security Centre (NCSC) warned in May 2026 of a wave of patches. In December it advised organizations to patch their internet-facing systems within hours.

A flaw that needs local access is often ranked low. On a container host, the kernel is shared, so the same flaw can turn one exploited web application into control of the whole host. Workloads that run untrusted code therefore belong in stronger isolation (<a href="#sec_13_3_5">Section 13.3.5</a>). Without live patching, an installed kernel update protects nobody until the host has restarted. The report should show what is active in memory, meaning the running version and any live patches, not only the package that is installed.

**Example.** The reference retailer reduced its server base images from 17 to 4 and its container base images from 41 to 6, all owned by the platform team and rebuilt weekly. Cloud workloads were redeployed from new images at least every 14 days. Vulnerabilities listed as known exploited were remediated within 7 days on internet-facing systems and 14 days elsewhere. Median remediation time for critical vulnerabilities on internet-facing systems fell from 41 days to 6. These targets were set for normal operation; for a patch wave, the pre-approved emergency change aims at hours for internet-facing systems.

> [!WARNING]
>
> ### Common Pitfall
>
> Too many base images. Every team builds its own images from different sources, and nobody can rebuild them all when a critical vulnerability appears. Consolidate to a few owned base images, rebuild them on a schedule and track which workloads use outdated ones.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a class of servers receives patches.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In-place patching | Stateful or legacy servers that cannot be rebuilt easily | Familiar; drift and inconsistent state accumulate |
> | Rebuild and redeploy from updated images | Stateless and cloud workloads | Consistent and auditable; requires automation and deployment discipline |
> | Managed service where the provider patches | Commodity components such as databases and queues | Least effort; less control over timing and configuration |

<a id="sec-container-kubernetes"></a>

## 13.2 Container and Kubernetes Security Architecture

Containers and Kubernetes have become the standard runtime for many applications. They bring strong tools for consistency and isolation, but default configurations are permissive, and the orchestrator itself is a powerful control plane. <span data-source="nist-sp-800-190">NIST SP 800-190</span>, *Application Container Security Guide*, organizes the risks into images, registries, orchestrators, containers and host operating systems; this section follows the same layers. <a href="#fig-13-2">Figure 13.2</a> shows layers of Kubernetes security.



<a id="fig-13-2"></a>

![Layers of Kubernetes security](../../assets/diagrams/rendered/ch13-kubernetes-layers.png)

*Figure 13.2: Layers of Kubernetes security*



<a id="sec_13_2_1"></a>

### 13.2.1 Image and Registry Security

**Definition.** Image and registry security ensures that only trusted, minimal and vulnerability-managed images are stored and deployed.

**Purpose.** It prevents vulnerable or malicious images from reaching production.

**What it includes.** Minimal base images, such as distroless or slim images, from the golden image programme. Scanning at build and continuously in the registry. Signing of images by the build pipeline and verification at deployment. Private registries with access control, replication and immutable tags. Policies that block images from untrusted registries. Software bills of materials for each image (as [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch14-sbom-vex-and-transparency.md#sec-generating-sboms) describes).

**Why it is needed.** Public images often contain outdated packages, unnecessary tools and sometimes malware. An image that includes a shell and package manager also gives an attacker who breaks in everything needed to continue.

Minimal images reduce both vulnerabilities and attacker options. An image with only the application and its runtime libraries has fewer packages to patch and no shell for an attacker to use. The difficulty of debugging such images is addressed by ephemeral debug containers attached when needed, not by shipping debug tools in production images.

<a id="sec_13_2_2"></a>

### 13.2.2 Cluster Control Plane Security

**Definition.** Cluster control plane security protects the Kubernetes API server, the cluster data store and the controllers that manage cluster state.

**Purpose.** It prevents attackers from taking over the cluster and every workload in it.

**What it includes.** API server access restricted to private networks or authorized ranges. Authentication through the organization’s identity provider with short-lived credentials. Role-based access control with least privilege and no broad cluster-administrator bindings for people. Audit logging of API activity to the security operations platform. Encryption of secrets in the data store using an external key management service. Managed control planes where possible, shifting responsibility to the provider. Hardening guidance such as the CIS Kubernetes Benchmark and the NSA and CISA <span data-source="nsa-cisa-kubernetes-hardening-guide">Kubernetes Hardening Guide</span>.

**Why it is needed.** The Kubernetes API can create privileged workloads, read secrets and change network policies. An exposed or weakly protected API server is equivalent to administrator access to every node.

Kubernetes role-based access control is easy to make too broad. Permissions to create pods, for example, effectively grant access to any secret or service account in the namespace, because a pod can mount them. Reviewing roles for such indirect privileges, and limiting who can create workloads directly rather than through pipelines, closes paths that a simple permission list hides.

<a id="sec_13_2_3"></a>

### 13.2.3 Workload Policies and Admission Control

**Definition.** Workload policies define what containers may do; admission control enforces those policies when workloads are created or changed.

**Purpose.** It prevents insecure workloads from being deployed, regardless of who submits them.

**What it includes.** The Kubernetes Pod Security Standards — Privileged, Baseline and Restricted — enforced by the built-in Pod Security Admission controller, with Restricted as the default for application namespaces. Requirements such as running as non-root, read-only root file systems, dropped capabilities, the runtime default seccomp profile and no host namespaces or host paths. Policy engines for additional rules, such as required labels, approved registries and verified signatures, as labelled examples. Resource limits. Exceptions per namespace with owners.

The three Pod Security Standards differ in what they allow and where they fit, as the table summarizes.

<a id="tbl-13-2"></a>



Table 13.2: The three Kubernetes Pod Security Standards

| Profile | What it allows | Use for |
|:---|:---|:---|
| Privileged | Everything, including host namespaces and paths | Only system components that need it, as named exceptions |
| Baseline | Most workloads, while blocking known privilege escalations | Workloads that cannot yet meet Restricted |
| Restricted | Non-root, dropped capabilities, runtime default seccomp, no host access | Default for application namespaces |



**Why it is needed.** Default Kubernetes allows privileged containers, host mounts and root users. One such container is often enough to escape to the node and from there to the cluster. Admission control makes the secure configuration mandatory.

The same policies should run in pipelines and at admission. If pipeline checks warn while admission blocks, teams discover violations only when deploying to production, often under time pressure. Running identical policy versions in both places, as the worked example in <a href="#sec-platform-worked-example">Section 13.6</a> shows, moves the discovery to development.

<a id="sec_13_2_4"></a>

### 13.2.4 Network Policies and Multi-Tenancy in Clusters

**Definition.** Network policies control traffic between pods and namespaces; cluster multi-tenancy is the sharing of a cluster by several teams or applications with isolation between them.

**Purpose.** They contain compromise within a namespace and keep tenants apart.

**What it includes.** Default-deny network policies in every namespace, with explicit allow rules. Service mesh authorization for identity-based control (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Namespaces per team or application with resource quotas. Separate clusters for workloads of different sensitivity, such as card-data scope. Node pools dedicated to sensitive workloads. Restrictions on cluster-wide resources that tenants could misuse.

**Why it is needed.** By default, every pod can reach every other pod. A compromised pod in a low-value namespace can then attack databases and services of other teams. Network policies and isolation choices limit that.

Namespaces are a soft boundary. They separate names, quotas and policies, but workloads still share nodes and the kernel. For workloads whose compromise would be serious, such as payment components, separate node pools or separate clusters provide stronger isolation, at higher cost. The choice is a tenant isolation decision, discussed further in <a href="#sec-serverless-tenant-isolation">Section 13.3</a>.

<a id="sec_13_2_5"></a>

### 13.2.5 Node Security and Runtime Detection

**Definition.** Node security hardens the hosts that run containers; runtime detection monitors container and node behaviour for signs of compromise.

**Purpose.** They protect the layer beneath containers and detect attacks that bypass preventive controls.

**What it includes.** Minimal, container-optimized operating systems with immutable root file systems. Nodes replaced regularly from updated images. No direct SSH access to nodes in normal operation. Kernel hardening and security modules. Runtime detection using kernel-level telemetry to identify unexpected processes, file access, network connections and privilege escalation in containers. Integration with security operations and automated response, such as isolating a pod.

**Why it is needed.** Container escapes, while rarer than misconfigurations, do occur. Nodes that are long-lived and accessible by SSH give attackers persistence. Runtime detection catches behaviour such as a shell spawned in a web container, which should never happen in normal operation.

Container workloads are well suited to behavioural detection. A container runs one application with a predictable set of processes and connections; deviations are easier to spot than on a general-purpose server. Profiles learned from normal behaviour, combined with rules for known attack techniques, give high-quality alerts with relatively few false positives.

**Example.** The reference retailer ran its container platform on a managed Kubernetes service with private API endpoints, identity provider authentication and no standing cluster-administrator bindings for people. All application namespaces enforced the Restricted Pod Security Standard; admission also required signed images from the internal registry. Default-deny network policies applied in every namespace, and runtime detection ran on all nodes. Payment-related workloads ran in a separate cluster in a dedicated account.

> [!WARNING]
>
> ### Common Pitfall
>
> Overlooking indirect privileges in Kubernetes. A role that can create pods looks harmless, but lets its holder mount any secret or service account in the namespace. Review roles for such paths, and let pipelines rather than people create workloads in production.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the isolation for a sensitive containerized workload.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Namespace in a shared cluster | Moderate sensitivity; strong admission and network policies | Efficient; shares nodes and control plane with others |
> | Dedicated node pool in a shared cluster | Higher sensitivity; shared operations acceptable | Separate kernels; shared control plane remains |
> | Dedicated cluster in a dedicated account | Regulated scope such as card data; crown jewels | Strongest isolation and smaller scope; more clusters to operate |

<a id="sec-serverless-tenant-isolation"></a>

## 13.3 Serverless, Managed Services and Tenant Isolation

Serverless functions and managed services shift much of the platform’s security to the provider, but they create new concerns: fine-grained permissions per function, event sources as inputs, and the isolation of tenants in services shared by many customers. Multi-tenant software built by the organization itself raises the same isolation questions from the other side. <a href="#fig-13-3">Figure 13.3</a> shows tenant isolation models.



<a id="fig-13-3"></a>

![Tenant isolation models](../../assets/diagrams/rendered/ch13-tenant-isolation.png)

*Figure 13.3: Tenant isolation models*



<a id="sec_13_3_1"></a>

### 13.3.1 Serverless Security Model

**Definition.** The serverless security model describes the security responsibilities and risks of functions and event-driven services, where the provider manages servers, operating systems and runtimes.

**Purpose.** It focuses the organization’s effort on the controls that remain its own.

**What it includes.** Provider responsibility for host patching, runtime isolation and scaling. Customer responsibility for code, dependencies, function permissions, event source configuration, secrets and data. Short execution lifetimes that limit persistence. Large numbers of small functions, each with its own identity and permissions. Logging and tracing across asynchronous chains. Limits and quotas to prevent runaway costs from abuse.

**Why it is needed.** Serverless removes many traditional controls, such as host hardening, and makes others more important, such as least privilege and input validation. Teams that assume the provider handles security leave functions over-privileged and inputs unchecked.

Denial of wallet is a serverless-specific risk. An attacker who can trigger functions at scale, or cause them to loop, can generate large bills without taking the service down. Concurrency limits, budgets with alerts and protection of public triggers are part of serverless security design.

<a id="sec_13_3_2"></a>

### 13.3.2 Function Permissions and Event Inputs

**Definition.** Function permissions are the identities and rights each function holds; event inputs are the data delivered to functions by triggers such as HTTP requests, queues, storage events and streams.

**Purpose.** Least privilege per function and validation of every input limit the impact of a compromised or abused function.

**What it includes.** One identity per function, with permissions for only the resources it uses (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>). No shared roles across functions. Treatment of all event data as untrusted input, including data from internal queues and storage, since attackers may control what is written there. Validation and schema checks for events. Protection of triggers: authentication for HTTP endpoints, resource policies for queues and storage. Dependencies managed and scanned like any other software.

**Why it is needed.** A function with broad permissions turns an injection vulnerability into a data breach. Event injection, in which malicious content in a file name, message or record is processed unsafely, is a common serverless weakness because developers assume internal events are trustworthy.

Fine-grained permissions are easier to achieve with serverless than with traditional applications, because each function does one thing. The challenge is maintaining them as functions multiply. Generating permissions from infrastructure-as-code definitions and checking them in pipelines keeps least privilege from eroding.

<a id="sec_13_3_3"></a>

### 13.3.3 Managed Service Security

**Definition.** Managed service security configures and uses provider-operated services — databases, queues, caches, storage, analytics — securely.

**Purpose.** It ensures that the security benefits of managed services are not undone by customer configuration.

**What it includes.** Private endpoints rather than public access (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Identity-based authentication to the service rather than static passwords where supported (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Encryption at rest with appropriate key control (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>). Logging of data access for sensitive services. Backup, retention and deletion configuration. Network and resource policies restricting access to the organization’s identities. Baselines for each managed service type enforced by posture management.

**Why it is needed.** Managed services remove patching and infrastructure work, but their configuration options include public access, weak authentication and missing logs. Many cloud data exposures involved managed databases or storage configured for convenience.

Managed services should be offered through the platform where possible. A platform module that creates a managed database with private endpoints, identity authentication, encryption, backups and logging gives every team a secure instance by default, as the checkout platform’s database capability in the *Solutions Architecture Handbook* illustrates.

<a id="sec_13_3_4"></a>

### 13.3.4 Tenant Isolation Models

**Definition.** Tenant isolation models define how a multi-tenant system separates the data and processing of its tenants: in separate infrastructure (silo), in shared infrastructure with logical separation (pool), or in combinations (bridge).

**Purpose.** They match isolation strength to the consequences of cross-tenant exposure.

**What it includes.** Silo: separate accounts, clusters or databases per tenant, offering strong isolation at higher cost. Pool: shared infrastructure with tenant identifiers enforced in every query and request, efficient but dependent on correct enforcement. Bridge: shared compute with separate data stores, or shared infrastructure with dedicated resources for premium or regulated tenants. Tenant context carried in tokens and enforced by policy (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Per-tenant encryption keys. Noisy-neighbour protection with quotas.

**Why it is needed.** Cross-tenant data exposure is among the most damaging failures for any service provider, internal or external. The *Solutions Architecture Handbook* introduces isolation models for shared platforms; the security question is how much assurance each model gives and how it fails.

Pool models fail through code. A single query that forgets the tenant filter, a cache keyed without tenant, or a background job that processes all tenants’ data together can expose data across tenants. Defence in depth for pool models includes enforcement in the data layer, such as row-level security, per-tenant keys and automated cross-tenant tests, not only checks in application code.

<a id="sec_13_3_5"></a>

### 13.3.5 Sandboxing and Isolation Technologies

**Definition.** Sandboxing and isolation technologies run untrusted or semi-trusted code with strong boundaries, using micro-virtual machines, user-space kernels, WebAssembly runtimes or hardware isolation.

**Purpose.** They allow the organization to run code it does not fully trust with limited risk to the host and other workloads.

**What it includes.** Micro-virtual machines that give each workload its own lightweight kernel. User-space kernels that intercept system calls. WebAssembly runtimes with capability-based access to the host. Separate node pools for untrusted workloads. Use cases: running customer-supplied code or plug-ins, processing untrusted files, executing code generated by AI agents (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>), and multi-tenant serverless platforms.

The levels of isolation differ in what an escape requires. The table runs from the weakest to the strongest boundary.

<a id="tbl-13-3"></a>



Table 13.3: Market examples of sandboxing and isolation levels (December 2026)

| Level | Examples | What an attacker must break |
|:---|:---|:---|
| Process on a shared host | Containers with <span data-product="docker">Docker</span>, <span data-product="podman">Podman</span> or <span data-product="containerd">containerd</span> | The shared kernel |
| User-space kernel | <span data-product="gvisor">gVisor</span> | The interception layer, then the kernel |
| WebAssembly runtime | <span data-product="wasmedge">WasmEdge</span>, <span data-product="wasmtime">Wasmtime</span> | The runtime and the capabilities it grants |
| Micro-virtual machine | <span data-product="cloud-hypervisor">Cloud Hypervisor</span>, <span data-product="firecracker">Firecracker</span>, <span data-product="kata-containers">Kata Containers</span> | The minimal hypervisor |
| Full virtual machine or separate host | Hypervisors of the cloud platforms; dedicated hosts | The hypervisor or the physical separation |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The higher rows cost more start-up time and memory, and they remove more of the shared attack surface. Containers are adequate for trusted code from the organization’s own pipeline. A user-space kernel such as gVisor narrows the kernel interface with little change to the workload. WebAssembly runtimes grant only the capabilities that are passed in, which suits plug-ins and small functions. Micro-virtual machines give each workload its own kernel and start in a fraction of a second; they underlie many serverless platforms and sandboxes for AI agents. Code from customers, untrusted files and code written by AI agents belong at least at the micro-virtual machine level.

**Why it is needed.** Containers share the host kernel; a kernel vulnerability can let one container affect others. Running untrusted code in ordinary containers alongside sensitive workloads risks escape. Stronger sandboxes reduce that risk.

Code generated by AI agents is a growing reason to sandbox. When an agent writes and runs code to answer a question, that code is effectively untrusted: it may be influenced by prompt injection. Running it in an isolated sandbox with no network access and no credentials, as <a href="ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">Chapter 20</a> discusses, contains the consequences.

**Example.** The reference retailer’s integration team used serverless functions for supplier file processing, each with its own identity and permissions generated from code, and with schema validation of every incoming file. Supplier files were opened in a sandboxed processing service with no network access. The loyalty platform, which served nine partners, used a pool model with tenant identifiers enforced by row-level security in the database and per-partner encryption keys; automated tests attempted cross-tenant reads on every release.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting internal events. Functions validate HTTP requests but process queue messages, file names and database records without checks, assuming internal sources are safe. Treat every event as untrusted input, validate it against a schema and give each function only the permissions it needs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the tenant isolation model for a multi-tenant service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Silo | Regulated or high-value tenants; contractual isolation | Strong isolation and simple reasoning; highest cost and operational effort |
> | Pool with data-layer enforcement | Many tenants with similar needs | Efficient; correctness of enforcement is critical and must be tested |
> | Bridge | Mixed tenant tiers | Balanced; more complex architecture and operations |

<a id="sec-confidential-computing"></a>

## 13.4 Confidential Computing

Encryption protects data at rest and in transit, but data must normally be decrypted to be processed, and at that moment it is visible to the operating system, the hypervisor and anyone who controls them. Confidential computing protects data in use by processing it inside hardware-based trusted execution environments. <a href="#fig-13-4">Figure 13.4</a> shows attestation before key release in confidential computing.



<a id="fig-13-4"></a>

![Attestation before key release in confidential computing](../../assets/diagrams/rendered/ch13-attestation.png)

*Figure 13.4: Attestation before key release in confidential computing*



<a id="sec_13_4_1"></a>

### 13.4.1 Trusted Execution Environments

**Definition.** A trusted execution environment (TEE) is a hardware-protected area of a processor in which code and data are isolated from the rest of the system, including privileged software and the platform operator.

**Purpose.** It protects data and code while they are being processed.

**What it includes.** Process-level enclaves that protect part of an application. Virtual-machine-level TEEs, or confidential virtual machines, that protect a whole virtual machine from the hypervisor and host. Memory encryption with keys held in the processor. Implementations by several processor vendors, as labelled examples. Confidential containers that run container workloads in confidential virtual machines. The Confidential Computing Consortium, a Linux Foundation project, which promotes common definitions and open-source tooling.

The two kinds of trusted execution environment differ in what they protect and in what they ask of applications, as the table compares.

<a id="tbl-13-4"></a>



Table 13.4: Kinds of trusted execution environment compared

| Kind | Protects | Application changes | Typical use |
|:---|:---|:---|:---|
| Process-level enclave | Part of an application | Usually needed | Key management and signing services |
| Confidential virtual machine | A whole virtual machine, from the hypervisor and host | Usually none | Lifting sensitive workloads into public cloud |



**Why it is needed.** In cloud and shared environments, the organization does not control the hypervisor or the host. TEEs reduce the trust it must place in the platform operator and its staff, which matters for sovereignty, regulated data and multi-party processing.

TEEs reduce but do not eliminate trust. The organization must still trust the processor vendor, the TEE’s implementation and the attestation service. Side-channel attacks against some TEE implementations have been published. Confidential computing is a strong additional layer, not a reason to remove other controls.

<a id="sec_13_4_2"></a>

### 13.4.2 Attestation

**Definition.** Attestation in confidential computing is the process by which a TEE proves to a remote party that it is genuine and is running specific, measured code.

**Purpose.** It lets a relying party release secrets or data only to verified workloads.

**What it includes.** Measurements of the code and configuration loaded into the TEE. Signed evidence produced by the hardware. Verification by an attestation service against expected values and policies. Release of keys from a key management service only after successful attestation. Integration with workload identity (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>), so that a workload’s identity can depend on its attested state. Management of expected measurements as part of software release.

**Why it is needed.** Without attestation, a TEE is a black box that could be running anything. Attestation is what turns hardware isolation into a verifiable guarantee that the right code, and only that code, sees the data.

Attestation couples security to release management. Every new version of the workload changes its measurements, so expected values must be updated with each release, through the same pipeline that builds and signs the workload. Organizations that treat measurements as a manual afterthought soon find attestation failing or, worse, disabled.

<a id="sec_13_4_3"></a>

### 13.4.3 Use Cases

**Definition.** Confidential computing use cases are the scenarios where protecting data in use justifies its cost and complexity.

**Purpose.** Identifying them prevents both under-use for sensitive cases and over-use where it adds little.

**What it includes.** Processing of highly sensitive data in public cloud under sovereignty or regulatory constraints. Key management and signing services that must protect keys even from administrators. Multi-party analytics, in which several organizations combine data without revealing it to each other. Protection of AI models and inference data (<a href="ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">Chapter 20</a>). Protection of data in edge locations with weak physical security. Clean rooms for data collaboration with partners.

**Why it is needed.** Confidential computing has performance, cost and operational overheads. Applying it everywhere is rarely justified; applying it to the specific workloads where operator access is the main remaining risk is.

Retail offers concrete examples. Joint analysis of loyalty data with a partner, without either party seeing the other’s customer records, is a multi-party computation problem that TEEs can solve. Processing in stores, where servers are physically accessible, benefits from protection against someone with physical access to the machine.

<a id="sec_13_4_4"></a>

### 13.4.4 Integration with Keys and Identity

**Definition.** Integration with keys and identity connects confidential workloads to key management and workload identity systems, so that secrets are released only to attested workloads.

**Purpose.** It completes the chain of protection from key to processing.

**What it includes.** Key release policies in the key management service that require valid attestation evidence. Workload identities issued only after attestation. Encryption of data with keys that only attested workloads can obtain. Separation of duties between those who manage keys, those who manage the platform and those who deploy workloads. Audit of every key release.

**Why it is needed.** A TEE that receives its keys through an unprotected channel, or that holds a static secret, gives little protection. The value comes from binding key access to attested state.

This integration is where confidential computing meets the sovereignty discussion of <a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>. If keys are held by the organization and released only to attested workloads in a TEE, the provider can neither read data at rest nor inspect it in use, which goes further than customer-managed keys alone.

<a id="sec_13_4_5"></a>

### 13.4.5 Adoption Considerations

**Definition.** Adoption considerations are the practical factors that determine whether and how to introduce confidential computing.

**Purpose.** They help organizations adopt it where it fits and avoid disappointing projects.

**What it includes.** Availability of confidential instance types in required regions and services. Performance overhead for memory-intensive workloads. Compatibility of applications, especially for process-level enclaves that require code changes. Operational maturity of attestation and key release. Debugging and observability limits inside TEEs. Vendor and hardware diversity. Cost compared with alternatives such as dedicated hardware or on-premises processing.

**Why it is needed.** Confidential computing is maturing quickly but is not yet universal. Early decisions about which workloads and which form to use determine whether it delivers protection or becomes shelfware.

Confidential virtual machines and containers are usually the easiest starting point because they require few or no application changes. Process-level enclaves give stronger minimization of trusted code but require redesign. Most organizations start with confidential virtual machines for a specific sensitive workload and expand once attestation and key release are proven.

**Example.** The reference retailer evaluated confidential computing for two cases. A joint analysis of loyalty data with a grocery partner ran in a confidential virtual machine clean room, with each party’s data encrypted under keys released only to the attested analysis workload and only aggregated results leaving the environment. For the tokenization interface, the retailer kept dedicated hardware security modules, judging confidential computing not yet necessary given the provider’s controls and the scope reduction already achieved.

> [!WARNING]
>
> ### Common Pitfall
>
> Confidential computing without attestation. Workloads run in confidential virtual machines, but keys and data are delivered without verifying what is running, so the protection is unproven. Release keys only after attestation, and manage expected measurements in the release pipeline.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to protect highly sensitive data during processing in cloud.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Standard instances with strong access controls | Provider controls and contracts are sufficient | Simplest and cheapest; operator access remains possible in principle |
> | Confidential virtual machines with attestation | Sovereignty or regulatory need to limit operator access | Strong protection with few code changes; overhead and operational maturity needed |
> | Process-level enclaves | Small trusted code base; key or signing services | Minimal trusted code; significant redesign effort |

<a id="sec-devices-media-physical"></a>

## 13.5 End-User Devices, Media and Physical Security

Security architecture extends to the laptops, phones, handhelds and back-office PCs that people use, the AI agents that run on them, the media that store data, and the buildings where systems and people work. These are where attackers often start, where data is lost most mundanely and where physical access can undo logical controls.

<a id="sec_13_5_1"></a>

### 13.5.1 Endpoint Management and Protection

**Definition.** Endpoint management configures, updates and controls user devices; endpoint protection detects and blocks threats on them.

**Purpose.** They keep devices in a secure, known state and catch attacks that target users.

**What it includes.** Unified endpoint management for laptops, desktops, phones and shared devices. Configuration baselines, operating system and application updates with defined service levels. Full-disk encryption with recovery keys escrowed. Endpoint detection and response. Removal of local administrator rights (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Application control for high-risk roles. Browser hardening and management of extensions. Compliance signals feeding device posture for access decisions (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>).

Application control matters more since 2024, because a common lure, known as ClickFix, asks the user to paste a command into the Run dialog or a terminal to “fix” a fake error or prove they are human. The user runs the attacker’s code with their own rights, and no file is downloaded. Defences are policies that block script interpreters and the Run dialog for users who do not need them, command-line logging, and awareness that no genuine page ever asks for a pasted command.

**Why it is needed.** User devices are exposed to phishing, malicious websites and theft. Unmanaged or outdated devices are the easiest entry point for attackers and the hardest to investigate after an incident.

Browser extensions are an underestimated risk. Extensions can read every page a user visits, including sessions to internal and cloud applications, and malicious or compromised extensions have stolen credentials and tokens at scale. Managing which extensions are allowed is part of endpoint security architecture.

<a id="sec_13_5_2"></a>

### 13.5.2 Mobile, Shared and Personal Devices

**Definition.** Mobile, shared and personal devices are phones, tablets, handhelds and kiosks used by employees, including devices owned by employees.

**Purpose.** Their security design balances protection of organizational data with usability and privacy.

**What it includes.** Corporate-owned devices fully managed. Personal devices with work profiles or application-level management that separate organizational data without managing the whole device. Shared devices in stores and warehouses in kiosk or shared-device modes, with per-user sign-in (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Remote wipe of organizational data. Mobile threat defence. Conditional access that requires compliant devices for sensitive applications.

**Why it is needed.** Frontline staff often use shared devices, and office staff often use personal phones for work email and collaboration. Each needs a model that protects data without overreaching into personal use or slowing frontline work.

Privacy limits shape personal-device management. Employees and works councils rightly object to full management of personal phones. Application-level protection — containers for work data, data loss prevention between work and personal apps, selective wipe — achieves most of the protection without touching personal data.

<a id="sec_13_5_3"></a>

### 13.5.3 Removable Media and Data Transfer

**Definition.** Removable media controls govern the use of USB storage, external drives and similar devices for data transfer.

**Purpose.** They prevent data loss and malware introduction through physical media.

**What it includes.** Blocking of removable storage by default, with exceptions for approved, encrypted devices and roles. Scanning of media where use is allowed. Logging of file transfers. Alternatives for legitimate transfer needs, such as managed file transfer services. Specific rules for operational technology and payment environments, where removable media are a known malware vector. Handling of media received from third parties.

**Why it is needed.** Removable media remain a channel for both data theft and malware, especially in environments with limited network connectivity such as stores and industrial sites.

Blocking without alternatives fails. If store staff need to load price files or promotional content from a USB stick, blocking media without providing a managed channel produces exceptions or workarounds. Designing the alternative first makes the restriction stick.

<a id="sec_13_5_4"></a>

### 13.5.4 Media Sanitization and Disposal

**Definition.** Media sanitization renders data on storage media unrecoverable before reuse or disposal; NIST SP 800-88, *Guidelines for Media Sanitization*, defines the methods Clear, Purge and Destroy.

**Purpose.** It prevents data recovery from discarded or reused devices.

**What it includes.** Sanitization methods matched to media type and data sensitivity: Clear with standard overwrite for low sensitivity, Purge with cryptographic erase or vendor sanitize commands for higher sensitivity, Destroy by shredding or disintegration where required. Cryptographic erase as an efficient method for encrypted devices. Verification and certificates of sanitization. Chain of custody for devices leaving the organization. Contracts with disposal providers. Coverage of all media: laptops, phones, servers, storage arrays, printers, point-of-sale devices and handhelds.

**Why it is needed.** Devices sold, recycled or returned at the end of leases have repeatedly been found to contain recoverable organizational data. Sanitization is a simple control that is often overlooked in lifecycle processes.

Full-disk encryption makes sanitization easier and safer. When every device is encrypted from first use, destroying the key renders the data unreadable, and a lost device in transit to disposal exposes nothing. That is why encryption at enrolment is as much a disposal control as a theft control.

<a id="sec_13_5_5"></a>

### 13.5.5 Physical Security

**Definition.** Physical security protects premises, equipment and people from unauthorized physical access, damage and interference.

**Purpose.** It prevents physical access from undermining logical controls.

**What it includes.** <span data-source="iso-iec-27002">ISO/IEC 27002:2022</span>’s physical controls, including physical perimeters, entry controls, securing offices and facilities, physical security monitoring, protection against environmental threats, clear desk and screen, equipment siting, storage media handling, supporting utilities, cabling security and secure disposal. Data centre and colocation controls. Store-specific measures: locked network cabinets, protection of back-office servers, tamper inspection of payment terminals as required by <span data-source="pci-dss-4-0-1">PCI DSS</span>, and camera coverage of sensitive areas. Visitor and contractor management. Integration of physical access logs with security monitoring.

**Why it is needed.** An attacker with physical access to a network cabinet, an unattended back-office PC or a payment terminal can bypass many logical controls. Stores and warehouses, open to the public and staffed by many people, are particularly exposed.

Physical and logical security should be designed together. Network access control (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>) limits what a device plugged into a store network can reach; tamper-evident seals and inspections detect modified payment terminals; disk encryption protects a stolen back-office PC. Each physical risk should be mapped to the combination of physical and logical controls that addresses it.

<a id="sec_13_5_6"></a>

### 13.5.6 AI Agents on Employee Devices

**Definition.** AI agents on employee devices are programs that read files, run commands or operate applications with the rights of the signed-in user.

**Purpose.** Clear rules let staff use such agents without giving them everything that the user can reach.

**What it includes.** An inventory of installed agents, drawn from endpoint management. Approved products with central settings that the user cannot loosen. Access to named folders, enforced by an operating system sandbox and not only by a setting of the agent. Network access limited to approved destinations. No access to key stores, browser sessions or developer credentials. Confirmation for what leaves the sandbox, deletes data or sends messages; routine commands inside it run without a prompt (<a href="ch20-security-architecture-for-ai-systems.md#sec_20_3_4">Section 20.3.4</a>). Extensions only from an approved catalogue (<a href="ch20-security-architecture-for-ai-systems.md#sec_20_3_7">Section 20.3.7</a>). Agent logs in the endpoint telemetry.

The kinds of agent differ in reach, and so do the rules.

<a id="tbl-13-5"></a>



Table 13.5: Kinds of AI agent on employee devices and the rule for each

| Kind | What it reaches | Rule |
|:---|:---|:---|
| Assistant that receives chosen files (not yet an agent) | What the user hands over | Approved provider terms |
| Desktop or command-line agent | Folders, commands and the user’s sessions | Named folders, a sandbox and managed settings |
| Browser agent | Every site where the user is signed in | A separate profile without sensitive sites (<a href="ch20-security-architecture-for-ai-systems.md#sec_20_3_6">Section 20.3.6</a>) |
| Personal agent that is always on | Mail, chat and files, with instructions arriving by message | Not on company devices or accounts |



**Why it is needed.** An agent with the user’s rights needs no exploit to do harm. It is enough that a document tells it what to do. Malware can also use an agent that is already installed: in a case of August 2025, a manipulated software package instructed the AI tools on developers’ machines to look for sensitive files; the attackers were after access tokens, SSH keys and other secrets.

Personal agents that are always on deserve a decision of their own. They keep credentials for many services, install extensions and accept orders from a chat. OWASP cites a scan of February 2026 that found more than 135,000 instances of one such agent exposed to the internet. A ban alone moves them to private devices that are signed in to company mail. The ban therefore needs conditional access (<a href="#sec_13_5_2">Section 13.5.2</a>), consent rules for connected applications, and an approved tool for the same work.

**Example.** The reference retailer managed about 2,600 laptops, 2,900 shared handhelds and 900 back-office PCs through unified endpoint management, with full-disk encryption at enrolment and endpoint detection on all laptops and PCs. Removable storage was blocked on back-office PCs; price and promotion files were delivered through a managed transfer service. Devices leaving service were sanitized by cryptographic erase with certificates from the disposal provider, and store managers inspected payment terminals for tampering each week, with results recorded in the store application.

> [!WARNING]
>
> ### Common Pitfall
>
> Forgetting disposal. Devices are encrypted and managed throughout their life, then handed to a recycler without sanitization records, sometimes with old unencrypted disks inside. Include sanitization with verification and chain of custody in every device lifecycle, including servers, printers and point-of-sale equipment.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how employees use personal phones for work.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Not allowed; corporate devices only | Highly sensitive roles; regulated data | Strong control; cost of devices and inconvenience |
> | Application-level protection on personal devices | Office staff using mail and collaboration | Good protection of work data; limited device-level control |
> | Full management of personal devices | Rarely; with explicit consent | Strong control; privacy objections and low acceptance |

*Developed as a case:* [AI agents on employee laptops](https://cesarcastrocuba.github.io/docforge-security-architecture/site/agents-on-laptops/index.html).

<a id="sec-platform-worked-example"></a>

## 13.6 Worked Example — A Hardened Runtime for the Checkout Platform

**Context and constraints.** The reference retailer’s checkout platform served four stream-aligned teams — Checkout, Order, Payments and Inventory — on a shared production runtime with namespace isolation, a separate non-production runtime and a dedicated account for the Payments card-data scope. It carried online ordering, with a four-hour tolerance, and peaks of up to 800 orders a minute. An assessment found 41 different base images, 312 critical vulnerabilities in running images, about a third of pods running as root, no network policies in two namespaces, nodes that had run for up to five months, and SSH access to nodes for the platform team. The platform team wanted to harden the runtime within one quarter without slowing the four teams’ weekly releases.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-13-6"></a>



Table 13.6: Options considered for hardening the checkout platform runtime

| Option | Description | Main drawback |
|:---|:---|:---|
| Harden by guidance | Publish hardening guidance and ask teams to adopt it | Uneven adoption; no enforcement |
| Enforce everything at once | Turn on Restricted pod security, signed-image admission and default-deny policies in one change | High risk of breaking releases and peak-day fixes |
| Staged enforcement with shared policies | Same policies in pipelines and admission, audit mode first, enforcement namespace by namespace, golden images and node replacement | Takes the full quarter; requires coordination with every team |



**Outcome.** The platform team chose staged enforcement. It published six base images, rebuilt weekly, and migrated services to them through dependency updates. It enabled the Restricted Pod Security Standard and signed-image admission in audit mode, published reports per namespace, and then enforced them namespace by namespace as teams fixed violations. Default-deny network policies were introduced with allow rules generated from observed traffic. Nodes moved to a container-optimized operating system replaced every 14 days, SSH was removed, and break-glass node access went through the privileged access path. Secrets moved from Kubernetes secrets to the secrets manager through a storage driver, and runtime detection was deployed on all nodes. <a href="#fig-13-5">Figure 13.5</a> shows the hardened runtime for the checkout platform.



<a id="fig-13-5"></a>

![The hardened runtime for the checkout platform](../../assets/diagrams/rendered/ch13-checkout-runtime.png)

*Figure 13.5: The hardened runtime for the checkout platform*



**Costs and measures.** The programme took one quarter and about 160 days of effort from the platform team and the four service teams. Critical vulnerabilities in running images fell from 312 to 9, all with exceptions and dates. All application pods ran as non-root with read-only root file systems; three platform components, including the observability agent, held documented exceptions. Every namespace enforced default-deny network policies. Mean node age stayed under 14 days. Weekly release frequency did not change, and the next <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment of the Payments cluster found no runtime findings.

**Failure scenario.** On a peak trading day, the Checkout team tried to deploy an urgent fix for a basket calculation error. The fix had been built with a debugging base image that ran as root, and the pipeline’s policy check, still in warning mode for that repository, let it pass. Admission in production, now enforcing, rejected it. The team lost about 40 minutes rebuilding the image while customers saw incorrect basket totals. The platform team switched every pipeline policy check to blocking mode with the same policy version as admission, so violations failed at build time, and added a documented fast path for emergency fixes that still met the policies.

> [!NOTE]
>
> ### Review Checklist — Platform and Workload Security
>
> - □ Workloads are built from a few owned, hardened, minimal images rebuilt on a schedule.
> - □ Stateless workloads are replaced rather than patched in place, and exploited vulnerabilities have short service levels.
> - □ Kubernetes control planes are private, identity-integrated and audited, with no standing broad bindings for people.
> - □ Restricted pod security, signed-image admission and default-deny network policies are enforced, with identical policies in pipelines.
> - □ Tenant isolation models are chosen by consequence and verified with cross-tenant tests.
> - □ Confidential computing, where used, releases keys only after attestation.
> - □ Devices are managed and encrypted from enrolment, removable media are controlled, and disposal includes verified sanitization.
> - □ Emergency patching is approved in advance, starts with internet-facing systems, and is confirmed by the running version or the active live patch.
> - □ AI agents on devices are inventoried, limited to named folders and centrally configured.

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- Hardening reduces the attack surface; immutable infrastructure keeps systems hardened by replacing them rather than changing them in place.
- Containers and Kubernetes bring strong tools for consistency and isolation, but their defaults are permissive and need deliberate policy.
- Serverless functions and managed services shift platform security to the provider but add per-function permissions, event inputs and tenant isolation concerns.
- Confidential computing protects data while it is processed, at the cost of attestation and platform constraints.
- End-user devices, media and buildings are part of the security architecture, with choices such as how personal phones are used for work.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  What are the trade-offs between patching in place, rebuilding from updated images and using a managed service where the provider patches (<a href="#sec-hardening-immutable">Section 13.1</a>)?
2.  When does a sensitive containerized workload need a dedicated node pool or a dedicated cluster rather than a namespace (<a href="#sec-container-kubernetes">Section 13.2</a>)?
3.  How do silo, pool and bridge models differ for tenant isolation in a multi-tenant service (<a href="#sec-serverless-tenant-isolation">Section 13.3</a>)?
4.  When are confidential virtual machines with attestation worth adopting for sensitive data in the cloud (<a href="#sec-confidential-computing">Section 13.4</a>)?
5.  In the hardened checkout runtime, why was an urgent fix rejected only at admission, and how did the team align pipeline checks with admission (<a href="#sec-platform-worked-example">Section 13.6</a>)?

<a id="sec_13_8"></a>

## 13.8 Further Reading

<!-- library:further-reading ch13 -->

- Center for Internet Security. *CIS Benchmarks*. Consulted December 2026.
- NIST SP 800-190. *Application Container Security Guide*. National Institute of Standards and Technology, 2017.
- Lukša, M. and Conner, K. *Kubernetes in Action*, 2nd edition. Manning, 2026.
- Burns, B. and Tracey, C. *Managing Kubernetes: Operating Kubernetes Clusters in the Real World*. O’Reilly, 2018.
- National Security Agency and Cybersecurity and Infrastructure Security Agency. *Kubernetes Hardening Guide*, version 1.2. 2022.
- National Institute of Standards and Technology. *Guidelines for Media Sanitization*. NIST Special Publication 800-88 Revision 2, 2025.
- ISO/IEC 27002:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Controls*.
- Fournier, C. and Nowland, I. *Platform Engineering: A Guide for Technical, Product, and People Leaders*. O’Reilly Media, 2024.
- Whitehouse, O. “Preparing for a ‘Vulnerability Patch Wave’”. National Cyber Security Centre UK, 1 May 2026.
- Haigh, P. “A Major Step Change in AI’s Offensive Cyber Capability Demands a Response”. National Cyber Security Centre UK, 1 December 2026.
- Microsoft. “Lessons from 59 Linux Kernel Bug Reports”. Microsoft Security Blog, 11 November 2026.
- Meyer, D. “When Malware Borrows Your AI Coding Agent to Find Your Secrets”. Checkmarx Zero, 29 October 2026.

<!-- /library -->

---

← [12. Cloud Security Architecture](ch12-cloud-security-architecture.md) · [Contents](../../README.md) · [14. Data Security Architecture](ch14-data-security-architecture.md) →
