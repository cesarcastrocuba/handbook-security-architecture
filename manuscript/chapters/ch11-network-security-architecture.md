← [10. Zero Trust Architecture in Depth](ch10-zero-trust-architecture.md) · [Contents](../../README.md) · [12. Cloud Security Architecture](ch12-cloud-security-architecture.md) →

<a id="sec-network-security-architecture"></a>

# 11. Network Security Architecture

Zero trust moved the main access decision from the network to identity, but it did not make networks irrelevant. Networks still decide what can reach what, how far an intruder can move, how much of the estate falls under a regulation, whether an internet-facing service survives a flood of traffic and whether stolen data can leave. Attackers still scan, pivot and exfiltrate through networks, and ransomware still spreads fastest across flat ones. Network security architecture is therefore one of the independent layers that defence in depth needs (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>), designed to complement identity rather than compete with it. This chapter covers segmentation and microsegmentation, secure connectivity between sites, clouds and services, edge protection against application attacks and denial of service, the security of DNS, email and domains, and control and inspection of egress traffic. The *Solutions Architecture Handbook* covers network and connectivity decisions for one solution in [Section 12.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_2); Chapter 10 of this book covers zero trust network access and secure access service edge. This chapter provides the network layer underneath both.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Ransomware or an intruder could reach most systems from any compromised device.
> - The scope of a regulation such as <span data-source="pci-dss-4-0-1">PCI DSS</span> covers far more of the network than necessary.
> - Internet-facing services have suffered application attacks or denial of service.
> - The organization’s domains are spoofed in phishing emails, or forgotten DNS records point to nothing.
> - Servers can reach any internet destination, and nobody would notice data leaving.

> [!TIP]
>
> ### Key Takeaway
>
> Segment by risk and function so that compromise is contained and regulated scope is small, authenticate and encrypt connectivity everywhere, protect the edge with layered application and volumetric defences, secure DNS, email and domains as identity assets of the organization, and allow outbound traffic only to what each workload needs.

<a id="sec-segmentation"></a>

## 11.1 Segmentation and Microsegmentation

Segmentation divides a network into zones with controlled communication between them. It limits the spread of compromise, reduces the scope of regulations and makes traffic patterns visible. Microsegmentation applies the same idea at the level of individual workloads. <a href="#fig-11-1">Figure 11.1</a> shows the zone model.



<a id="fig-11-1"></a>

![The zone model](../../assets/diagrams/rendered/ch11-zone-model.png)

*Figure 11.1: The zone model*



<a id="sec_11_1_1"></a>

### 11.1.1 Zones by Risk and Function

**Definition.** A security zone is a group of systems with similar risk, function and trust requirements, separated from other zones by enforcement points that allow only defined communication.

**Purpose.** Zones contain compromise and give each group of systems the controls it needs.

**What it includes.** Typical zones: internet-facing services, internal applications, data stores, management and control planes, user devices, operational technology, payment systems and third-party connections. Zones for each environment: production, test and development. Enforcement points at zone boundaries: firewalls, cloud security groups, network policies and gateways. A zone model documented in the architecture repository, with the allowed flows between zones.

**Why it is needed.** In a flat network, a single compromised laptop can reach domain controllers, databases and backup servers. Zones force attackers to cross boundaries where they can be stopped or detected.

The management zone is the most important and the most often neglected. Administrative interfaces of servers, network devices, hypervisors and storage should be reachable only from privileged access paths (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). When they sit in the same zone as user devices, every phishing victim is one step from the control plane.

<a id="sec_11_1_2"></a>

### 11.1.2 Designing Allowed Flows

**Definition.** Allowed flows are the explicit communications permitted between zones, specified by source, destination, protocol, port and, increasingly, identity.

**Purpose.** They implement least privilege at the network layer.

**What it includes.** Flow requirements captured during design, from the application’s architecture. Default deny between zones. Rules expressed as intent where tools allow it, such as “order service may call payment service on HTTPS”, rather than as address ranges. Rule owners and expiry dates for temporary flows. Periodic review and removal of unused rules, informed by flow logs. Change control that requires a design reference for new rules.

Allowed flows are enforced by firewalls of different kinds, often several on one path. The table groups them by where they stand.

<a id="tbl-11-1"></a>



Table 11.1: Market examples of firewalls (December 2026)

| Kind | Examples | What it inspects |
|:---|:---|:---|
| Next-generation firewall, appliance or virtual | <span data-product="check-point-quantum">Check Point Network Security</span>, <span data-product="cisco-secure-firewall">Cisco Secure Firewall</span>, <span data-product="fortinet-fortigate">Fortinet FortiGate</span>, <span data-product="juniper-srx">Juniper SRX</span>, <span data-product="palo-alto-networks-ngfw">Palo Alto Networks</span> | Applications, users and threats at zone boundaries |
| Native to a cloud platform | <span data-product="aws-network-firewall">AWS Network Firewall</span>, <span data-product="azure-firewall">Azure Firewall</span>, <span data-product="google-cloud-ngfw">Google Cloud Next Generation Firewall</span> | Traffic between networks of that cloud |
| Inside clusters and hosts | Kubernetes network policies with <span data-product="calico">Calico</span> or <span data-product="cilium">Cilium</span>; host firewalls such as <span data-product="nftables">nftables</span> | Flows between workloads (<a href="#sec_11_1_3">Section 11.1.3</a>) |
| Open source for sites | <span data-product="opnsense">OPNsense</span>, <span data-product="pfsense-ce">pfSense Community Edition</span> | Small sites and laboratories |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Next-generation firewalls recognize applications and users, not only addresses and ports, and they add intrusion prevention; they suit zone boundaries in data centres and sites. Cloud-native firewalls are managed services that scale with the cloud network, with fewer features and no hardware to run. Network policies and host firewalls enforce flows between individual workloads, which a boundary firewall cannot see. Open-source firewalls are practical for small sites and test environments. A design usually needs two of these layers: one at the boundary of each zone and one between workloads. The allowed-flow matrix is written once, and each layer enforces its part of it.

**Why it is needed.** Rule sets grow by accretion: every project adds rules, few are removed, and after a few years nobody knows which ones are needed. Overly broad rules, such as “any to any” between zones, silently undo segmentation.

