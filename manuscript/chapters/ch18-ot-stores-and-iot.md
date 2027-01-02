← [17. Application and API Security Architecture](ch17-application-and-api-security.md) · [Contents](../../README.md) · [19. Third-Party and Ecosystem Security](ch19-third-party-and-ecosystem-security.md) →

<a id="sec-ot-stores-iot"></a>

# 18. Operational Technology, Stores and IoT

A retailer is a physical business. Its stores run tills, payment terminals, self-checkouts, scales, electronic shelf labels, cameras, door controls, refrigeration and building management systems. Its distribution centres run conveyors, sorters, automated storage and mobile robots, controlled by programmable logic controllers and warehouse control systems. Most of these devices are computers on a network, many of them built by suppliers who never expected them to face a determined attacker. When they fail, the consequences are physical: stores cannot trade, food spoils, shelves go empty, doors lock or unlock, and people can be hurt. Operational technology (OT), store and Internet of Things (IoT) security architecture protects these cyber-physical systems. It inventories them, separates them into zones with controlled conduits, secures payment at the point of sale, manages devices from procurement to disposal, and keeps safety first when security and safety interact. The *Solutions Architecture Handbook* covers edge and IoT architecture for one solution in [Section 12.6](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_6); <a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a> covered the store site network template and the cardholder data environment; this chapter covers the devices and control systems that sit on those networks.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can list every connected device in the stores and distribution centres, or who supports each one.
> - Building, refrigeration or warehouse control systems share networks with office IT.
> - Suppliers maintain store or warehouse systems through remote access tools that IT does not control.
> - Store devices are bought on price and features, with no security requirements in the contract.
> - A ransomware attack on IT could stop the warehouses or the tills, and nobody has tested manual operation.

> [!TIP]
>
> ### Key Takeaway
>
> Treat cyber-physical systems as a distinct estate with their own inventory, owners and risks; separate them into zones joined by narrow, monitored conduits following <span data-source="iec-62443">IEC 62443</span>; keep payment on validated terminals with point-to-point encryption; buy devices that can be identified, updated and retired securely; and design for safety and manual operation, so that a cyber incident becomes an inconvenience rather than a hazard.

<a id="sec-cyber-physical-retail"></a>

## 18.1 Cyber-Physical Systems in Retail

Retail OT and IoT are less visible than in manufacturing or utilities, but they are everywhere: in every store, every distribution centre and every delivery vehicle. Understanding what the estate contains, how it differs from IT and who owns it is the first step. <a href="#fig-18-1">Figure 18.1</a> shows cyber-physical systems in stores and distribution centres.



<a id="fig-18-1"></a>

![Cyber-physical systems in stores and distribution centres](../../assets/diagrams/rendered/ch18-cyber-physical.png)

*Figure 18.1: Cyber-physical systems in stores and distribution centres*



<a id="sec_18_1_1"></a>

### 18.1.1 The Retail Cyber-Physical Estate

**Definition.** The retail cyber-physical estate is the set of connected devices and control systems that interact with the physical world in stores, distribution centres, offices and vehicles.

**Purpose.** Describing it gives architects a complete picture of what must be protected beyond servers, laptops and cloud services.

**What it includes.** In stores: tills, payment terminals, self-checkouts, scales, handhelds, electronic shelf labels, digital signage, cameras, intruder alarms, access control, door controllers, refrigeration and temperature monitoring, building management and energy systems, and guest Wi-Fi. In distribution centres: conveyors, sorters, automated storage and retrieval systems, mobile robots, programmable logic controllers (PLCs), human-machine interfaces (HMIs), warehouse control systems and dock equipment. Elsewhere: vehicle telematics, electric vehicle chargers and smart lockers.

**Why it is needed.** Security programmes that focus on IT leave this estate to facilities and logistics teams, who are rarely equipped to secure it, while attackers increasingly target it.

The estate is large and diverse. A single store can hold more connected devices than an office, from dozens of suppliers, with lifetimes from three to twenty years. Treating them as one undifferentiated “IoT” category hides important differences: a refrigeration controller with food safety consequences needs different protection from a digital signage player.

<a id="sec_18_1_2"></a>

### 18.1.2 How OT Differs from IT

**Definition.** The differences between OT and IT are the characteristics of operational systems — priorities, lifetimes, protocols and constraints — that make IT security practices unsuitable without adaptation.

**Purpose.** Understanding them prevents well-intended IT controls from causing outages or hazards.

**What it includes.** Priorities ordered as safety, availability and integrity before confidentiality. Lifetimes of ten to twenty years for controllers and machinery. Industrial protocols designed without authentication. Real-time and deterministic requirements that rule out some agents and scans. Vendor certification, under which unapproved patches or software can void support. Limited maintenance windows tied to operations. Engineering workstations and integrator laptops as privileged access paths.

**Why it is needed.** An active vulnerability scan that is harmless on a server can crash a PLC. A forced reboot for patching can stop a sorter mid-shift. IT practices applied blindly to OT create the incidents they aim to prevent.

The differences are narrowing but not disappearing. Modern warehouse control systems run on standard servers and virtual machines, and newer devices support certificates and updates. The architecture should apply IT controls where they fit, such as identity, endpoint protection on supervisory servers and centralized logging, and adapted controls where they do not, such as passive monitoring and supplier-validated patching for controllers.

<a id="sec_18_1_3"></a>

### 18.1.3 OT and IoT Asset Inventory

**Definition.** An OT and IoT asset inventory records every cyber-physical device with its type, location, firmware, network connections, owner, supplier and criticality.

**Purpose.** It provides the foundation for segmentation, vulnerability management, supplier management and incident response.

**What it includes.** Passive discovery from network traffic, which identifies devices without probing them. Data from device management platforms, building management systems and supplier records. Physical audits for devices not visible on the network. Firmware versions and known vulnerabilities. Communication patterns between devices. Links to the business processes and important services they support. Owners in facilities, logistics, store operations or IT.