Flow logs make rule review evidence-based. Comparing configured rules with observed traffic over a period shows rules never used, which can be removed, and traffic that matches only broad rules, which can be narrowed. The reference retailer used this analysis to reduce broad store-network rules from 46 to 9, as <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a> reported.

<a id="sec_11_1_3"></a>

### 11.1.3 Microsegmentation

**Definition.** Microsegmentation enforces communication policy between individual workloads, rather than between network zones, using host-based agents, hypervisor controls, cloud security groups or container network policies.

**Purpose.** It contains lateral movement within a zone and protects high-value workloads individually.

**What it includes.** Policies based on workload labels or identity rather than IP addresses. Enforcement at the host, the hypervisor, the cloud network or the container network. Discovery of actual flows to build policies. Gradual enforcement: monitor, alert, then block. Integration with workload identity (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>) so that policies follow workloads as they move.

**Why it is needed.** Zone segmentation leaves many systems in each zone able to reach each other. Attackers who compromise one internal server can often reach dozens more in the same zone. Microsegmentation removes that freedom.

Microsegmentation is most valuable around crown jewels and least valuable where it creates large policy-management effort for little risk reduction. Starting with the crown jewels identified in Chapter 4 — the identity systems, backup servers, payment components and customer data stores — gives most of the benefit with a manageable number of policies.

<a id="sec_11_1_4"></a>

### 11.1.4 Segmentation for Scope Reduction

**Definition.** Segmentation for scope reduction isolates systems subject to a regulation or contract from other systems, so that the obligation applies to as few systems as possible.

**Purpose.** It reduces compliance cost and concentrates the strictest controls where they are needed.

**What it includes.** Identification of the regulated environment, such as the cardholder data environment under <span data-source="pci-dss-4-0-1">PCI DSS</span>. Segmentation that prevents other systems from communicating with it except through controlled, documented connections. Classification of connected systems, which may themselves fall into scope. Validation of segmentation by penetration testing; PCI DSS version 4.0.1 requires segmentation controls to be tested at least annually, and every six months for service providers. Documentation of data flows and network diagrams as evidence.

**Why it is needed.** Without segmentation, every system that can communicate with the regulated environment is in scope. Good segmentation, combined with designs such as tokenization, can reduce scope from the whole estate to a small enclave.

Scope reduction is a design objective, not a documentation exercise. A diagram that shows segmentation does not reduce scope unless the segmentation is enforced and tested. Assessors increasingly ask for evidence of testing, and the worked example in <a href="#sec-network-worked-example">Section 11.6</a> shows how a gap can surface in practice.

<a id="sec_11_1_5"></a>

### 11.1.5 Segmenting Sites and Edge Locations

**Definition.** Site segmentation applies zone models to stores, warehouses, branches and other edge locations, where networks host very different devices side by side.

**Purpose.** It prevents compromise of one device class from reaching others at the same site or the central estate.

**What it includes.** Separate segments for payment terminals, point-of-sale and back-office systems, staff devices, guest Wi-Fi, building systems such as cameras and heating, and operational technology. Enforcement at the site gateway, such as the enclave gateway of <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>. Network access control that assigns devices to segments based on authenticated identity rather than physical port. Standard site templates deployed and verified automatically. Restricted connectivity from sites to the centre.

**Why it is needed.** Edge sites are where the network is least controlled and devices are most varied: contractors install equipment, devices are plugged into any free port, and local staff have little security expertise. A standard, enforced template is the only way to keep hundreds of sites consistent.

Network access control is what keeps site segmentation intact over time. Without it, a contractor installing a new device plugs it into whatever port is free, and it lands in whichever segment that port belongs to. With port authentication based on device certificates or profiling, the device lands in the segment its identity allows, or in a quarantine segment if it has none.

**Example.** The reference retailer defined a zone model with nine zones for its data centres and clouds and a standard site template with seven segments for stores and distribution centres. Microsegmentation was applied first to the 19 crown jewels identified in <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>. In the central estate, flow-log analysis removed about 2,800 of 7,400 firewall rules as unused over a year, and 340 broad rules were narrowed to specific services.

> [!WARNING]
>
> ### Common Pitfall
>
> Segmentation on paper. Diagrams show separate zones, but broad rules, management interfaces reachable from user networks or a forgotten “any to any” rule connect them. Validate segmentation with flow logs and penetration tests, and treat every broad rule as a finding with an owner.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the segmentation granularity for a zone of internal servers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Zone boundaries only | Low-value systems; limited tooling | Simple; free lateral movement inside the zone |
> | Microsegmentation for crown jewels | Mixed-value zones | Strong protection where it matters; manageable policy count |
> | Microsegmentation for every workload | Mature automation; high-threat environment | Maximum containment; significant policy management effort |

<a id="sec-secure-connectivity"></a>

## 11.2 Secure Connectivity and Service Mesh

Connectivity links sites, data centres, clouds, partners and services. Every link is a path an attacker might use and a channel whose confidentiality and integrity must be protected. Secure connectivity authenticates and encrypts these links and limits what flows across them. <a href="#fig-11-2">Figure 11.2</a> shows site, cloud and partner connectivity.



<a id="fig-11-2"></a>

![Site, cloud and partner connectivity](../../assets/diagrams/rendered/ch11-connectivity.png)

*Figure 11.2: Site, cloud and partner connectivity*



<a id="sec_11_2_1"></a>

### 11.2.1 Site and Cloud Connectivity

**Definition.** Site and cloud connectivity is the set of links between the organization’s locations, data centres and cloud environments, including wide area networks, private links, internet-based tunnels and software-defined networks.

**Purpose.** It provides reliable, protected paths for traffic between locations.

**What it includes.** Private circuits and cloud interconnects. Internet-based encrypted tunnels using IPsec or TLS. Software-defined wide area networks that select paths dynamically. Transit hubs that connect clouds and sites with central policy. Encryption of all links, including private circuits, since providers’ networks are not the organization’s. Redundancy matching the tolerance of the services that depend on each link.

**Why it is needed.** Connectivity designs often treat private circuits as trusted and leave them unencrypted, or connect every cloud account to every site, creating paths an attacker can use to move from a compromised cloud workload to store systems.

Hub-and-spoke topologies with central inspection simplify policy but concentrate risk and latency. Distributed designs, such as secure access service edge for sites (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>), move enforcement closer to users and workloads. The choice depends on traffic patterns: if most traffic goes to cloud and software as a service, backhauling it through a central hub adds cost and delay for little security gain.