**Why it is needed.** The first finding of most OT assessments is devices nobody knew about: a remote access modem on a refrigeration controller, a camera system with a default password, a PLC reachable from the office network.

Passive discovery is the safe default for OT. Monitoring sensors on switch mirror ports or network taps learn which devices exist and how they communicate, without sending traffic that might disrupt them. Combined with procurement records and site surveys, it builds an inventory that the OT owners trust. The inventory should integrate with the IT asset repository through shared identifiers rather than duplicating it.

<a id="sec_18_1_4"></a>

### 18.1.4 Threats to Cyber-Physical Systems

**Definition.** Threats to cyber-physical systems are the ways attackers and failures can compromise devices and control systems to disrupt operations, steal data or cause physical harm.

**Purpose.** Understanding them focuses controls on the scenarios that matter most.

**What it includes.** Ransomware spreading from IT into OT or stopping the IT systems that OT depends on, the most likely high-impact scenario. Compromise through supplier remote access. Payment terminal tampering and skimming. Exploitation of internet-exposed devices such as cameras and building controllers. Abuse of default credentials. Malicious firmware or compromised updates. Physical access to devices in public areas of stores. Insider manipulation. Failures with no attacker at all, such as a misapplied update.

**Why it is needed.** Most incidents affecting retail operations do not target OT directly. They stop it as a side effect, because OT depends on IT services such as directory, warehouse management and order data.

Dependencies are therefore as important as direct exposure. A distribution centre whose sorter is perfectly isolated still stops if the warehouse management system that sends it orders is encrypted by ransomware. Threat modelling for OT should trace the IT dependencies of each operation and the fallback when they are unavailable (<a href="#sec_18_5_5">18.5.5</a>).

<a id="sec_18_1_5"></a>

### 18.1.5 Ownership and Governance

**Definition.** OT and IoT governance assigns ownership and decision rights for cyber-physical systems among facilities, logistics, store operations, IT and security.

**Purpose.** It ensures that every device has an accountable owner and that security requirements reach the teams that buy and run devices.