<a id="sec_11_2_2"></a>

### 11.2.2 Encryption in Transit Everywhere

**Definition.** Encryption in transit everywhere protects all network traffic with authenticated encryption, including internal traffic between services and within data centres.

**Purpose.** It removes the assumption that internal networks are safe from eavesdropping and tampering.

**What it includes.** TLS 1.2 or 1.3 for all application traffic, preferring TLS 1.3. Mutual TLS between services (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Encryption of database, message broker and storage protocols. Encryption of management protocols. Certificate automation to make encryption sustainable (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Exceptions for legacy protocols documented and compensated. Cryptographic configuration standards maintained centrally (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>).

**Why it is needed.** Attackers inside a network can capture credentials and data from unencrypted internal traffic. Regulations increasingly expect encryption of personal and payment data in transit regardless of network.

Encryption everywhere changes monitoring. Network intrusion detection that relied on inspecting cleartext internal traffic loses visibility. The architecture must decide where to regain it — at endpoints, at service mesh proxies, or through logs from the services themselves — rather than leave internal traffic unencrypted to keep old tools working.

<a id="sec_11_2_3"></a>

### 11.2.3 Service Mesh Security

**Definition.** A service mesh is an infrastructure layer that manages service-to-service communication, providing identity, encryption, authorization and observability through proxies or kernel-level components.

**Purpose.** It gives every service mutual authentication and policy enforcement without changes to application code.

**What it includes.** Workload identities and automatic mutual TLS. Authorization policies keyed on workload identity (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Traffic management and resilience features such as retries and circuit breaking. Telemetry of service-to-service calls. Deployment models: sidecar proxies per workload, or sidecarless designs with node-level proxies. Egress gateways for controlled outbound traffic.

**Why it is needed.** Implementing mutual TLS and authorization in every service is error-prone and slow. A mesh provides them consistently, so that identity-based segmentation applies to every call.

A mesh is a critical system. Its control plane issues identities and distributes policies; its proxies sit in every request path. Compromise or misconfiguration affects every service, as the certificate renewal failure in <a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a> showed. Meshes need the same resilience, change control and monitoring as other control planes.

<a id="sec_11_2_4"></a>

### 11.2.4 Partner and Third-Party Connections

**Definition.** Partner connections are network links between the organization and external parties, such as payment providers, carriers, suppliers and managed service providers.

**Purpose.** They enable integration while limiting what partners can reach.

**What it includes.** Preference for application-level integration through APIs over network-level links. Where network links are required: dedicated connection zones, strict allowed flows, encryption and monitoring. No routing between partner networks and internal networks beyond the necessary services. Contracts specifying the partner’s security obligations for the connection. Periodic review and removal of unused connections.

**Why it is needed.** Network links to partners extend the organization’s network to the partner’s security. Several major breaches entered through a supplier’s network connection that reached far more than the systems the supplier needed.

The trend is from network trust to application trust. A partner that needs to send orders should call an API with its own credentials (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>), not join a VPN that reaches the order database. Converting legacy network links to API integrations removes both attack paths and the complexity of maintaining partner routing.

<a id="sec_11_2_5"></a>

### 11.2.5 Remote Administration Paths

**Definition.** Remote administration paths are the network routes used by administrators and support staff to manage systems remotely.

**Purpose.** They allow management while preventing administrative protocols from being exposed widely.

**What it includes.** Administrative protocols such as SSH and remote desktop reachable only from privileged access gateways or bastions. No administrative interfaces exposed to the internet. Cloud management through provider consoles and APIs with conditional access rather than network exposure. Session recording on administrative paths (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Out-of-band management networks for infrastructure, separately secured.

**Why it is needed.** Exposed remote desktop and administrative interfaces are among the most common initial access vectors for ransomware. Restricting them to controlled paths removes a large share of opportunistic attacks.

External attack surface monitoring catches exposures that slip through. Continuous scanning of the organization’s internet-facing addresses for administrative ports, management interfaces and unexpected services finds misconfigurations within hours, before attackers who scan the whole internet do.

**Example.** The reference retailer encrypted all wide area links, including private circuits, and moved its cloud connectivity to a transit hub where each cloud account could reach only the sites and services it needed. A service mesh provided mutual TLS and identity-based authorization for 230 services on the container platform. Of 17 network-level partner connections, 11 were replaced by API integrations within two years; the remaining six moved into dedicated connection zones with monitored, specific flows.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting private circuits. Links rented from carriers are left unencrypted because they are “private”, although traffic crosses provider infrastructure the organization does not control. Encrypt every link, private or public, and authenticate both ends.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a partner integrates with internal systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | API integration with partner credentials | Partner can call APIs; modern integration | Narrow access and clear attribution; requires API work on both sides |
> | Dedicated network connection zone | Legacy protocols; high volumes | Works with old systems; network trust to manage and monitor |
> | Site-to-site VPN into internal networks | Never as a default | Fast to set up; partner compromise reaches internal networks |

<a id="sec-edge-protection"></a>

## 11.3 Edge Protection: WAF, WAAP and DDoS

Internet-facing applications and APIs are attacked constantly, by automated scanners, by bots and by denial-of-service attacks. Edge protection filters malicious traffic before it reaches applications and absorbs volumes no application could handle. It complements, but never replaces, secure application design (<a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>). <a href="#fig-11-3">Figure 11.3</a> shows layers of edge protection in front of the origin.



<a id="fig-11-3"></a>

![Layers of edge protection in front of the origin](../../assets/diagrams/rendered/ch11-edge-protection.png)

*Figure 11.3: Layers of edge protection in front of the origin*



<a id="sec_11_3_1"></a>

### 11.3.1 Web Application Firewalls

**Definition.** A web application firewall (WAF) inspects HTTP traffic and blocks requests that match attack patterns or violate policies, protecting web applications and APIs from common attacks.

**Purpose.** It provides a layer of protection against known attack techniques and a place for fast virtual patches.

**What it includes.** Rule sets for common attacks such as injection and cross-site scripting, for example the <span data-source="owasp-core-rule-set">OWASP Core Rule Set</span> as a vendor-neutral reference. Positive security models that allow only expected requests, often generated from API specifications. Virtual patching: temporary rules that block exploitation of a known vulnerability until the application is fixed. Deployment in front of applications, at a content delivery network, a cloud load balancer or an API gateway. Tuning to reduce false positives, and logging for detection.

WAFs are offered in four forms. The form decides where the WAF sees traffic and who operates it, more than the rule set does.

<a id="tbl-11-2"></a>



Table 11.2: Market examples of web application firewalls (December 2026)

| Form | Examples | Fits when |
|:---|:---|:---|
| At a content delivery network | <span data-product="akamai-app-api-protector">Akamai App and API Protector</span>, <span data-product="cloudflare-waf">Cloudflare WAF</span>, <span data-product="fastly-next-gen-waf">Fastly Next-Gen WAF</span> | Public sites with global traffic and denial-of-service exposure |
| Native to a cloud platform | <span data-product="aws-waf">AWS WAF</span>, <span data-product="azure-web-application-firewall">Azure Web Application Firewall</span>, <span data-product="google-cloud-armor">Google Cloud Armor</span> | Applications behind that cloud’s load balancers |
| Appliance or software | <span data-product="f5-big-ip-advanced-waf">F5 BIG-IP Advanced WAF</span>, <span data-product="fortinet-fortiweb">Fortinet FortiWeb</span>, <span data-product="imperva-waf">Imperva Web Application Firewall</span> | On premises, or one policy across clouds |
| Open source | <span data-product="coraza">Coraza</span>, <span data-product="modsecurity">ModSecurity</span>, each with the <span data-source="owasp-core-rule-set">OWASP Core Rule Set</span> | Own operation, full control of rules |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

A WAF at a content delivery network stops attacks far from the origin and absorbs volume, but it sees only traffic that passes through that network. A WAF native to a cloud platform is configured with the same tools as the rest of that cloud, and it ends at the cloud’s boundary. Appliances and software WAFs can follow an application anywhere, at the price of operating them. Open-source engines with the OWASP Core Rule Set give full control and transparency of rules, and they need a team that tunes them. Many retailers combine two forms: a network edge for public sites and a cloud WAF or gateway policy for internal and partner APIs. What matters most in each form is the same: rules in version control (<a href="#sec_11_3_5">Section 11.3.5</a>), a tuning process and logs that reach detection.

**Why it is needed.** Applications have vulnerabilities, and fixing them takes time. A WAF reduces exposure to widely exploited techniques and buys time when a new vulnerability is disclosed.

A WAF is not a substitute for secure code. Rule sets block known patterns but miss business logic flaws, authorization errors and novel attacks. Treating the WAF as the main application security control leads to complacency; treating it as one layer among several, with fast virtual patching as its strongest use, keeps it in proportion.

<a id="sec_11_3_2"></a>

### 11.3.2 Web Application and API Protection

**Definition.** Web application and API protection (WAAP) combines WAF, bot management, API protection and denial-of-service mitigation in an integrated edge service.

**Purpose.** It protects modern applications and APIs against the full range of edge threats with one policy and one view.

**What it includes.** WAF capabilities. Bot management, as <a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a> describes for customer journeys. API discovery, which finds APIs actually exposed, including undocumented ones. API schema enforcement against published specifications. Behavioural detection of API abuse, such as enumeration of object identifiers. Rate limiting per client, token and endpoint. Integration with API gateways and identity.

**Why it is needed.** APIs now carry most application traffic and are a frequent source of data exposure. Traditional WAFs, built for web pages, see API traffic as opaque. WAAP adds API awareness and bot defence at the same edge.

API discovery often surprises organizations. Comparing the APIs the edge actually sees with the APIs in the catalogue reveals shadow APIs — old versions, test endpoints, internal APIs exposed by mistake — that have never been reviewed. Each should be either catalogued and protected or removed.

<a id="sec_11_3_3"></a>

### 11.3.3 Distributed Denial of Service

**Definition.** A distributed denial-of-service (DDoS) attack overwhelms a service with traffic or requests from many sources so that legitimate users cannot reach it.

**Purpose.** DDoS protection keeps services available under attack.

**What it includes.** Volumetric attacks that saturate network links, protocol attacks that exhaust state in network devices, and application-layer attacks that exhaust application resources with seemingly valid requests. Mitigation through anycast networks and scrubbing services with capacity far beyond any single organization’s links. Content delivery networks that absorb traffic for cacheable content. Application-layer defences: rate limiting, challenges, caching and graceful degradation. Always-on versus on-demand mitigation. Runbooks and contacts with providers.

The three kinds of attack exhaust different resources and need different defences, as the table summarizes.

<a id="tbl-11-3"></a>



Table 11.3: Kinds of DDoS attack and the main defence for each

| Attack | Resource exhausted | Main defence |
|:---|:---|:---|
| Volumetric | Network link capacity | Anycast networks and scrubbing services with far greater capacity |
| Protocol | State in network devices | Scrubbing and edge filtering |
| Application layer | Application resources, through seemingly valid requests | Rate limiting, challenges, caching, graceful degradation |



**Why it is needed.** DDoS attacks are cheap to launch and increasingly large. For a retailer, an attack during a major sale can cost more than many breaches. Only providers with large distributed capacity can absorb the biggest attacks.

Application-layer attacks are the hardest to mitigate because each request looks legitimate. Designing applications to degrade gracefully — serving cached pages, queueing checkouts, shedding non-essential features — keeps the core service available when filtering cannot separate attack from real traffic. This connects edge protection to the resilience architecture of <a href="ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">Chapter 21</a>.

<a id="sec_11_3_4"></a>

### 11.3.4 Origin Protection

**Definition.** Origin protection ensures that applications can be reached only through the edge protection layer, not directly.

**Purpose.** It prevents attackers from bypassing the WAF, bot management and DDoS mitigation.

**What it includes.** Restricting origin access to the edge provider’s addresses or, better, authenticating the edge to the origin with mutual TLS or signed headers. Hiding origin addresses, including in DNS history and certificates. Private connectivity between edge and origin where available. Monitoring for direct access attempts. Applying the same protection to every hostname and API endpoint, including forgotten ones.

**Why it is needed.** Attackers who find an application’s origin address can attack it directly, bypassing all edge controls. Origin addresses leak through DNS history, certificate logs, email headers and misconfigured subdomains.

Authentication between edge and origin is stronger than address filtering. Edge providers’ address ranges are shared by many customers, so an attacker who uses the same provider could reach the origin through its addresses. Mutual TLS or signed requests ensure that only the organization’s own edge configuration can reach the origin.

<a id="sec_11_3_5"></a>

### 11.3.5 Edge Configuration as Code

**Definition.** Edge configuration as code manages WAF rules, bot policies, rate limits and DDoS settings through version-controlled definitions deployed by pipelines.

**Purpose.** It makes edge protection consistent, reviewable and fast to change.

**What it includes.** Edge policies in repositories with review and approval. Automated tests, such as replaying known attacks and legitimate traffic samples. Staged deployment, starting in monitoring mode. Rollback. Templates for new applications that include standard edge protection by default. Emergency change procedures for virtual patches.

**Why it is needed.** Manually configured edge policies drift between applications, and changes during an attack or a zero-day vulnerability are rushed and error-prone. Configuration as code makes both routine and emergency changes safer.

Emergency changes are where configuration as code proves its value. When a widely exploited vulnerability is announced, the organization can write a virtual patch, test it against recorded traffic and deploy it to every application in minutes, with a record of what changed. Doing the same by hand across dozens of applications takes days and introduces mistakes.

**Example.** The reference retailer placed all customer-facing web applications and APIs behind a WAAP service with always-on DDoS mitigation, origin authentication by mutual TLS and edge policies managed as code. API discovery found 63 exposed endpoints not in the API catalogue; 41 were retired and 22 catalogued and brought under schema enforcement. During the following peak season, an application-layer attack of about 1.2 million requests a minute against product search was absorbed, with checkout unaffected.

> [!WARNING]
>
> ### Common Pitfall
>
> Reachable origins. Applications sit behind the edge service, but their origin addresses are discoverable and accept traffic from anywhere, so attackers bypass every edge control. Authenticate the edge to the origin and block all other access.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the DDoS mitigation model for a customer-facing service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Always-on edge mitigation | Revenue-critical services; frequent attacks | Immediate protection; continuous cost and traffic through the provider |
> | On-demand scrubbing | Lower-risk services; rare attacks | Lower cost; minutes of disruption while diversion starts |
> | Own capacity only | Internal or low-exposure services | No provider dependency; cannot absorb large attacks |

<a id="sec-dns-email-domain"></a>

## 11.4 DNS, Email and Domain Security

Domains, DNS and email are part of the organization’s identity on the internet. Attackers spoof them to phish customers and employees, hijack them to redirect traffic, and abuse them to hide command and control. Securing them protects the organization’s reputation and its users. <a href="#fig-11-4">Figure 11.4</a> shows email authentication with SPF, DKIM and DMARC.



<a id="fig-11-4"></a>

![Email authentication with SPF, DKIM and DMARC](../../assets/diagrams/rendered/ch11-email-auth.png)

*Figure 11.4: Email authentication with SPF, DKIM and DMARC*



<a id="sec_11_4_1"></a>

### 11.4.1 Domain Portfolio and Registrar Security

**Definition.** Domain portfolio security manages the organization’s registered domains and protects them against loss, hijacking and abuse.

**Purpose.** It ensures that the organization keeps control of the names customers and partners trust.

**What it includes.** An inventory of all registered domains, including those from acquisitions and marketing campaigns. Consolidation with a small number of registrars offering strong account protection. Registrar and registry locks for critical domains. Phishing-resistant authentication and limited access to registrar accounts. Renewal automation and monitoring. Monitoring for look-alike domains registered by others, and takedown processes.

**Why it is needed.** Losing control of a primary domain, through hijacking or expiry, can redirect customers, email and APIs to an attacker. Look-alike domains are a staple of phishing.

Acquisitions and marketing are the main sources of forgotten domains. Campaign sites, regional brands and acquired companies bring domains that nobody manages after the project ends. Each one is a potential phishing platform if it expires and is re-registered by an attacker, or a takeover target if its DNS still points to decommissioned services.

<a id="sec_11_4_2"></a>

### 11.4.2 DNS Architecture and DNSSEC

**Definition.** DNS architecture defines how the organization’s names are published and resolved; DNSSEC adds cryptographic signatures that let resolvers verify DNS answers.

**Purpose.** It keeps name resolution available and trustworthy.

**What it includes.** Authoritative DNS hosted with redundant providers. Separation of public and internal zones. DNS records managed as code with review. DNSSEC signing of public zones where the registry and providers support it, with key management and rollover procedures. Validating internal resolvers. Removal of records for decommissioned services to prevent subdomain takeover, in which an attacker claims the cloud resource a dangling record still points to.

**Why it is needed.** DNS outages take down everything; DNS manipulation redirects users silently. Dangling records are a common, easily exploited weakness that lets attackers host content on the organization’s own subdomains.

Subdomain takeover deserves particular attention in cloud estates. When a team deletes a cloud resource but leaves a DNS record pointing to it, an attacker may be able to create a resource with the same name and serve content under the organization’s domain, with valid certificates. Automated checks that compare DNS records with existing resources catch these before attackers do.

<a id="sec_11_4_3"></a>

### 11.4.3 Email Authentication: SPF, DKIM and DMARC

**Definition.** Email authentication uses Sender Policy Framework (SPF, RFC 7208), DomainKeys Identified Mail (DKIM, RFC 6376) and Domain-based Message Authentication, Reporting and Conformance (DMARC, <span data-source="rfc-9989">RFC 9989</span>, which replaced RFC 7489 in May 2026) to let receivers verify that email claiming to come from a domain is authorized by its owner.

**Purpose.** It prevents attackers from sending email that appears to come from the organization’s domains.

**What it includes.** SPF records listing authorized sending sources. DKIM signatures applied by every sending service, including marketing and transactional email providers. DMARC policies telling receivers what to do with messages that fail, progressing from monitoring (`p=none`) to quarantine and reject. Aggregate reports for visibility of all sources sending as the domain. Policies for non-sending domains that reject all mail. Requirements from large mailbox providers, which since 2024 expect bulk senders to authenticate with SPF, DKIM and DMARC.

The three mechanisms check different things and only work together, as the table shows.

<a id="tbl-11-4"></a>



Table 11.4: SPF, DKIM and DMARC compared

| Mechanism | What it proves | Published as | Weakness alone |
|:---|:---|:---|:---|
| SPF | The sending server is authorized for the envelope domain | DNS record listing sources | Breaks on forwarding; does not cover the visible From address |
| DKIM | The message was signed by the domain and not altered | DNS public key, signature in the header | Says nothing about what receivers should do on failure |
| DMARC | The visible From domain aligns with SPF or DKIM, and what to do on failure | DNS policy with reporting addresses | Depends on SPF and DKIM being in place |



**Why it is needed.** Spoofed emails from the organization’s own domain are among the most convincing phishing messages for customers and employees. A DMARC reject policy stops direct spoofing at receivers that enforce it.

The journey to reject is mostly an inventory exercise. Aggregate reports reveal every service sending as the domain: marketing platforms, ticketing systems, payroll providers and forgotten applications. Each must be authenticated or stopped before the policy can move to reject without losing legitimate mail.

<a id="sec_11_4_4"></a>

### 11.4.4 Email Transport Security and Filtering

**Definition.** Email transport security protects messages in transit between mail servers; email filtering inspects inbound mail for phishing, malware and fraud.

**Purpose.** It protects the confidentiality of email and keeps malicious messages from users.

**What it includes.** TLS between mail servers, enforced through MTA Strict Transport Security (<span data-source="rfc-8461">MTA-STS</span>, RFC 8461) and monitored with TLS reporting (RFC 8460). Inbound filtering for malware, malicious links and attachments, with sandboxing. Detection of business email compromise patterns, such as payment change requests from look-alike domains. Marking of external email. Reporting buttons for users and automated handling of reported messages. Protection of outbound mail from compromised accounts.

**Why it is needed.** Email remains a primary initial access vector. Filtering reduces the volume reaching users; transport security protects messages from interception; business email compromise detection addresses fraud that contains no malware at all.

Business email compromise is a process problem as much as an email problem. Filters catch some fraudulent payment requests, but the decisive control is the payment process: verifying bank detail changes through an independent channel, as <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a> described for organizational controls. Email security architecture should be designed together with the finance processes it protects.

<a id="sec_11_4_5"></a>

### 11.4.5 Protective DNS and Resolution Control

**Definition.** Protective DNS filters DNS resolution to block access to known malicious domains; resolution control ensures that devices use the organization’s resolvers.

**Purpose.** It prevents devices from reaching malicious infrastructure and gives visibility of attempts.

**What it includes.** Resolvers that block domains associated with malware, phishing and command and control, using threat intelligence. Logging of DNS queries for detection and investigation. Enforcement that devices use approved resolvers, including management of encrypted DNS protocols such as DNS over HTTPS. Coverage for remote devices through endpoint agents or secure access service edge. Government protective DNS services in some jurisdictions as an additional layer.

**Why it is needed.** Most malware and phishing depend on DNS. Blocking malicious resolution is a cheap, broad control, and DNS logs are among the most valuable data sources for detecting compromised devices.

Encrypted DNS can bypass protective resolvers if browsers or malware use their own. Managing browser settings on managed devices and blocking known external encrypted DNS endpoints at egress keeps resolution under control without giving up the privacy benefits of encrypted DNS to the organization’s own resolvers.

**Example.** The reference retailer consolidated 640 domains, 210 of them from the acquisition and old campaigns, to two registrars with registry locks on its 12 primary domains. Automated checks found 38 dangling DNS records, three of which pointed to deleted cloud resources that could have been claimed. <span data-source="rfc-9989">DMARC</span> moved from monitoring to reject over nine months after aggregate reports identified 27 legitimate sending services; reported spoofing of the retailer’s brand in customer phishing fell sharply in the following quarter.

> [!WARNING]
>
> ### Common Pitfall
>
> DMARC stuck at monitoring. A `p=none` policy is published and never progressed, so spoofed mail is still delivered while the organization believes it is protected. Use aggregate reports to authenticate every legitimate sender, then move to quarantine and reject on a dated plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the DMARC policy for a domain.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | `p=none` (monitor) | First weeks; discovering senders | Visibility only; spoofing still delivered |
> | `p=quarantine` | Most senders authenticated; some uncertainty remains | Spoofed mail sent to spam; small risk to unknown legitimate senders |
> | `p=reject` | All legitimate senders authenticated; non-sending domains | Strongest protection; legitimate unauthenticated mail is lost |

<a id="sec-egress-control"></a>

## 11.5 Egress Control and Inspection

Outbound traffic is how malware receives commands and how stolen data leaves. Many networks allow any internal system to reach any internet destination. Egress control limits outbound traffic to what each workload and user needs, and inspection gives visibility of what does leave. <a href="#fig-11-5">Figure 11.5</a> shows egress control by workload type.



<a id="fig-11-5"></a>

![Egress control by workload type](../../assets/diagrams/rendered/ch11-egress.png)

*Figure 11.5: Egress control by workload type*



<a id="sec_11_5_1"></a>

### 11.5.1 Egress Policy by Workload Type

**Definition.** Egress policy defines which external destinations each class of system may reach.

**Purpose.** It applies least privilege to outbound traffic and blocks command and control and exfiltration channels.

**What it includes.** Servers and workloads: deny by default, with allow-lists of specific domains or services they need, such as payment providers, update repositories and partner APIs. User devices: broader access with filtering by category and threat intelligence. Operational technology and payment terminals: only the specific endpoints they must reach. Cloud workloads: controlled through egress gateways, firewalls or private endpoints to cloud services. Exceptions recorded with owners.

**Why it is needed.** A server that can reach any internet address can download attacker tools, receive commands and upload data. Most servers need only a handful of external destinations; allowing only those removes a large class of attacker options.

Server egress allow-lists are among the most effective and least deployed controls. They are harder to maintain than inbound rules because applications rarely document their outbound dependencies. Observing actual outbound traffic for a period, then converting it to an allow-list with owner review, makes the change manageable.

<a id="sec_11_5_2"></a>

### 11.5.2 Forward Proxies and Secure Web Gateways

**Definition.** Forward proxies and secure web gateways mediate outbound web traffic, applying policy, filtering and logging.

**Purpose.** They enforce egress policy for web traffic and provide visibility of destinations.

**What it includes.** Explicit or transparent proxies for servers, with domain allow-lists. Secure web gateways for users, on premises or delivered from the cloud as part of security service edge (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). URL categorization and threat intelligence. Malware scanning of downloads. Logging of requests with user or workload identity. Authentication of users and workloads to the proxy.

Security service edge, which delivers the gateway, private access and cloud access controls as one service:

<a id="tbl-11-5"></a>



Table 11.5: Market examples of security service edge and forward proxies (December 2026)

| Kind | Examples | Note |
|:---|:---|:---|
| Security service edge offered by a security vendor | <span data-product="cato-networks-sase">Cato Networks</span>, <span data-product="cisco-secure-access">Cisco Secure Access</span>, <span data-product="cloudflare-one">Cloudflare One</span>, <span data-product="netskope-one">Netskope One</span>, <span data-product="prisma-access">Palo Alto Networks Prisma Access</span>, <span data-product="zscaler-zero-trust-exchange">Zscaler</span> | Usually with software-defined WAN for a full SASE |
| Open source building blocks | <span data-product="squid">Squid</span> as a forward proxy | For servers; no user-facing service edge |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Security service edge moves the secure web gateway, private access to internal applications and cloud access controls into one service delivered from the provider’s points of presence. Users are protected wherever they work, and policy follows identity rather than location. Adding software-defined WAN for sites makes it secure access service edge (SASE), described in <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>. The services differ mainly in the density of points of presence, the depth of data protection and how well they integrate with the organization’s identity provider. Servers rarely need the full service: an explicit proxy with an allow-list, which open-source software provides, is often enough for them.

**Why it is needed.** Firewalls see addresses; proxies see names and requests. Policies such as “allow only the payment provider’s API” or “block newly registered domains” need application-layer visibility.

Identity at the proxy makes logs useful. A log entry that shows which user or workload requested a malicious domain lets responders act immediately; one that shows only a shared address behind network translation leads to hours of correlation.

<a id="sec_11_5_3"></a>

### 11.5.3 TLS Inspection: Benefits and Limits

**Definition.** TLS inspection decrypts outbound encrypted traffic at a proxy, inspects it and re-encrypts it, using a certificate authority trusted by managed devices.

**Purpose.** It restores visibility of content in encrypted traffic for threat detection and data loss prevention.

**What it includes.** Decryption at the proxy for selected categories of traffic. Bypass lists for privacy-sensitive categories, such as health and banking, and for applications that pin certificates. Legal and works council requirements in many jurisdictions for inspecting employee traffic. Protection of the inspection certificate authority’s key as a crown jewel. Performance and cost of decryption at scale. Validation of the destination’s certificate by the proxy, so that inspection does not weaken security.

**Why it is needed.** Most malicious traffic is encrypted. Without inspection, egress controls see only destinations, not content. With inspection, they can detect malware downloads and some data exfiltration.

The costs are real. Inspection breaks applications that pin certificates, creates a high-value key, raises privacy and legal questions, and can weaken security if the proxy validates certificates poorly. Many organizations now inspect selectively — high-risk categories, unknown destinations, servers — and rely on endpoint detection for the rest. The choice should be explicit and documented.

<a id="sec_11_5_4"></a>

### 11.5.4 Data Exfiltration Controls

**Definition.** Exfiltration controls detect and prevent unauthorized transfer of data out of the organization through network channels.

**Purpose.** They limit the damage of compromise and insider threats.

**What it includes.** Egress allow-lists that remove most channels for servers. Data loss prevention at proxies, email gateways and cloud services, focused on high-value data classes (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Detection of unusual outbound volumes, destinations and timing. Monitoring of cloud storage sharing and uploads to personal services. Detection of covert channels such as DNS tunnelling. Controls on removable media and printing at endpoints (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>).

**Why it is needed.** Data theft and double-extortion ransomware depend on moving large volumes of data out. Detecting or blocking that movement can turn a breach into an attempted breach.

Volume anomalies are often the best exfiltration signal. Attackers staging data for extortion move gigabytes or terabytes, far beyond normal patterns for most servers. Baselines of outbound volume per system and alerts on large deviations are simple to build and catch many real cases.

<a id="sec_11_5_5"></a>

### 11.5.5 Cloud Egress and Private Access

**Definition.** Cloud egress control manages outbound traffic from cloud workloads; private access lets workloads reach cloud services without traversing the internet.

**Purpose.** It applies egress policy in cloud environments, where workloads often have default internet access.

**What it includes.** Egress gateways or cloud firewalls with domain-based rules. Private endpoints for cloud provider services, such as storage and databases, so that traffic stays on the provider’s network and can be restricted to the organization’s resources. Endpoint policies that prevent access to other customers’ resources through private endpoints. Removal of default internet access from workload subnets. Logging of outbound flows.

**Why it is needed.** Cloud workloads frequently start with unrestricted internet access. Attackers who compromise them can exfiltrate data to their own cloud storage using the same provider, which simple address filtering cannot distinguish from legitimate traffic.

Exfiltration to an attacker’s account on the same cloud provider is a specific cloud risk. Traffic to the provider’s storage service looks the same whether the destination bucket belongs to the organization or to an attacker. Private endpoint policies that allow access only to the organization’s own resources close this channel, as <a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a> describes.

**Example.** The reference retailer removed default internet access from all server zones and cloud workload subnets. Servers reached external services through proxies with domain allow-lists averaging nine destinations per application. TLS inspection applied to user traffic in high-risk and uncategorized categories and to all server traffic through proxies, with health, banking and personal communications bypassed under an agreement with the works council. Outbound volume baselines detected a misconfigured analytics export sending customer data to a supplier’s test environment, which was stopped within an hour.

> [!WARNING]
>
> ### Common Pitfall
>
> Servers with unrestricted internet access. Internal servers and cloud workloads can reach any external destination, so attackers download tools and upload data freely. Deny server egress by default and allow only the destinations each application needs, derived from observed traffic.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of TLS inspection for user traffic.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No inspection; rely on endpoints and DNS | Strong endpoint detection; strict privacy constraints | Simple and private; little content visibility at the network |
> | Selective inspection of high-risk and unknown categories | Most organizations | Visibility where risk is high; bypass lists and legal agreements to manage |
> | Inspect everything except legal exemptions | High-threat environments; strong legal basis | Maximum visibility; application breakage, cost and privacy concerns |

<a id="sec-network-worked-example"></a>

## 11.6 Worked Example — Segmenting the Cardholder Data Environment

**Context and constraints.** Tokenization at the payment provider kept the reference retailer’s order services out of most <span data-source="pci-dss-4-0-1">PCI DSS</span> scope; the cardholder data environment (CDE) consisted mainly of about 1,600 payment terminals in stores, the terminal management segment and the tokenization interface. In the original stores, terminals sat on a dedicated segment behind the store firewall, a role the enclave gateway of <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a> takes over where it is installed. In the 40 acquired stores, they shared a flat network with tills, back-office PCs, cameras and guest Wi-Fi controllers, which brought about 2,300 additional devices into scope and was one of the security debt items recorded in <a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>. The next PCI DSS assessment was eight months away, stores could not close for network work, and the store sales service’s two-hour offline tolerance applied throughout.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-11-6"></a>



Table 11.6: Options considered for segmenting the cardholder data environment

| Option | Description | Main drawback |
|:---|:---|:---|
| Accept the larger scope for the acquired stores | Apply CDE controls to all devices on the flat networks | Costly controls on thousands of devices; ongoing assessment burden |
| Apply the standard site template to acquired stores | Rebuild acquired store networks with the seven-segment template and enclave gateways | Network work in 40 stores within eight months |
| Template plus validated point-to-point encryption terminals | Standard template and terminals using a validated point-to-point encryption solution, so card data is encrypted from the terminal to the provider | Terminal replacement cost in acquired stores; dependency on the provider’s solution |



**Outcome.** The retailer chose the third option. Acquired stores received the standard site template overnight, store by store, with enclave gateways and network access control using device certificates. Terminals in acquired stores were replaced with models in the provider’s validated point-to-point encryption solution, already used in the original stores, so that card data was encrypted at the terminal and unreadable to anything on the store network. Terminal management moved to the central terminal management segment. Allowed flows from the terminal segment were limited to the payment provider’s endpoints and the management segment. <a href="#fig-11-6">Figure 11.6</a> shows reducing the cardholder data environment with P2PE and tokenization.



<a id="fig-11-6"></a>

![Reducing the cardholder data environment with P2PE and tokenization](../../assets/diagrams/rendered/ch11-cde-segmentation.png)

*Figure 11.6: Reducing the cardholder data environment with P2PE and tokenization*



**Costs and measures.** The programme took seven months and cost about 1.1 million euros, mostly terminals and store network equipment. The number of devices in PCI DSS scope fell by about 2,300 to the terminals, the management segment and the tokenization interface. Segmentation penetration tests at all 40 acquired stores and 20 sampled original stores found no path from other segments to the terminal segment. Assessment effort fell by about a third compared with the previous year, and the debt item was closed.

**Failure scenario.** Two months after the last store was migrated, the semi-annual segmentation test found a digital signage player connected to the terminal segment in one store. A refit contractor had plugged it into a free port labelled for terminals; the port had been configured statically during migration and excluded from network access control by mistake. The player could not read card data because of point-to-point encryption, but it was a device in the CDE that nobody managed. The retailer audited every store for static port exceptions, removed 14 more, enforced network access control on all ports with quarantine for unknown devices, and added a weekly automated comparison of devices seen on terminal segments with the terminal inventory.

> [!NOTE]
>
> ### Review Checklist — Network Security Architecture
>
> - □ A zone model with allowed flows exists, and management interfaces are reachable only from privileged paths.
> - □ Microsegmentation protects the crown jewels, and broad rules are reviewed against flow logs.
> - □ Regulated environments are segmented, tested at the required frequency and monitored for drift.
> - □ All links, including private circuits, are encrypted and authenticated; partners integrate by API where possible.
> - □ Internet-facing services are behind WAAP and DDoS protection, with authenticated origins.
> - □ Domains are inventoried and locked, dangling records are detected, and <span data-source="rfc-9989">DMARC</span> is at reject.
> - □ Server egress is denied by default, TLS inspection scope is documented, and outbound volumes are baselined.

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- Segmentation limits the spread of compromise, reduces regulatory scope and makes traffic visible; microsegmentation applies where the value justifies the effort.
- Every link between sites, clouds, partners and services is a possible attack path and a channel to protect.
- Edge protection, through WAF, WAAP and DDoS mitigation, filters malicious traffic before it reaches applications and APIs.
- Domains, DNS and email are part of the organization’s identity on the internet, and <span data-source="rfc-9989">DMARC</span>, DNS and domain controls protect them from spoofing and hijacking.
- Egress control and inspection limit how malware receives commands and how stolen data leaves.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  When is microsegmentation for crown jewels enough, and when is microsegmentation for every workload justified (<a href="#sec-segmentation">Section 11.1</a>)?
2.  Why is API integration with partner credentials usually preferred to a site-to-site VPN into internal networks (<a href="#sec-secure-connectivity">Section 11.2</a>)?
3.  What are the trade-offs between always-on edge mitigation, on-demand scrubbing and own capacity for DDoS protection (<a href="#sec-edge-protection">Section 11.3</a>)?
4.  What does each <span data-source="rfc-9989">DMARC</span> policy, from `p=none` to `p=reject`, assume about a domain’s legitimate senders (<a href="#sec-dns-email-domain">Section 11.4</a>)?
5.  In segmenting the cardholder data environment, how did a signage player end up on the terminal segment, and which controls stopped it recurring (<a href="#sec-network-worked-example">Section 11.6</a>)?

<a id="sec_11_8"></a>

## 11.8 Further Reading

<!-- library:further-reading ch11 -->

- Stallings, W. *Cryptography and Network Security: Principles and Practice*, 8th ed. Pearson, 2023.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- Scarfone, K. and Hoffman, P. *Guidelines on Firewalls and Firewall Policy*. NIST Special Publication 800-41 Revision 1, 2009.
- Herr, T. and Levine, J. (eds.). *Domain-Based Message Authentication, Reporting, and Conformance (DMARC)*. IETF RFC 9989, May 2026 (obsoletes RFC 7489; reporting in RFC 9990 and RFC 9991).
- Margolis, D., Risher, M., Ramakrishnan, B., Brotman, A. and Jones, J. *SMTP MTA Strict Transport Security (MTA-STS)*. IETF RFC 8461, 2018.
- Rais, R., Morillo, C., Gilman, E. and Barth, D. *Zero Trust Networks: Building Secure Systems in Untrusted Networks*, 2nd ed. O’Reilly, 2024.
- OWASP Foundation. *OWASP Core Rule Set*. OWASP, current version.

<!-- /library -->

---

← [10. Zero Trust Architecture in Depth](ch10-zero-trust-architecture.md) · [Contents](../../README.md) · [12. Cloud Security Architecture](ch12-cloud-security-architecture.md) →