**What it includes.** Business owners per device class, such as facilities for building systems and logistics for warehouse automation. Technical custodians, often suppliers. A security architect for OT and stores, such as the domain architect of <a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>. Security requirements in facilities and logistics procurement. Joint change processes for systems that span IT and OT. Inclusion of OT risks in the risk register (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Reporting on OT security to operational leadership.

**Why it is needed.** OT is often bought and run outside IT, through capital projects, facilities budgets and supplier contracts. Without governance, security requirements never reach those decisions.

The most effective governance point is procurement. A distribution centre automation project or a store refit specifies its devices years before they connect. Embedding security requirements and architecture review in those projects, as part of the tiered reviews of <a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>, costs little at the start and saves expensive retrofits later.

**Example.** The reference retailer’s stores and OT domain architect led a passive discovery programme across 20 stores and its 4 distribution centres. It found about 1,150 devices per distribution centre and 70 to 140 per store beyond tills, terminals and handhelds, including 9 building controllers and 23 camera recorders reachable from the internet through supplier-installed modems or port forwards. Ownership was assigned to facilities for building and refrigeration systems, logistics for warehouse automation and store operations for in-store devices. Security requirements became a mandatory annex to facilities and logistics procurement.

> [!WARNING]
>
> ### Common Pitfall
>
> Scanning OT like IT. An active vulnerability scan is pointed at a warehouse control network, a PLC crashes, the sorter stops, and logistics bans security from the site. Use passive discovery and monitoring first, and test any active technique in a laboratory or during agreed maintenance windows.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how OT assets are discovered.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Supplier and site records | Small estates; mature supplier documentation | No technical risk; incomplete and quickly outdated |
> | Passive network discovery | Most OT and store networks | Safe and continuous; needs sensors and misses silent devices |
> | Selective active queries in maintenance windows | Devices that support safe queries; detail needed on firmware | Richer data; risk of disruption if not tested |

<a id="sec-zones-conduits"></a>

## 18.2 Zones and Conduits

The central architectural control for cyber-physical systems is separation. <span data-source="iec-62443">IEC 62443</span> formalizes it as zones — groups of assets with common security requirements — joined by conduits, the controlled communication paths between them. <a href="#fig-18-2">Figure 18.2</a> shows zones and conduits in a distribution centre.



<a id="fig-18-2"></a>

![Zones and conduits in a distribution centre](../../assets/diagrams/rendered/ch18-zones-conduits.png)

*Figure 18.2: Zones and conduits in a distribution centre*



<a id="sec_18_2_1"></a>

### 18.2.1 IEC 62443 Zones and Conduits

**Definition.** In <span data-source="iec-62443">IEC 62443</span>, a zone is a grouping of assets that share security requirements, and a conduit is a grouping of communication channels between zones, with its own security requirements.

**Purpose.** The model structures OT networks so that a compromise in one zone does not spread freely to others.

**What it includes.** Zones defined by function, criticality and trust, such as supervisory systems, control systems, safety systems and supplier equipment. Conduits defined for each necessary communication, with allowed protocols, directions and endpoints. Enforcement by firewalls, industrial protocol-aware gateways and, for the most critical flows, one-way gateways. Documentation of zones and conduits in the inventory. Alignment with the zone model of <a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>.

**Why it is needed.** Flat OT networks let malware and attackers move from an infected engineering laptop to every controller. Zones and conduits contain that movement.

The art is in choosing zone boundaries. Too few zones leave large flat areas; too many create a rule base nobody can maintain. A practical approach starts with the functions that must keep running independently — a sorter, a storage system, the building management of a site — and gives each its own zone, with conduits only for the flows that operations require.

<a id="sec_18_2_2"></a>

### 18.2.2 Security Levels

**Definition.** Security levels in <span data-source="iec-62443">IEC 62443</span> express the strength of protection a zone or conduit needs, from SL 1, protection against casual or coincidental violation, to SL 4, protection against sophisticated attackers with extensive resources.

**Purpose.** They let the organization specify protection in a common language for designers, integrators and suppliers.

**What it includes.** Target security levels for each zone and conduit, derived from risk assessment. Capability security levels of components, as certified or declared by suppliers against IEC 62443-4-2. Achieved security levels assessed after implementation. Foundational requirements covering identification and authentication, use control, system integrity, data confidentiality, restricted data flow, timely response to events and resource availability. Gaps and compensating controls where components fall short.

**Why it is needed.** Without a common scale, requirements to integrators are vague (“make it secure”) and their responses unverifiable.

Most retail OT needs SL 2 for most zones, protecting against intentional attacks with simple means, and SL 3 for zones whose compromise would stop an important business service or create safety risks. Specifying target levels in tenders, and asking integrators to show how their design achieves them, turns the standard into a procurement tool.

<a id="sec_18_2_3"></a>

### 18.2.3 Reference Model and OT Demilitarized Zone

**Definition.** A reference model for OT networks arranges systems in levels from enterprise IT down to physical processes, with an OT demilitarized zone (DMZ) that brokers all communication between IT and OT.

**Purpose.** It ensures that no direct path exists between enterprise systems and control systems.

**What it includes.** Enterprise level for business systems such as warehouse management and ERP. An OT DMZ for systems that exchange data across the boundary, such as historians, file transfer, patch distribution and remote access gateways. Supervisory level for warehouse control systems, HMIs and building management servers. Control level for PLCs and controllers. Field level for sensors and actuators. Safety systems separated from control. Rules that traffic terminates in the DMZ rather than passing through it.

The reference model places each kind of system at a level, with a demilitarized zone between business and operational systems.

<a id="tbl-18-1"></a>



Table 18.1: OT reference model levels with retail and logistics examples

| Level | Retail and logistics examples | Main rule |
|:---|:---|:---|
| Enterprise | Warehouse management, ERP | No direct connection to control or field levels |
| OT demilitarized zone | Historians, file transfer, patch distribution, remote access gateways | Traffic terminates here rather than passing through |
| Supervisory | Warehouse control systems, HMIs, building management servers | Reached only from the DMZ |
| Control | PLCs and controllers | Configuration changes only in maintenance windows |
| Field | Sensors and actuators | Reached only from the control level |
| Safety | Safety instrumented systems | Separated from control systems |



**Why it is needed.** Direct connections from enterprise systems to controllers are the most common path by which IT incidents become OT incidents.

The DMZ principle — every flow ends in the DMZ and a new one starts from it — is simple and effective. A warehouse management system sends orders to a broker in the DMZ, and the warehouse control system collects them; neither initiates connections into the other’s network. Modern architectures that move supervisory functions to the cloud must preserve this principle through brokered, outbound-only connections rather than opening controllers to cloud services.

<a id="sec_18_2_4"></a>

### 18.2.4 Supplier Remote Access

**Definition.** Supplier remote access is the means by which integrators and equipment manufacturers connect to OT and store systems for support and maintenance.

**Purpose.** Controlling it closes one of the most exploited paths into cyber-physical systems.

**What it includes.** A single remote access path through the OT DMZ, based on the zero trust supplier gateway of <a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>. Named accounts for supplier engineers, with phishing-resistant authentication. Approval of each session by the site owner, with time limits. Access limited to the specific systems under support. Session recording for critical zones. Removal of modems, remote desktop tools and cloud connectors installed by suppliers outside this path. Contractual obligations on supplier security (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>).

**Why it is needed.** Supplier-installed remote access tools, often with shared passwords and always-on connections, are a recurring cause of OT compromises.

Removing shadow access is harder than providing the sanctioned path. Suppliers resist because their tools are convenient and their contracts promise fast response. Making the sanctioned path equally fast, with on-call approval for urgent sessions, and enforcing the rule through network controls that block other tools, works better than policy alone.

<a id="sec_18_2_5"></a>

### 18.2.5 Monitoring OT Networks

**Definition.** OT network monitoring observes communication in OT zones to detect unauthorized devices, unusual traffic and malicious commands.

**Purpose.** It provides visibility and detection where endpoint agents cannot run.

**What it includes.** Passive sensors that decode industrial protocols. Baselines of normal communication between devices. Alerts for new devices, new flows, configuration downloads to controllers and commands outside maintenance windows. Integration with the security operations centre, with OT-aware playbooks. Monitoring of conduits and remote access sessions. Correlation with IT events.

**Why it is needed.** Controllers cannot run endpoint agents, and many OT attacks use legitimate commands. Network monitoring is often the only way to see them.

Monitoring is valuable only if someone can interpret it. An alert that a PLC received a program download means nothing to an analyst who does not know whether maintenance was scheduled. Linking alerts to change records and remote access approvals, and giving OT owners a role in triage, turns monitoring into detection. [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch07-endpoint-workload-detection.md#sec-store-pos-endpoints) covers OT detection engineering in depth.

**Example.** The reference retailer defined a distribution centre template with six zones — supervisory, control, safety, mobile robot fleet, building management and supplier equipment — behind an OT DMZ, with target SL 2 and SL 3 for control zones of automated sorting and storage. Stores used the site template of <a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>, in which building, refrigeration and camera systems sat in a facilities segment with conduits only to their management platforms. Supplier remote access moved to the zero trust gateway, and 31 supplier modems and remote access tools were removed. Passive OT monitoring covered all four distribution centres.

> [!WARNING]
>
> ### Common Pitfall
>
> A DMZ in name only. An OT DMZ is built, but firewall rules allow the warehouse management servers to reach the controllers directly “temporarily” for a project, and the rules remain. Review conduits regularly, require every flow to terminate in the DMZ, and alert on direct IT-to-control traffic.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a critical OT zone exchanges data with IT.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Brokered two-way flows through the OT DMZ | Operations need orders in and status out | Practical and controlled; firewall rules and brokers must be maintained |
> | One-way gateway for data out of OT | Only monitoring or historian data must leave | Strong assurance against inbound attack; no inbound commands or updates |
> | Manual transfer with controlled media | Rare transfers to highly isolated systems | Minimal network exposure; slow and prone to media-borne malware |

<a id="sec-pos-payment-terminals"></a>

## 18.3 Point-of-Sale and Payment Terminals

The store checkout is where the retailer takes money. It combines tills, payment terminals, self-checkouts and mobile devices, and it carries the strictest compliance obligations of any store system. <a href="#fig-18-3">Figure 18.3</a> shows semi-integrated point of sale with P2PE terminals.



<a id="fig-18-3"></a>

![Semi-integrated point of sale with P2PE terminals](../../assets/diagrams/rendered/ch18-pos-architecture.png)

*Figure 18.3: Semi-integrated point of sale with P2PE terminals*



<a id="sec_18_3_1"></a>

### 18.3.1 Store Payment Architecture

**Definition.** Store payment architecture defines how point-of-sale software, payment terminals and the payment provider interact to accept card and digital payments.

**Purpose.** It keeps card data out of point-of-sale systems and store networks wherever possible.

**What it includes.** Semi-integrated terminals, in which the till sends the amount and receives the result while the terminal handles card data directly with the payment provider. Point-to-point encryption (<span data-source="pci-p2pe">P2PE</span>) from the card reader to the provider. Tokens returned to the till for refunds and receipts. Separate network segments and certificates for terminals (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Terminal management by the provider or acquirer. Contactless, wallet and mobile payments through the same terminals.

**Why it is needed.** Fully integrated designs, in which the till software handles card data, bring every till and store server into <span data-source="pci-dss-4-0-1">PCI DSS</span> scope and make them targets for memory-scraping malware, the cause of several large retail breaches.

Semi-integration with validated P2PE is now the standard architecture for retail. It reduces the till to a system that handles amounts and tokens, and moves the sensitive functions into hardware designed and certified for them. The remaining risks are in the terminal itself, its supply chain and its physical security.

<a id="sec_18_3_2"></a>

### 18.3.2 PCI PTS and P2PE

**Definition.** PCI PIN Transaction Security (PTS) Point of Interaction requirements govern the security of payment terminal hardware, and <span data-source="pci-p2pe">PCI P2PE</span> requirements govern point-to-point encryption solutions that protect card data from the terminal to the decryption environment.

**Purpose.** They give retailers assurance that terminals and encryption solutions resist tampering and protect card data.

**What it includes.** PTS-approved terminals with tamper detection and response. Validated P2PE solutions listed by the PCI Security Standards Council, with their instruction manuals. Secure key injection at facilities approved for the purpose. Chain of custody from manufacturer to store. Inventory and inspection of terminals. Procedures for tampered or failed devices. Reduced <span data-source="pci-dss-4-0-1">PCI DSS</span> validation for merchants using validated P2PE as instructed.

**Why it is needed.** Terminals are physical devices in public spaces. Attackers replace or modify them to skim cards and capture PINs.

The validated P2PE instruction manual is a set of obligations, not documentation. Scope reduction depends on following it: keeping terminals in inventory, inspecting them for tampering, controlling their shipment and repair, and never connecting them other than as instructed. The weekly inspection and inventory comparison of <a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a> is part of meeting it.

<a id="sec_18_3_3"></a>

### 18.3.3 Tills and Store Servers

**Definition.** Till and store server security protects the point-of-sale software, the devices it runs on and the local servers that support store operations.

**Purpose.** It keeps the store able to trade and protects the data and functions that remain in point-of-sale systems.

**What it includes.** Hardened, locked-down till images with application allow-listing (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>). Central management and patching of tills. Store servers minimized or replaced by cloud services and thin edge platforms. Endpoint detection and response where supported. Local administrator credentials unique per device and managed. Store staff authentication by badge and PIN (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Separation of tills from back-office and guest networks.

**Why it is needed.** Tills and store servers are numerous, distributed and often older than central systems. Ransomware that reaches them can stop every store at once, which is why store ransomware dominated the reference retailer’s risk analysis (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>).

Uniformity is the defence. Hundreds of tills built from one image, managed centrally and allow-listed, are much easier to protect and recover than a varied estate. The ability to reimage a store’s tills remotely in hours, from a known good image, is one of the most valuable recovery capabilities a retailer can have.

<a id="sec_18_3_4"></a>

### 18.3.4 Self-Checkout and Mobile Point of Sale

**Definition.** Self-checkout and mobile point of sale extend checkout to customer-operated stations and to staff handhelds or phones that accept payments.

**Purpose.** Securing them keeps new checkout channels from reopening risks that the main till architecture has closed.

**What it includes.** Self-checkouts treated as tills with additional physical exposure: locked enclosures, tamper detection and camera coverage. Validated terminals or <span data-source="pci-p2pe">P2PE</span> readers in self-checkouts. Mobile point of sale using PTS-approved readers attached to handhelds, or software-based acceptance on commercial phones under the PCI Mobile Payments on COTS (<span data-source="pci-mpoc">MPoC</span>) standard. Device management and attestation for mobile acceptance. Fraud controls for unscanned items and weight mismatches, which are business logic abuse (<a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>).

**Why it is needed.** Customer-operated and mobile devices are more exposed to tampering and loss than fixed tills, and software-based acceptance moves security assurance from hardware to software and device management.

Software-based acceptance is attractive for queue-busting and pop-up stores because it needs no dedicated hardware. Its assurance depends on the solution’s validation, the device’s integrity and the attestation service that monitors it. Choosing listed solutions, managing devices centrally and limiting their use to appropriate scenarios keeps the convenience without weakening the payment architecture.

<a id="sec_18_3_5"></a>

### 18.3.5 Offline Operation and Store Resilience

**Definition.** Offline operation is the ability of stores to keep trading when connections to central systems, cloud services or the payment provider fail.

**Purpose.** It keeps the store sales service within its tolerance during network outages and cyber incidents.

**What it includes.** Tills that sell with locally cached prices, products and staff credentials (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Offline card authorization within limits agreed with the acquirer, with transactions stored securely and forwarded later. Rules for what fails closed offline, such as refunds and price overrides. Local store gateways with cached policies. Tested procedures for switching to offline mode and back. Limits on offline duration aligned with the two-hour tolerance and financial risk.

**Why it is needed.** Isolation of stores from central systems is also a containment measure during a ransomware attack. If stores can trade offline, isolating them is a viable response rather than a business-stopping one.

Offline capability is a security feature. During an incident, the ability to cut stores off from the central network while they keep selling buys time for containment without forcing a choice between security and revenue. That capability must be tested regularly, because caches, credentials and certificates that expire unnoticed turn an offline mode into a store closure.

**Example.** The reference retailer’s stores used semi-integrated, PTS-approved terminals with a validated <span data-source="pci-p2pe">P2PE</span> solution, about 1,600 terminals in total, inspected weekly and compared with inventory (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Tills ran from a single locked-down image with allow-listing, and a remote reimaging test rebuilt all tills of a store in 3 hours. Self-checkouts used the same terminals in tamper-detecting enclosures. Mobile acceptance for queue-busting used PTS-approved readers on managed handhelds. Stores could trade offline for 2 hours, the impact tolerance of store sales, with offline authorization limits agreed with the acquirer, and refunds and price overrides failed closed offline.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming P2PE removes all store obligations. Terminals are replaced, the P2PE listing is cited, and nobody follows the instruction manual: terminals are not inventoried, inspections lapse and repaired devices return without checks. Scope reduction depends on following the manual, so build its obligations into store procedures and audit them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how card payments are integrated with the till.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fully integrated, till handles card data | Rarely justified today; legacy constraints | Full control of flows; tills and store servers in full <span data-source="pci-dss-4-0-1">PCI DSS</span> scope |
> | Semi-integrated with validated P2PE | Most store estates | Smallest scope; dependency on terminal and P2PE provider |
> | Software-based acceptance on commercial devices | Queue-busting, pop-ups and low-volume points | No dedicated hardware; assurance depends on validation and device management |

<a id="sec-device-lifecycle"></a>

## 18.4 Device Lifecycle and Updates

Connected devices are secure only if they can be identified, configured, updated and retired safely throughout lives that may span a decade. Most of these properties are decided when the device is bought. <a href="#fig-18-4">Figure 18.4</a> shows the security lifecycle of a connected device.



<a id="fig-18-4"></a>

![The security lifecycle of a connected device](../../assets/diagrams/rendered/ch18-device-lifecycle.png)

*Figure 18.4: The security lifecycle of a connected device*



<a id="sec_18_4_1"></a>

### 18.4.1 Secure Procurement

**Definition.** Secure procurement specifies security requirements for devices and control systems before purchase and verifies that suppliers meet them.

**Purpose.** It prevents insecure devices from entering the estate and secures commitments for support over their lifetime.

**What it includes.** Requirements derived from standards: <span data-source="etsi-en-303-645">ETSI EN 303 645</span> for consumer-grade IoT, IEC 62443-4-2 for industrial components and IEC 62443-2-4 for integrators. Obligations from the EU Cyber Resilience Act, under which manufacturers of products with digital elements must handle vulnerabilities and provide security updates, with full application from December 2027. No default passwords, secure update mechanisms, vulnerability disclosure and a defined support period. Software bills of materials. Security questionnaires and testing for critical devices. Contractual remedies when support ends early.

Procurement requirements come from different sources depending on the kind of device, as the table summarizes.

<a id="tbl-18-2"></a>



Table 18.2: Sources of security requirements for procuring devices

| Source | Applies to | Typical requirements |
|:---|:---|:---|
| ETSI EN 303 645 | Consumer-grade IoT devices | No default passwords, secure updates, vulnerability disclosure |
| IEC 62443-4-2 | Industrial components | Component security capabilities at a declared level |
| IEC 62443-2-4 | Integrators and service providers | Secure integration and maintenance practices |
| EU Cyber Resilience Act | Manufacturers of products with digital elements | Vulnerability handling and security updates; full application from December 2027 |
| The organization’s contract | Every supplier | Defined support period, SBOM, remedies when support ends early |



**Why it is needed.** A device without update capability or with a two-year support period, installed for ten years, becomes an unpatchable liability.

The Cyber Resilience Act shifts some of this burden to manufacturers, but retailers remain responsible for what they connect and for legacy devices bought before it applies. Requiring a declared support period and an update mechanism in every tender, and weighting them in evaluation, aligns procurement with the lifetime of the device rather than its purchase price.

<a id="sec_18_4_2"></a>

### 18.4.2 Device Identity and Onboarding

**Definition.** Device identity gives each device a unique, verifiable identity, and onboarding is the process by which a device joins the network and management systems.

**Purpose.** They ensure that only known, authorized devices connect, and that each is placed in the right zone automatically.

**What it includes.** Device certificates issued by the device hierarchy of the private PKI (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>) or manufacturer certificates validated on onboarding. Network access control that assigns devices to segments by identity (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Zero-touch enrolment for managed device classes. Registration in the inventory on onboarding. Rejection or quarantine of unknown devices. Handling of devices that support only weaker identification, such as hardware addresses, with compensating controls.

**Why it is needed.** Without device identity, anyone can plug a device into a store network port, and devices end up in the wrong segments.

Many older devices cannot hold certificates. For them, network access control by profile and address, combined with port restrictions and monitoring for unexpected behaviour, is a weaker but workable substitute. Each such device should be listed as an exception with its replacement date, and procurement should ensure that its successor supports proper identity.

<a id="sec_18_4_3"></a>

### 18.4.3 Updates and Patch Management

**Definition.** Device update and patch management delivers firmware and software updates to devices securely and applies them without disrupting operations.

**Purpose.** It closes vulnerabilities in devices whose exposure lasts as long as they are in service.

**What it includes.** Signed updates verified by the device. Distribution through management platforms or the OT DMZ, not through direct internet access from devices. Testing with suppliers for OT systems, where vendor validation is often required. Staged rollout across stores or lines. Maintenance windows aligned with trading and shifts. Monitoring of firmware versions against known vulnerabilities. Compensating controls, such as tighter conduits, for devices that cannot be patched promptly.

**Why it is needed.** Devices with known, exploitable vulnerabilities remain in service for years when no one owns their updates.

OT patching follows risk, not a calendar. A controller deep in a well-protected zone, with no exploitable path, may reasonably wait for a planned shutdown; an internet-reachable camera recorder may need immediate action. The vulnerability management process of <a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a> should include OT, with service levels adjusted to zone, exposure and the availability of supplier-validated fixes.

<a id="sec_18_4_4"></a>

### 18.4.4 Configuration and Credential Management

**Definition.** Configuration and credential management keeps device settings at secure baselines and replaces default or shared credentials with unique, managed ones.

**Purpose.** It removes the default passwords and drifted settings that attackers exploit most easily.

**What it includes.** Secure configuration baselines per device class. Unique credentials per device, stored in a vault (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Disabled unused services and interfaces, such as remote management protocols and web consoles. Backups of device configurations and controller programs. Detection of configuration changes. Central authentication for device administration where supported.

**Why it is needed.** Default and shared credentials are the most common weakness in IoT and OT devices. Botnets scan the internet for them continuously.

Controller programs deserve the same protection as configurations. A PLC’s program defines how the machinery behaves; an unauthorized change can stop a line or make it unsafe. Keeping versioned copies of programs offline, comparing running programs with approved versions and restricting who can download changes protect both availability and safety.

<a id="sec_18_4_5"></a>

### 18.4.5 End of Life and Decommissioning

**Definition.** End-of-life management plans the replacement of devices before support ends, and decommissioning removes devices securely when they leave service.

**Purpose.** It prevents unsupported devices from accumulating and keeps data and credentials from leaving with retired devices.

**What it includes.** Support end dates recorded in the inventory. Replacement plans aligned with store refits and automation projects. Isolation and compensating controls for devices kept beyond support. Removal of credentials, certificates and network access on decommissioning. Data wiping or destruction of storage (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>). Return, destruction and chain of custody for payment terminals. Removal from inventory and monitoring.

**Why it is needed.** Unsupported devices are the long tail of OT risk. Devices retired without wiping can leak credentials, network details and data.

Replacement planning must start years ahead, because OT replacements are tied to capital budgets and operational disruption. A distribution centre’s control system nearing end of support needs a funded project, not a security exception renewed annually. Reporting unsupported devices by site and business service to operational leaders makes the case for that funding.

**Example.** The reference retailer added a security annex to facilities and logistics tenders, based on <span data-source="etsi-en-303-645">ETSI EN 303 645</span> and IEC 62443-4-2 and requiring a support period of at least seven years, signed updates and no default credentials. New store devices received certificates from the device issuing authority through zero-touch enrolment. Default credentials were found on 340 store and distribution centre devices in the first year, all replaced with vaulted unique credentials. Controller programs in the distribution centres were backed up offline and compared weekly with approved versions.

> [!WARNING]
>
> ### Common Pitfall
>
> Buying devices on features and price alone. A new camera, signage or refrigeration system is chosen by facilities without security requirements, and arrives with default passwords, no update mechanism and a cloud connector to the supplier. Make security requirements a mandatory part of every device tender, weighted in evaluation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a vulnerable device that cannot be patched is handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Accept with compensating controls | Low exposure; supplier fix expected soon | Keeps operations running; requires tighter conduits and monitoring |
> | Isolate in a restricted zone | Device needed but exposure must be minimal | Contains risk; may lose remote management or integrations |
> | Replace early | Exploited vulnerability, no fix and significant exposure | Removes risk; capital cost and operational disruption |

<a id="sec-safety-security"></a>

## 18.5 Safety and Security

In cyber-physical systems, security failures can cause physical harm, and safety mechanisms can be affected by security controls. Architecture must keep safety first and make sure security measures never undermine it. <a href="#fig-18-5">Figure 18.5</a> shows degraded operation of a distribution centre after ransomware.



<a id="fig-18-5"></a>

![Degraded operation of a distribution centre after ransomware](../../assets/diagrams/rendered/ch18-dc-ransomware.png)

*Figure 18.5: Degraded operation of a distribution centre after ransomware*



<a id="sec_18_5_1"></a>

### 18.5.1 The Safety–Security Relationship

**Definition.** The safety–security relationship describes how safety, protecting people and the environment from harm, and security, protecting systems from malicious action, support or conflict with each other in cyber-physical systems.

**Purpose.** Understanding it prevents security controls from creating hazards and ensures that safety analyses consider malicious causes.

**What it includes.** Safety analyses that consider cyber attacks as initiating events, not only random failures. Security controls reviewed for safety impact, such as locking accounts on an HMI used in emergencies. Shared terminology and joint reviews between safety engineers and security architects. Standards that address both, such as <span data-source="iec-62443">IEC 62443</span> alongside functional safety standards. Clear priority for safety when the two conflict.

**Why it is needed.** Safety and security engineering developed separately. Without deliberate integration, each can weaken the other.

The classic conflict is authentication on emergency functions. An operator who must stop a machine immediately cannot wait for multi-factor authentication. The answer is not to weaken authentication everywhere, but to keep emergency stops as hard-wired, independent functions and apply strong authentication to configuration and programming.

<a id="sec_18_5_2"></a>

### 18.5.2 Safety and Life-Safety Systems

**Definition.** Safety and life-safety systems are the systems whose purpose is to prevent harm to people: safety controllers on machinery, emergency stops, fire detection and suppression, emergency lighting and evacuation systems.

**Purpose.** Protecting them preserves the last line of defence against physical harm, whatever happens to other systems.

**What it includes.** Safety controllers separated from control systems, in their own zone with minimal or no network conduits. Hard-wired emergency stops independent of software. Fire and life-safety systems operated by specialist suppliers under their own regulations, isolated from IT. Monitoring connections that are read-only or one-way. Change control for safety functions with safety engineering approval. Regular testing.

**Why it is needed.** Attacks on safety systems in other industries have shown that they are possible targets. Their compromise turns an operational incident into a hazard.

Isolation is the main control. Safety systems should keep working with every network cable unplugged. Where monitoring is needed, such as reporting fire alarm status to a central desk, the connection should be designed so that nothing on the network can change the safety system’s behaviour.

<a id="sec_18_5_3"></a>

### 18.5.3 Fail-Safe and Fail-Secure Design

**Definition.** Fail-safe design ensures that a system moves to a safe state when it fails; fail-secure design ensures that it moves to a secure state. The two can conflict.

**Purpose.** Deciding the failure state of each system in advance avoids unsafe or insecure behaviour during outages and attacks.

**What it includes.** Doors on escape routes that unlock on power or control failure, as building and fire codes require. Stockrooms and cash offices that stay locked. Refrigeration that keeps running locally if its monitoring connection fails, with alarms. Machinery that stops safely when control communication is lost. Payment functions that fail closed for refunds and overrides (<a href="#sec_18_3_5">18.3.5</a>). Documented failure states per system, reviewed with safety and operations.

**Why it is needed.** An attacker who can cause failures can choose the failure state. Designing it deliberately prevents attackers from using failure to unlock doors or stop safety functions.

Food safety is a retail-specific case. Refrigeration controllers and temperature monitoring support legal obligations to keep food within temperature limits and to prove it. A design in which refrigeration keeps running and logging locally, and alerts staff through an independent channel, keeps food safe even if the central monitoring platform is unavailable for days.

<a id="sec_18_5_4"></a>

### 18.5.4 Physical-Consequence Scenarios

**Definition.** Physical-consequence scenarios are risk scenarios in which a cyber event leads to physical effects: operational stoppage, product loss, property damage or harm to people.

**Purpose.** They bring the physical impact of cyber events into the risk analysis of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>.

**What it includes.** Scenarios such as ransomware stopping a distribution centre, manipulation of refrigeration set points, tampering with door controls, and malicious commands to mobile robots. Consequence estimates in operational and financial terms, such as days of store replenishment lost or stock written off. Safety consequences assessed with safety engineers. Links to the important business services and their tolerances. Controls and recovery capabilities per scenario.

**Why it is needed.** Risk analyses built around data breaches underestimate the impact of OT events, which can stop revenue across many stores at once.

Quantifying physical consequences helps decisions. A scenario that estimates three days of lost replenishment across 60 stores, with stock write-offs and lost sales, gives operational leaders a figure to weigh against the cost of OT segmentation and manual fallback. The FAIR approach of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> applies to such scenarios as it does to data breaches.

<a id="sec_18_5_5"></a>

### 18.5.5 OT Incident Response and Manual Operation

**Definition.** OT incident response is the preparation and procedures for responding to cyber incidents affecting cyber-physical systems, including operating manually while systems are restored.

**Purpose.** It keeps operations safe and running during incidents, and ensures that response actions do not cause harm.

**What it includes.** Playbooks agreed with operations and safety, defining who can isolate zones or stop equipment. Manual procedures for critical operations, such as paper-based picking or manual sortation. Offline copies of controller programs, configurations and system images. Recovery priorities by business service. Supplier support agreements for incident response. Exercises that include operations staff. Criteria for safe restart after an incident.

**Why it is needed.** Isolating an OT network during an incident can be the right containment decision or a dangerous one. Without agreed playbooks, responders either hesitate or act unsafely.

Manual operation is the ultimate resilience control. A distribution centre that can pick and dispatch at reduced capacity on paper, and stores that can trade offline, turn a crippling incident into a degraded one. These procedures decay unless exercised, so the reference retailer’s exercise programme, covered in <a href="ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">Chapter 21</a>, included them.

**Example.** The reference retailer separated safety controllers and fire systems from all networks except one-way monitoring connections. Door controllers on escape routes were confirmed to unlock on failure, while stockrooms and cash offices stayed locked. Refrigeration ran and logged locally, with independent alarms to store staff. A physical-consequence scenario for ransomware at the largest distribution centre estimated four days of degraded replenishment for about 70 stores. Manual picking procedures were written for each distribution centre and exercised twice a year with logistics staff.

> [!WARNING]
>
> ### Common Pitfall
>
> Applying IT incident response unchanged to OT. Responders isolate a distribution centre network during an incident without consulting operations, robots stop mid-aisle, and safety procedures are bypassed to clear them. Agree OT playbooks with operations and safety engineers in advance, including who decides isolation and how equipment is brought to a safe state.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how an OT site responds when IT is compromised.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep OT connected and monitor | OT zones well separated; no sign of spread | Operations continue; risk if separation is weaker than believed |
> | Isolate OT at the DMZ and run on local systems | OT can run without IT for a period | Contains spread; orders and status must be handled manually |
> | Stop operations and switch to manual procedures | OT compromise suspected or safety uncertain | Safest; large capacity loss and recovery effort |

<a id="sec-ot-worked-example"></a>

## 18.6 Worked Example — Securing Warehouse Automation

**Context and constraints.** The reference retailer’s largest distribution centre supplied about 70 stores and the online channel. Its automation, installed by an integrator six years earlier, included a high-speed sorter, an automated storage and retrieval system, 60 autonomous mobile robots and a warehouse control system connecting them to the warehouse management system. An assessment found one flat network for automation, office systems and the integrator’s equipment, 27 direct paths from enterprise systems to controllers, 34 shared integrator accounts, HMIs on an unsupported operating system, two remote access tools installed by subcontractors and no offline copies of controller programs. Store replenishment, one of the six important business services, depended on the site. Logistics would accept no more than four hours of planned downtime per change, outside peak season.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-18-3"></a>



Table 18.3: Options considered for securing warehouse automation

| Option | Description | Main drawback |
|:---|:---|:---|
| Bring automation under IT standards | Join OT systems to the corporate domain, endpoint tools and IT patching | Unsafe for controllers; voids integrator support; IT incidents reach OT |
| Air-gap the automation | Disconnect automation from all other networks, with manual data transfer | Operations need continuous order flow; manual transfer is impractical |
| Zones and conduits with target security levels | <span data-source="iec-62443">IEC 62443</span> zones, OT DMZ, brokered flows, sanctioned supplier access, monitoring, offline backups and manual fallback | Requires integrator cooperation, staged migration and ongoing conduit governance |



**Outcome.** The retailer chose zones and conduits, with target SL 2 for supervisory and robot fleet zones and SL 3 for the sorter and storage control zones. The integrator was contracted to implement the design under IEC 62443-2-4 obligations. The site template’s six zones were built behind an OT DMZ: orders from the warehouse management system passed through a message broker in the DMZ, and status flowed back the same way. Industrial firewalls between zones allowed only the protocols and endpoints each conduit required. Safety controllers kept hard-wired emergency stops and lost their network connection to supervisory systems except for one-way status. Integrator access moved to the zero trust supplier gateway with nine named accounts, per-session approval by the site’s shift manager and session recording; the subcontractor tools were removed. HMIs were migrated to a supported operating system with application allow-listing, in a project validated by the integrator. Controller programs and warehouse control system images were backed up offline and compared weekly, and passive monitoring covered every zone. A manual picking procedure was written and exercised.

**Costs and measures.** The work took about eight months, in changes of up to four hours each, and cost about 1.6 million euros, of which about half was integrator effort. Direct paths from enterprise systems to controllers fell from 27 to none. Shared integrator accounts were replaced by nine named accounts. A recovery exercise restored the warehouse control system from offline images in 6 hours, and the manual picking procedure sustained about 35% of normal throughput. An assessment against the target security levels found two gaps in the robot fleet’s wireless authentication, scheduled for the fleet’s next software release.

**Failure scenario.** Four months after the migration, the IT endpoint management team extended an operating system update policy to a device group whose membership rule matched the new HMIs by name. The HMIs installed the update and restarted during a shift, and the sorter stopped for about 50 minutes while operators restored the HMIs and the integrator confirmed the sorter could restart safely. The retailer excluded all OT assets from IT management tooling by default, through a separate management domain with its own policies, required integrator validation and an agreed window for every OT update, and added a weekly check that no IT policy targeted devices in OT zones.

> [!NOTE]
>
> ### Review Checklist — Operational Technology, Stores and IoT
>
> - □ Cyber-physical devices in stores and distribution centres are inventoried through passive discovery, with owners and suppliers.
> - □ OT zones and conduits follow IEC 62443, with target security levels, an OT DMZ and no direct IT-to-control paths.
> - □ Supplier remote access uses one sanctioned, approved and recorded path, and shadow access tools are removed.
> - □ Store payments use semi-integrated, PTS-approved terminals with validated <span data-source="pci-p2pe">P2PE</span>, operated as the instruction manual requires.
> - □ Device tenders require identity, signed updates, no default credentials and a declared support period.
> - □ Safety systems are independent of networks, and failure states are designed with safety and operations.
> - □ OT playbooks, offline backups and manual procedures are agreed with operations and exercised.

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- Retail OT and IoT are present in every store, distribution centre and vehicle, and knowing what the estate contains is the starting point.
- The central control for cyber-physical systems is separation into zones joined by controlled conduits, as <span data-source="iec-62443">IEC 62443</span> formalizes.
- The checkout carries the strictest compliance obligations of any store system, and payment integration choices decide how much of it is in scope.
- Connected devices are secure only if they can be identified, configured, updated and retired over lives that may span a decade, and most of this is decided at purchase.
- Security failures in cyber-physical systems can cause physical harm, so safety comes first and security measures must never undermine it.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  What are the trade-offs of supplier records, passive discovery and selective active queries for discovering OT assets (<a href="#sec-cyber-physical-retail">Section 18.1</a>)?
2.  When should a critical OT zone use a one-way gateway rather than brokered two-way flows through the OT DMZ (<a href="#sec-zones-conduits">Section 18.2</a>)?
3.  How does semi-integrated payment with validated <span data-source="pci-p2pe">P2PE</span> change the scope of the till compared with full integration (<a href="#sec-pos-payment-terminals">Section 18.3</a>)?
4.  How should a vulnerable device that cannot be patched be handled (<a href="#sec-device-lifecycle">Section 18.4</a>)?
5.  In securing warehouse automation, how did an IT update policy stop the sorter, and which separation between IT and OT management followed (<a href="#sec-ot-worked-example">Section 18.6</a>)?

<a id="sec_18_8"></a>

## 18.8 Further Reading

<!-- library:further-reading ch18 -->

- International Electrotechnical Commission. *IEC 62443, Security for industrial automation and control systems* (series). IEC, current parts.
- Stouffer, K. et al. *Guide to Operational Technology (OT) Security*. NIST Special Publication 800-82 Revision 3, 2023.
- PCI Security Standards Council. *PIN Transaction Security (PTS) Point of Interaction (POI) Modular Security Requirements*. PCI SSC, current version.
- PCI Security Standards Council. *Point-to-Point Encryption (P2PE) Standard*. PCI SSC, current version.
- PCI Security Standards Council. *Mobile Payments on COTS (MPoC) Standard*. PCI SSC, current version.
- European Telecommunications Standards Institute. *ETSI EN 303 645: Cyber Security for Consumer Internet of Things — Baseline Requirements*. ETSI, current version.
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act).

<!-- /library -->

---

← [17. Application and API Security Architecture](ch17-application-and-api-security.md) · [Contents](../../README.md) · [19. Third-Party and Ecosystem Security](ch19-third-party-and-ecosystem-security.md) →
