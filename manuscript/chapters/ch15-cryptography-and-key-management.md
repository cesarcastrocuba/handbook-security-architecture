← [14. Data Security Architecture](ch14-data-security-architecture.md) · [Contents](../../README.md) · [16. Privacy Engineering Architecture](ch16-privacy-engineering-architecture.md) →

<a id="sec-cryptography-key-management"></a>

# 15. Cryptography and Key Management

Cryptography underpins almost every control in this book. Authentication relies on signatures, tokens on keys, networks on TLS, data protection on encryption and software integrity on code signing. Its algorithms are rarely broken; what fails is everything around them. Keys are stored next to the data they protect, certificates expire unnoticed, deprecated protocols linger for compatibility, and nobody knows which systems use which algorithms. Now the arrival of quantum computers capable of breaking public-key cryptography, expected within the planning horizon of many systems built today, turns that ignorance into a strategic risk. Cryptography and key management architecture knows where cryptography is used, standardizes how it is used, protects and governs keys through their lifecycle, designs the public key infrastructure, and plans the migration to post-quantum algorithms. The *Solutions Architecture Handbook* covers cryptography, keys and secrets for one solution in [Section 13.4.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_4_2) and the key management lifecycle in [Section 13.4.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_4_5); the *Software Architecture Handbook* covers using cryptography correctly in code in [Section 18.5.2](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec_18_5_2). <a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a> covered certificates for workloads, and <a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a> the encryption of data; this chapter covers the cryptographic foundation beneath both.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can list which algorithms, protocols and key lengths the organization’s systems use.
> - Keys are generated, stored and rotated differently in every team, some of them in configuration files.
> - Certificate expiry still causes outages, or the private PKI was set up years ago and never reviewed.
> - The board or a regulator has asked about the organization’s plan for post-quantum cryptography.
> - Cryptographic exceptions for legacy systems have no owner and no end date.

> [!TIP]
>
> ### Key Takeaway
>
> Build and maintain a cryptographic inventory; approve a short list of algorithms, parameters and libraries and make them easy to use; hold keys in managed services and hardware security modules with clear custody; design the PKI for automation and compromise recovery; and start the post-quantum migration now, with hybrid deployments where data must stay confidential for years, because the systems that must be replaced take longest to change.

<a id="sec-crypto-inventory-agility"></a>

## 15.1 Cryptographic Inventory and Agility

An organization cannot manage cryptography it cannot see. The inventory shows where cryptography is used; agility makes it possible to change it without redesigning every system. <a href="#fig-15-1">Figure 15.1</a> shows the path from cryptographic discovery to agility.



<a id="fig-15-1"></a>

![From cryptographic discovery to agility](../../assets/diagrams/rendered/ch15-crypto-inventory.png)

*Figure 15.1: From cryptographic discovery to agility*



<a id="sec_15_1_1"></a>

### 15.1.1 Cryptographic Inventory

**Definition.** A cryptographic inventory is a maintained record of the cryptographic assets in use — algorithms, protocols, keys, certificates, libraries and hardware modules — and the systems, data and business services that depend on them.

**Purpose.** It makes cryptographic risk visible and gives every change, from a deprecated cipher to a post-quantum migration, a starting point.

**What it includes.** Certificates from certificate lifecycle tools and network scans. Keys from key management services and hardware security modules. Protocols and cipher suites observed in network traffic and endpoint configuration. Libraries and algorithms found by software composition analysis and code scanning, often recorded as a cryptographic bill of materials. Cryptography embedded in supplier products, devices and SaaS services, from supplier declarations. Links to data classification, data lifetime and important business services.

**Why it is needed.** Cryptography is spread across thousands of components, most of them invisible to architects. Without an inventory, a deprecated algorithm or a compromised certificate authority triggers weeks of searching instead of a planned response.

Completeness is never achieved in one pass. A practical inventory combines automatic sources — network scans, certificate tools, key services, code analysis — with questionnaires for suppliers and owners of systems that cannot be scanned. It should start with the important business services and the long-lived data, which matter most for post-quantum planning (<a href="#sec-post-quantum-migration">15.4</a>), and expand from there.

<a id="sec_15_1_2"></a>

### 15.1.2 Approved Algorithms and Parameters

**Definition.** An approved algorithm list states which cryptographic algorithms, modes, key sizes and parameters may be used for each purpose, and which are deprecated or disallowed.

**Purpose.** It keeps teams from choosing weak or inappropriate cryptography and simplifies review.

**What it includes.** Approved choices per purpose: symmetric encryption such as AES with 256-bit keys in authenticated modes such as GCM; hashing with SHA-2 or SHA-3; key exchange and signatures with elliptic curves or RSA of adequate size, and their post-quantum successors as they become available; password hashing with memory-hard functions. Deprecated and disallowed algorithms, such as SHA-1 for signatures, 3DES and RSA keys below 2,048 bits, with dates. Alignment with <span data-source="nist-sp-800-131ar2">NIST SP 800-131A</span> and national guidance. Review at least yearly.

An approved list states one choice per purpose and names what is no longer allowed, as the table shows.

<a id="tbl-15-1"></a>



Table 15.1: An approved cryptographic algorithm list by purpose

| Purpose | Approved | Deprecated or disallowed |
|:---|:---|:---|
| Symmetric encryption | AES with 256-bit keys in authenticated modes such as GCM | 3DES |
| Hashing | SHA-2 or SHA-3 | SHA-1 for signatures |
| Key exchange and signatures | Elliptic curves or RSA of adequate size, moving to post-quantum successors | RSA keys below 2,048 bits |
| Password storage | Memory-hard password hashing functions | Fast general-purpose hashes |



**Why it is needed.** Cryptographic libraries offer dozens of options, many unsafe. A short approved list turns an expert decision into a default.

The list should name purposes rather than only algorithms. Developers rarely need to choose between modes of operation; they need to encrypt a record, sign a message or hash a password. Publishing approved, tested ways to do each task — ideally as wrappers in the paved roads of <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a> — prevents more mistakes than a table of key sizes.

<a id="sec_15_1_3"></a>

### 15.1.3 Protocol Profiles

**Definition.** Protocol profiles define the approved versions, cipher suites, key exchange groups and certificate requirements for protocols such as TLS, SSH, IPsec and secure email.

**Purpose.** They make secure configuration of protocols consistent across load balancers, gateways, servers, clients and devices.

**What it includes.** TLS 1.3 as the default and TLS 1.2 with forward-secret, authenticated cipher suites where needed. Disabled legacy versions and suites. Approved key exchange groups, including hybrid post-quantum groups as they are adopted. Certificate key types and signature algorithms. Separate profiles for public, internal and legacy-compatibility endpoints. Profiles expressed as configuration templates and checked by posture management and external scans.

**Why it is needed.** Protocol configuration is where most cryptographic weaknesses appear in practice: old TLS versions left on for one client, weak suites enabled by default, SSH keys of decades-old types.

A legacy-compatibility profile is better than silent exceptions. Payment terminals, store devices and supplier systems may support only older options. Grouping them on dedicated endpoints with a documented legacy profile, monitored and time-limited, keeps the main profile strong and makes the remaining risk visible.

<a id="sec_15_1_4"></a>

### 15.1.4 Cryptographic Agility

**Definition.** Cryptographic agility is the ability to change algorithms, parameters, keys and providers in a system without significant redesign.

**Purpose.** It lets the organization respond to broken algorithms, new standards and compromised keys quickly and cheaply.

**What it includes.** Algorithms and parameters configured rather than hard-coded. Protocols and data formats that identify the algorithm used, so old and new can coexist. Abstraction through cryptographic services and libraries rather than direct calls to primitives. Keys with identifiers and versions, so that rotation does not break decryption of old data. Capacity for larger keys, signatures and ciphertexts in storage fields, messages and network packets. Tests that exercise algorithm changes.

**Why it is needed.** Every major algorithm transition, from DES to AES or SHA-1 to SHA-2, took organizations a decade or more, mostly because algorithms were embedded in code, formats and hardware. Post-quantum algorithms will demand the next such transition.

Size is the overlooked dimension of agility. Post-quantum signatures and keys are much larger than their elliptic-curve equivalents; a database column, a token header or a device protocol sized for a 64-byte signature cannot hold one of several kilobytes. Architects should check size assumptions in formats and protocols now, as part of normal design reviews.

<a id="sec_15_1_5"></a>

### 15.1.5 Libraries and Validated Modules

**Definition.** Cryptographic libraries and modules are the software and hardware components that implement algorithms; validated modules have been tested against a standard such as <span data-source="fips-140-3">FIPS 140-3</span>.

**Purpose.** They ensure that cryptography is implemented correctly and that the organization can demonstrate it.

**What it includes.** A short list of approved libraries per language and platform, maintained and patched. Use of platform and cloud provider cryptography where appropriate. Validated modules for regulated uses, with their validation certificates recorded. Prohibition of custom implementations of primitives. Tracking of library versions in software bills of materials. Hardware modules for keys whose compromise would be severe (<a href="#sec_15_2_2">15.2.2</a>).

**Why it is needed.** Implementing cryptography is notoriously hard. Side channels, padding errors and poor randomness have broken correct algorithms many times.

Validation is a requirement for some contexts, such as government customers and certain payment functions, not a general measure of quality. A validated module used incorrectly is still insecure, and validation lags behind new algorithms and library versions. The architecture should require validated modules where regulation or contracts demand them and well-maintained, widely reviewed libraries everywhere else.

**Example.** The reference retailer built its first cryptographic inventory from certificate lifecycle tools, cloud key services, network scans of TLS endpoints and software composition analysis. It found about 38,000 certificates, 1,260 keys in cloud key services, 14 TLS configurations on public endpoints and 4 versions of a deprecated library in 23 applications. Supplier questionnaires covered payment terminals, handhelds and the 12 largest SaaS services. The security architects published approved algorithms by purpose, two TLS profiles plus one legacy profile for store devices, and approved libraries for its four main languages.

> [!WARNING]
>
> ### Common Pitfall
>
> An inventory built once for an audit. A consultant produces a spreadsheet of algorithms and certificates, it is filed with the evidence, and it is out of date within months. Build the inventory from automatic sources that refresh continuously, and use it in design reviews and change planning.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how teams consume cryptography.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Approved libraries used directly | Experienced teams; few, well-reviewed uses | Flexible; inconsistent usage and harder agility |
> | Wrappers and paved-road components | Many teams with common needs such as encrypting fields or signing | Consistent and agile; wrappers must be maintained |
> | Central cryptographic services through APIs | Keys must never leave a controlled service | Strong key protection and audit; latency and dependency on the service |

<a id="sec-key-management-architecture"></a>

## 15.2 Key Management Architecture

Cryptography is only as strong as the protection of its keys. Key management architecture decides where keys live, how they are organized, who can use and administer them, and how they are created, rotated, recovered and destroyed. <a href="#fig-15-2">Figure 15.2</a> shows a key hierarchy with envelope encryption and escrow.



<a id="fig-15-2"></a>

![A key hierarchy with envelope encryption and escrow](../../assets/diagrams/rendered/ch15-key-hierarchy.png)

*Figure 15.2: A key hierarchy with envelope encryption and escrow*



<a id="sec_15_2_1"></a>

### 15.2.1 Key Hierarchy

**Definition.** A key hierarchy organizes keys in layers, in which higher-level keys protect lower-level keys and only the top keys need the strongest physical protection.

**Purpose.** It limits how many keys require hardware protection and ceremonies, while allowing many keys to be used close to the data.

**What it includes.** Root or master keys held in hardware security modules. Key encryption keys in key management services, protected by the roots. Data encryption keys used by applications and storage, wrapped by key encryption keys (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Separate hierarchies for production, non-production, backup and payment environments. Separate keys per purpose, so that an encryption key is never used for signing. Documentation of which key protects which.

**Why it is needed.** Protecting every key in hardware is impractical, and protecting none of them is unsafe. A hierarchy concentrates protection where it matters.

Separating hierarchies by environment and purpose is the most important design choice. A backup hierarchy independent of production means that an attacker who compromises production keys cannot read or destroy backups. A payment hierarchy in dedicated hardware keeps card-related keys under the strictest controls without imposing them on everything else.

<a id="sec_15_2_2"></a>

### 15.2.2 Key Management Services and Hardware Security Modules

**Definition.** Key management services (KMS) provide APIs for creating, using and governing keys; hardware security modules (HSMs) are tamper-resistant devices that generate and use keys without exposing them.

**Purpose.** They keep keys out of application memory, configuration and code, and enforce policies on their use.

**What it includes.** Cloud provider key services, usually backed by provider HSMs, for most cloud workloads. Dedicated or single-tenant HSMs for keys that require exclusive control, such as payment keys and certificate authority keys. External key managers for keys that must stay outside a provider (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Payment HSMs for card-processing functions where required. Identity-based policies on key use. Logging of every key operation. High availability across zones and regions.

**Why it is needed.** Keys in files, environment variables or databases are copied with them. Managed key services make the secure option the easy one and provide the audit trail regulators expect.

Most organizations need a small set of key services rather than one. A cloud key service per provider for general use, a dedicated HSM cluster for the most sensitive keys, and perhaps an external key manager for a narrow set of data cover most needs. The architecture should define which keys belong where, so that teams do not request a dedicated HSM for convenience or place a certificate authority key in a general key service.

<a id="sec_15_2_3"></a>

### 15.2.3 Key Lifecycle and Cryptoperiods

**Definition.** The key lifecycle covers the states of a key from generation through activation, use, rotation, suspension and destruction; a cryptoperiod is the time a key may be used for a purpose.

**Purpose.** It limits the amount of data and the time exposed if a key is compromised.

**What it includes.** Generation with approved random sources, inside the key service where possible. Distribution without exposing key material. Activation and expiry dates. Cryptoperiods per key type, following <span data-source="nist-sp-800-57p1">NIST SP 800-57 Part 1</span>. Automatic rotation for keys that support it, with old versions kept for decryption only. Re-encryption or re-wrapping strategies. Suspension and revocation on suspected compromise. Records of state changes.

**Why it is needed.** Keys used for years accumulate exposure: more data encrypted, more copies, more people who once had access. Defined cryptoperiods and automatic rotation keep that exposure bounded.

Rotation means different things for different keys. Rotating a key encryption key in an envelope scheme is cheap, because only data keys are re-wrapped. Rotating a signing key requires distributing the new public key to every verifier. Rotating a key that encrypts large archives may require re-encryption that takes weeks. Lifecycle design should state, per key type, what rotation involves and how compromise would be handled.

<a id="sec_15_2_4"></a>

### 15.2.4 Custody, Separation of Duties and Key Ceremonies

**Definition.** Key custody defines who can administer, use and recover keys; key ceremonies are formal, witnessed procedures for operations on the most sensitive keys.

**Purpose.** They ensure that no single person can misuse or destroy critical keys, and that sensitive operations are trustworthy.

**What it includes.** Separation between key administrators, who manage policies, and key users, who are usually workloads. Split knowledge and dual control for root keys, with key shares held by several custodians. Ceremonies for generating certificate authority roots, initializing HSMs and recovering keys, with scripts, witnesses and recorded evidence. Background checks and training for custodians. Succession plans when custodians leave.

**Why it is needed.** The holders of root and master keys can undermine every control that depends on them. Custody rules protect against both insiders and coercion.

Ceremonies are rare, so they are often forgotten. A root key generated years ago by people who have since left, with key shares in envelopes nobody can find, is a recovery failure waiting to happen. Rehearsing recovery, reviewing custodians yearly and storing ceremony records with the key inventory keep the arrangement alive.

<a id="sec_15_2_5"></a>

### 15.2.5 Destruction, Escrow and Recovery

**Definition.** Key destruction makes key material permanently unusable; escrow and recovery keep copies of keys that must not be lost and define how they are restored.

**Purpose.** They balance two risks: keys that outlive their purpose, and keys whose loss destroys data.

**What it includes.** Destruction schedules aligned with data retention, so that expired data becomes unreadable. Crypto-shredding of tenant or customer keys to support deletion (<a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a>). Waiting periods before deletion in key services to allow recovery from mistakes. Escrow for keys that protect long-lived data, held under separate custody. Recovery procedures tested in isolated environments. Evidence of destruction for audits.

**Why it is needed.** Keys kept forever keep old data readable forever. Keys destroyed by mistake make data unrecoverable, including backups.

Not every key should be escrowed. Session keys and keys for short-lived data need no copies, and escrowing signing keys weakens non-repudiation. Escrow belongs to keys protecting data the organization must be able to read for years, such as archives and backups, and its copies need the same protection as the originals.

**Example.** The reference retailer kept general keys in its primary cloud provider’s key service, with separate hierarchies for production, non-production and backup; the payment-related accounts used a hierarchy in dedicated hardware. A dedicated HSM cluster held the private certificate authority keys, the identity provider’s signing keys and the keys of the tokenization interface. Customer-managed keys rotated yearly, and data keys were re-wrapped automatically. Root key shares were split among five custodians, any three of whom could act, and a recovery ceremony was rehearsed every year.

> [!WARNING]
>
> ### Common Pitfall
>
> Key administrators who can also use the keys. The same cloud administrators who manage key policies can grant themselves decrypt permission and read any data. Separate key administration from key use, require approval for policy changes on sensitive keys, and alert on any person who uses a data key.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where a class of keys is held.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud provider key service | General workload and data keys in that provider | Simple, integrated, audited; provider operates the hardware |
> | Dedicated or single-tenant HSM | Certificate authority, payment and identity signing keys | Exclusive control and strongest assurance; cost and operational effort |
> | External key manager | Keys that must stay outside the provider for legal or contractual reasons | Independence from the provider; availability and latency dependency |

<a id="sec-pki-design"></a>

## 15.3 Public Key Infrastructure Design

Public key infrastructure binds keys to identities through certificates. <a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a> covered certificates for workloads and their automation; this section covers the design of the infrastructure itself: hierarchy, policies, revocation, public certificates and recovery from compromise. <a href="#fig-15-3">Figure 15.3</a> shows a PKI hierarchy with automated enrolment.



<a id="fig-15-3"></a>

![A PKI hierarchy with automated enrolment](../../assets/diagrams/rendered/ch15-pki.png)

*Figure 15.3: A PKI hierarchy with automated enrolment*



<a id="sec_15_3_1"></a>

### 15.3.1 Hierarchy and Trust Domains

**Definition.** A PKI hierarchy arranges certificate authorities in levels, typically an offline root and online issuing authorities, and trust domains separate hierarchies whose certificates should not be trusted for each other’s purposes.

**Purpose.** It protects the root of trust while allowing high-volume issuance, and limits the impact of a compromised authority.

**What it includes.** An offline root, powered on only for ceremonies. Issuing authorities per purpose, such as workloads, devices, users and code signing. Name constraints and extended key usage restrictions on issuing authorities. Separate hierarchies for domains that must not cross-trust, such as payment devices or partner integrations. Trust stores per platform that contain only the roots each needs. Documentation of who relies on which hierarchy.

**Why it is needed.** A single online authority issuing every kind of certificate means one compromise undermines everything. Separation and constraints contain failures.

Trust stores deserve as much attention as authorities. A device that trusts every root in a default operating system store, plus three internal roots added over the years, can be fooled by any of them. Each platform should trust only the roots it needs, and internal roots should be removed from places where they are not used.

<a id="sec_15_3_2"></a>

### 15.3.2 Certificate Policies and Profiles

**Definition.** A certificate policy states the rules under which certificates are issued and used; certificate profiles define the fields, extensions, key types and lifetimes of each kind of certificate.

**Purpose.** They make issuance consistent and tell relying parties what a certificate does and does not assert.

**What it includes.** A certificate policy and practice statement for each hierarchy, scaled to its importance. Registration and validation rules per certificate type. Profiles with key algorithms, key usage, subject naming, subject alternative names and lifetimes. Short lifetimes for automated certificates. Rules for wildcard certificates and private key storage. Review of profiles as algorithms change.

**Why it is needed.** Certificates issued without clear rules end up with long lifetimes, wildcard names, weak keys and unclear owners, each a source of outages or misuse.

Formality should match the stakes. A public certification authority needs a full practice statement audited against external requirements. An internal workload hierarchy needs a concise policy, automated issuance rules and profiles in code. Writing a fifty-page practice statement for workload certificates that live a day adds paperwork without assurance.

<a id="sec_15_3_3"></a>

### 15.3.3 Revocation and Certificate Status

**Definition.** Revocation invalidates a certificate before its expiry, and certificate status services tell relying parties whether a certificate has been revoked.

**Purpose.** They allow the organization to stop trust in a compromised or misissued certificate.

**What it includes.** Certificate revocation lists published at defined intervals. Online status services where relying parties use them. Revocation procedures with clear triggers, such as key compromise or device loss. Relying parties configured to check status, with defined behaviour when status is unavailable. Short-lived certificates as an alternative to revocation. Monitoring of revocation list freshness.

**Why it is needed.** Without working revocation, a stolen key remains trusted until its certificate expires, which may be months or years.

Revocation has always worked poorly in practice. Clients skip checks, status services become availability dependencies, and lists grow large. The public ecosystem has shifted towards short lifetimes and revocation lists rather than online status checks. Internally, short-lived certificates of hours or days, as in <a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>, are often more effective than revocation: a compromised certificate expires before most attackers can use it.

<a id="sec_15_3_4"></a>

### 15.3.4 Public Certificates and Shrinking Lifetimes

**Definition.** Public certificates are issued by publicly trusted certification authorities for internet-facing services, under rules set by the CA/Browser Forum and browser root programmes.

**Purpose.** They let customers, partners and their software trust the organization’s public services.

**What it includes.** A small number of approved public authorities. Automated issuance and renewal through ACME. Certification authority authorization records in DNS restricting which authorities may issue. Monitoring of certificate transparency logs for unexpected certificates. Preparation for lifetimes that are falling in stages, from 398 days to 200 days in March 2026, 100 days in 2027 and 47 days in 2029, with domain validation reuse shortening in parallel. Inventory of certificates installed on appliances that cannot automate.

**Why it is needed.** Manual renewal at yearly intervals was already a common cause of outages. At 47 days, manual renewal is no longer viable.

Appliances are the hard cases. Load balancers, payment gateways, store devices and supplier-managed systems often lack automation. Terminating public TLS on automated edge services and using internal certificates behind them reduces the number of systems that hold public certificates. Where that is not possible, the appliance should be on a replacement or integration plan.

<a id="sec_15_3_5"></a>

### 15.3.5 Compromise Recovery and Root Rollover

**Definition.** Compromise recovery restores trust after a certificate authority key is compromised or an authority must be distrusted; root rollover replaces a root before its expiry or for algorithm change.

**Purpose.** It ensures that the organization can replace a trust anchor without a prolonged outage.

**What it includes.** Documented response plans for issuing authority and root compromise. Ability to issue replacement certificates for every relying system quickly, which depends on automation. Distribution of new roots to trust stores across platforms and devices in advance. Cross-signing during transitions. Rehearsals of issuing authority replacement. Root lifetimes and planned rollover dates recorded in the inventory.

**Why it is needed.** A root that expires or must be distrusted can break every system that relies on it at once. Devices with trust stores that cannot be updated may need replacement.

Root rollover will also be the main event in the post-quantum migration of PKI. Distributing a new root with a post-quantum algorithm to every device, browser and server that must trust it takes years for embedded devices. Planning the next root generation now, and checking that devices can receive new trust anchors through updates, avoids being stranded.

**Example.** The reference retailer’s private PKI used an offline root and three issuing authorities, for workloads, devices and users, with keys in its dedicated HSMs (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). A fourth, separately rooted hierarchy served code signing for handheld and terminal software, with roots generated in a witnessed ceremony. Certification authority authorization records restricted public issuance to two authorities, and transparency monitoring found three certificates issued by a marketing agency for campaign subdomains, which were revoked and moved to automated issuance. Public certificates were renewed through ACME ahead of the 200-day limit, with 19 appliances on a replacement plan.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming revocation will save you. A device certificate is reported stolen, it is revoked, and the gateway that should reject it never checks revocation. Test that relying parties actually enforce status, and prefer short lifetimes where clients cannot check reliably.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a private certificate authority is operated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud provider private CA service | Workloads mostly in one provider; automation matters most | Managed and integrated; ties trust to one provider |
> | Self-operated CA with dedicated HSMs | Multiple environments, devices and strict custody requirements | Full control; requires PKI skills, ceremonies and operations |
> | Managed PKI from a specialist provider | Little in-house PKI expertise; devices across many sites | Expertise and service levels; dependency on the provider’s practices |

<a id="sec-post-quantum-migration"></a>

## 15.4 Post-Quantum Migration

A large, fault-tolerant quantum computer would break the public-key algorithms on which today’s key exchange and signatures rely. Nobody knows when one will exist, but standards for replacements are published, regulators have set dates, and some data encrypted today must stay confidential beyond those dates. Post-quantum migration is a multi-year programme, and its first steps are architectural.

<a id="sec_15_4_1"></a>

### 15.4.1 The Quantum Threat and Harvest Now, Decrypt Later

**Definition.** The quantum threat is the risk that a cryptographically relevant quantum computer breaks RSA, elliptic-curve and finite-field Diffie-Hellman cryptography; “harvest now, decrypt later” is the capture of encrypted traffic today for decryption once such a computer exists.

**Purpose.** Understanding the threat lets architects decide what must change first and what can wait.

**What it includes.** Public-key key exchange and signatures, which are broken by Shor’s algorithm. Symmetric encryption and hashing, which are weakened only modestly by Grover’s algorithm and remain adequate with 256-bit keys and current hash functions. Harvest-now-decrypt-later risk for confidentiality of recorded traffic and stolen ciphertext. Forgery risk for signatures, which matters from the day a quantum computer exists, especially for long-lived roots and firmware signing keys.

**Why it is needed.** Without a clear threat model, post-quantum work either starts too late or tries to replace everything at once.

The two risks lead to different priorities. Confidentiality of long-lived data is threatened today, because traffic recorded now can be decrypted later; key exchange protecting such data should move first. Signatures are threatened only once a quantum computer exists, but the systems that rely on long-lived signing keys — device firmware, roots of trust, code signing — take the longest to change, so their planning must start early.

<a id="sec_15_4_2"></a>

### 15.4.2 Post-Quantum Standards

**Definition.** Post-quantum cryptography consists of algorithms believed to resist attacks by quantum computers and running on today’s computers; NIST has published the first standards for them.

**Purpose.** Standard algorithms give suppliers and organizations a common target for migration.

**What it includes.** <span data-source="fips-203">FIPS 203</span>, ML-KEM, a lattice-based key encapsulation mechanism for key establishment. <span data-source="fips-204">FIPS 204</span>, ML-DSA, a lattice-based signature scheme for general use. <span data-source="fips-205">FIPS 205</span>, SLH-DSA, a hash-based signature scheme with conservative security assumptions and large signatures. FN-DSA, a compact lattice signature being standardized as FIPS 206, and HQC, a code-based key encapsulation mechanism selected in 2025 as a backup to ML-KEM. Stateful hash-based signatures for firmware signing. Protocol specifications from the IETF for TLS, certificates and other uses.

The standardized and selected algorithms differ in purpose and trade-offs, as the table summarizes.

<a id="tbl-15-2"></a>



Table 15.2: Post-quantum algorithms standardized and selected

| Algorithm | Standard | Purpose | Notable trait |
|:---|:---|:---|:---|
| ML-KEM | FIPS 203 | Key establishment | Lattice-based; the main replacement for key exchange |
| ML-DSA | FIPS 204 | General-purpose signatures | Lattice-based |
| SLH-DSA | FIPS 205 | Signatures | Hash-based; conservative assumptions, large signatures |
| FN-DSA | FIPS 206 (in progress) | Signatures | Compact lattice signatures |
| HQC | Selected in 2025 | Key establishment | Code-based backup to ML-KEM |
| Stateful hash-based signatures | Separate specifications | Firmware signing | Requires careful state management |



**Why it is needed.** Algorithm choice affects performance, sizes and interoperability for decades. Standards reduce the risk of choosing an algorithm that is later broken or unsupported.

Diversity of assumptions is the reason for several algorithms. ML-KEM and ML-DSA rest on lattice problems; SLH-DSA rests only on hash functions; HQC on coding theory. An organization signing firmware for devices that will be in service for fifteen years may prefer the conservative assumptions of hash-based signatures despite their size, while general TLS uses ML-KEM for performance.

<a id="sec_15_4_3"></a>

### 15.4.3 Hybrid Deployment

**Definition.** Hybrid deployment combines a classical algorithm and a post-quantum algorithm, so that the result is secure as long as either remains unbroken.

**Purpose.** It protects against quantum attackers while hedging against undiscovered weaknesses in the newer algorithms.

**What it includes.** Hybrid key exchange in TLS, such as combining X25519 with ML-KEM-768, already supported by major browsers, content delivery networks and libraries. Hybrid or composite signatures and certificates as standards mature. Dual signing of firmware and software with classical and post-quantum signatures. Testing for larger handshakes and messages across networks and middleboxes. Fallback to classical algorithms during transition, with monitoring of its use.

**Why it is needed.** Post-quantum algorithms are newer and less studied than their classical predecessors. Hybrid modes let organizations gain protection now without betting everything on them.

Hybrid key exchange is the most practical first step for most organizations. Enabling it on public edge services protects customer traffic against harvest-now-decrypt-later attacks with modest cost, since much of the client population already supports it. Internally, service meshes and TLS-terminating gateways can adopt it once their libraries do. The larger key shares can break older clients and middleboxes, so rollout must be staged and monitored.

<a id="sec_15_4_4"></a>

### 15.4.4 Prioritization

**Definition.** Post-quantum prioritization ranks systems for migration by the lifetime of the data they protect, the lifetime of the systems themselves and the difficulty of change.

**Purpose.** It focuses limited effort on the systems where delay creates the most risk.

**What it includes.** Mosca’s inequality as a framing: if the time data must stay secret plus the time needed to migrate exceeds the time until a quantum computer exists, the data is already at risk. Data shelf life from classification and retention rules (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). System lifetime, especially for devices, hardware and embedded software. Dependence on suppliers. Exposure of traffic to interception. Business importance from the services catalogue.

**Why it is needed.** An organization cannot migrate everything at once, and the cheapest migrations are those aligned with planned replacements.

Long-lived systems are the trap. A payment terminal or handheld bought in 2027 may stay in service until 2034, and its firmware signing roots and supported algorithms are fixed at purchase. Procurement requirements for post-quantum readiness, including updatable trust anchors and support for standard algorithms, are among the most effective actions available today.

<a id="sec_15_4_5"></a>

### 15.4.5 Timelines and Supplier Readiness

**Definition.** Migration timelines are the dates by which regulators, standards bodies and customers expect quantum-vulnerable algorithms to be replaced; supplier readiness is the ability of products and services to support the replacements.

**Purpose.** They set the external constraints within which the migration plan must fit.

**What it includes.** NIST IR 8547, finalized in 2026, which deprecates quantum-vulnerable public-key algorithms after 2030 and disallows them after 2035. The European Union’s coordinated roadmap, published in 2025, which asks member states and operators to begin migration by the end of 2026, protect high-risk use cases by the end of 2030 and complete as much as feasible by 2035. Sector and national guidance. Supplier roadmaps and contractual commitments. Tracking of supplier readiness in the inventory.

**Why it is needed.** Most cryptography in an enterprise sits inside products it buys. The migration depends on suppliers, and their roadmaps must be known and influenced early.

Supplier engagement should be specific. Asking “are you quantum-safe?” invites marketing answers. Asking which algorithms each product supports today, when hybrid key exchange and post-quantum signatures will be available, whether trust anchors can be updated in the field and how customers will be migrated produces answers that can be planned against.

**Example.** The reference retailer’s board risk committee asked for a post-quantum position in its second year. The security architects mapped the inventory against data shelf life and system lifetime. Customer and order data had retention up to 10 years, the employee-records archive longer, and payment terminals and handhelds had planned lifetimes of 7 and 5 years. Public edge services and the content delivery network already supported hybrid key exchange, which was enabled for customer traffic. Post-quantum requirements were added to procurement for terminals, handhelds, network equipment and SaaS services, and 31 strategic suppliers were asked for roadmaps.

> [!WARNING]
>
> ### Common Pitfall
>
> Waiting for the dates to approach. The migration is treated as a problem for the 2030s, while devices with fixed algorithms and non-updatable roots continue to be bought. By the time the programme starts, much of the estate cannot be migrated without early replacement. Add readiness requirements to procurement now.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to adopt post-quantum key exchange on a channel.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Wait for default support in products | Short-lived data; low exposure to interception | No effort now; harvest-now-decrypt-later risk accumulates |
> | Hybrid key exchange | Public traffic and channels carrying long-lived confidential data | Quantum protection with classical hedge; larger handshakes, compatibility testing |
> | Post-quantum only | Specific mandates require it, after hybrid experience | Removes classical dependency; no hedge against new algorithm weaknesses |

<a id="sec-cryptographic-governance"></a>

## 15.5 Cryptographic Governance

Cryptography touches every team but belongs to none. Governance gives it policy, ownership, a route for exceptions, monitoring and evidence for regulators, so that decisions about algorithms and keys are made once and applied everywhere. <a href="#fig-15-4">Figure 15.4</a> shows cryptographic governance from policy to evidence.



<a id="fig-15-4"></a>

![Cryptographic governance from policy to evidence](../../assets/diagrams/rendered/ch15-crypto-governance.png)

*Figure 15.4: Cryptographic governance from policy to evidence*



<a id="sec_15_5_1"></a>

### 15.5.1 Cryptographic Policy and Standards

**Definition.** A cryptographic policy states the organization’s rules for using cryptography and managing keys, supported by standards for algorithms, protocols, key management and PKI.

**Purpose.** It sets mandatory rules that design reviews, posture checks and audits can rely on.

**What it includes.** Policy statements on when encryption is required, which key custody applies to each data classification and who approves deviations. Standards for approved algorithms (<a href="#sec_15_1_2">15.1.2</a>), protocol profiles (<a href="#sec_15_1_3">15.1.3</a>), key management (<a href="#sec-key-management-architecture">15.2</a>) and certificates (<a href="#sec-pki-design">15.3</a>). Requirements for suppliers and cloud services. Review cycles aligned with standards updates. Mapping to regulatory and framework requirements (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>).

**Why it is needed.** Without a policy, cryptographic decisions are made in each project, inconsistently and often by people without the expertise.

The policy should be short and the standards specific. A policy that says “use strong encryption” gives reviewers nothing to check. Standards that name algorithms, versions, key sizes and custody per classification can be translated into configuration templates and automated checks.

<a id="sec_15_5_2"></a>

### 15.5.2 Ownership and Expertise

**Definition.** Cryptographic ownership assigns responsibility for policy, inventory, key services, PKI and migration to named teams, supported by a small group with deep expertise.

**Purpose.** It ensures that someone maintains the cryptographic foundation and that teams have expert help when they need it.

**What it includes.** An owner for the cryptographic policy and standards, usually in security architecture. Platform owners for key services, HSMs and PKI. A small centre of expertise that reviews unusual designs, evaluates new algorithms and leads migrations. Responsibility for cryptographic choices in applications kept with product teams, using paved roads. Links to the champions network of <a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>.

**Why it is needed.** Cryptographic expertise is scarce. Concentrating it in a few people who set defaults and review exceptions makes it go further than spreading thin knowledge across every team.

The centre of expertise should spend most of its time on reusable outcomes: paved-road components, configuration templates, migration tooling and guidance. Reviewing every use of cryptography individually does not scale; reviewing designs that deviate from the paved road does.

<a id="sec_15_5_3"></a>

### 15.5.3 Exceptions and Legacy Cryptography

**Definition.** Cryptographic exceptions record approved uses of deprecated or non-standard cryptography, with owners, compensating controls and end dates.

**Purpose.** They keep legacy cryptography visible and temporary rather than hidden and permanent.

**What it includes.** Exception requests linked to the inventory. Risk assessment considering data sensitivity and exposure. Compensating controls, such as isolating legacy protocols on dedicated network segments or wrapping them in modern tunnels. End dates tied to replacement plans. Regular review and escalation of overdue exceptions. Reporting of the exception portfolio to risk owners (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>).

**Why it is needed.** Legacy cryptography rarely disappears on its own. Each exception left open becomes the weakest link and, eventually, a blocker for migrations such as post-quantum.

Wrapping is often better than waiting. A supplier integration that supports only an old protocol can be carried inside a modern tunnel; a device that supports only an old TLS version can sit behind a gateway that terminates modern TLS. Such compensating patterns make exceptions less dangerous while replacement is arranged.

<a id="sec_15_5_4"></a>

### 15.5.4 Monitoring and Evidence

**Definition.** Cryptographic monitoring continuously checks that systems comply with standards and detects events such as expiring certificates, weak configurations and unusual key use.

**Purpose.** It turns standards into measured compliance and provides evidence for audits.

**What it includes.** External and internal scans of protocol configurations. Certificate expiry and transparency monitoring. Key usage logs analysed for unusual callers or volumes. Posture checks for key policies and encryption settings in cloud services (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>). Inventory freshness measures. Dashboards for coverage of approved algorithms, hybrid adoption and exceptions. Evidence collected automatically for frameworks and assessments.

**Why it is needed.** Configuration drifts, certificates are added outside automation, and keys are used by new callers. Without monitoring, the inventory and the standards describe an organization that no longer exists.

Measures should track migration progress as well as compliance. The share of external TLS sessions using hybrid key exchange, the share of the inventory with post-quantum readiness known, and the number of systems with fixed cryptography past their replacement date tell the board more than a count of weak cipher suites.

<a id="sec_15_5_5"></a>

### 15.5.5 Regulatory and Contractual Requirements

**Definition.** Regulatory and contractual cryptographic requirements are the obligations on cryptography and key management imposed by laws, industry standards and customer contracts.

**Purpose.** They make sure the cryptographic architecture satisfies external obligations without each team interpreting them separately.

**What it includes.** <span data-source="pci-dss-4-0-1">PCI DSS</span> v4.0.1 requirements for protecting stored account data and keys, including key management procedures, and an inventory of cipher suites and protocols reviewed at least every 12 months. <span data-source="eu-directive-2022-2555">NIS2</span> Article 21, which requires policies and procedures on the use of cryptography and, where appropriate, encryption. <span data-source="eu-regulation-2016-679">GDPR</span>, which names encryption among appropriate technical measures. Requirements for validated modules in certain contracts. Post-quantum timelines from authorities (<a href="#sec_15_4_5">15.4.5</a>).

**Why it is needed.** Requirements overlap and are worded differently. Mapping them once into the cryptographic standards avoids duplicated work and conflicting interpretations.

Requirements should be met through the standards, not alongside them. When the cipher-suite inventory required by PCI DSS is produced by the same automatic inventory that drives post-quantum planning, compliance becomes a by-product of good architecture rather than a separate exercise.

**Example.** The reference retailer published a two-page cryptographic policy with four standards: algorithms and protocols, key management, PKI and post-quantum migration. A cryptography centre of expertise of three people sat within the cloud and platform domain architect’s group. The exception register held 27 cryptographic exceptions at the start, mostly legacy TLS on supplier links and store devices; after a year, 11 remained, all with compensating controls and end dates. The PCI DSS cipher-suite inventory and the NIS2 cryptography policy evidence came from the same automatic inventory.

> [!WARNING]
>
> ### Common Pitfall
>
> Cryptographic decisions without an owner. Each team picks its own libraries, key storage and certificate sources, and nobody notices that four different approaches exist until an audit or an incident. Assign owners for policy, key services and PKI, and make the paved road the easiest choice.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how cryptographic compliance is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Design review against standards | Few, high-impact systems with unusual cryptography | Expert judgement; slow and limited coverage |
> | Automated posture checks and scans | Standard configurations across cloud, network and certificates | Broad, continuous coverage; misses cryptography inside applications |
> | Paved-road components and templates | Common tasks such as TLS, field encryption and signing | Compliance by default; requires maintained components and adoption |

<a id="sec-crypto-worked-example"></a>

## 15.6 Worked Example — A Post-Quantum Migration Plan

**Context and constraints.** The reference retailer’s board risk committee asked for a post-quantum migration plan that met the European roadmap’s milestones and the NIST deprecation date of 2030. The cryptographic inventory covered about 92% of the estate after a year. It showed quantum-vulnerable key exchange and signatures in every TLS connection, the service mesh, the SASE links between 220 stores and the clouds, supplier EDI connections, the PKI, code signing for handhelds and terminals, the identity provider’s token signing and the payment provider’s interfaces. Customer, order and employee data had retention of up to 10 years or longer. About 1,600 payment terminals and 2,900 handhelds had fixed firmware roots and planned refresh cycles of 7 and 5 years. The plan had to fit within normal refresh cycles as far as possible and avoid disrupting store trading.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-15-3"></a>



Table 15.3: Options considered for the post-quantum migration plan

| Option | Description | Main drawback |
|:---|:---|:---|
| Follow suppliers | Adopt post-quantum algorithms as products enable them by default | No control over timing; long-lived devices and data left exposed |
| Accelerated replacement | Replace all quantum-vulnerable cryptography by 2028, including early device replacement | High cost and disruption; many products not yet ready |
| Risk-prioritized phases | Hybrid key exchange first for long-lived data, procurement requirements now, signatures and PKI aligned with refresh cycles | Requires sustained governance for about six years |



**Outcome.** The committee approved risk-prioritized phases. Phase 1, in the first two years, completed the inventory, enabled hybrid key exchange on public edge services and the content delivery network, added post-quantum readiness to procurement, and required updatable trust anchors in the next generation of terminals and handhelds. Phase 2, to 2029, adopted hybrid key exchange in the service mesh, the SASE links and the backup replication channels, which carried the longest-lived data, introduced dual classical and post-quantum signatures for new handheld firmware, and agreed migration plans with the payment provider and the 12 largest SaaS suppliers. Phase 3, to 2031, would create a new private PKI root generation with post-quantum algorithms, migrate token signing when identity standards and products supported it, and retire the legacy profile as the last store devices were refreshed. Symmetric encryption of stored data, already AES with 256-bit keys, needed no change. <a href="#fig-15-5">Figure 15.5</a> shows the order of a post-quantum migration.



<a id="fig-15-5"></a>

![The order of a post-quantum migration](../../assets/diagrams/rendered/ch15-pqc-plan.png)

*Figure 15.5: The order of a post-quantum migration*



**Costs and measures.** The plan was costed at about 1.4 million euros over six years beyond normal refresh budgets, mostly for PKI work, testing and early replacement of 140 network appliances that would never support hybrid key exchange. After the first year, 63% of external TLS sessions used hybrid key exchange, all new device and network procurement contracts carried post-quantum clauses, and 27 of the 31 strategic suppliers had provided roadmaps with dates. Progress was reported to the board risk committee every six months alongside the other cryptographic measures.

**Failure scenario.** Early in phase 2, the platform team enabled hybrid key exchange on the internal load balancers that served store applications. One older handheld model, about 300 devices across 40 stores, used a TLS stack that could not handle a client greeting split across several network packets, which the larger key shares caused when its software update negotiated the new group. Stock lookups and price checks failed on those devices for about an hour on a weekday morning before the change was rolled back. The team added a device laboratory with every handheld and terminal model to the change process, rolled out new groups by client population with canary stores, and kept a classical-only listener for the remaining older devices until their refresh.

> [!NOTE]
>
> ### Review Checklist — Cryptography and Key Management
>
> - □ A cryptographic inventory, built from automatic sources and supplier data, links algorithms, keys and certificates to systems and data.
> - □ Approved algorithms, protocol profiles and libraries are published by purpose and delivered through paved roads.
> - □ Key hierarchies are separated by environment and purpose, with administration separated from use and tested recovery.
> - □ The PKI has an offline root, constrained issuing authorities, automated renewal and a rehearsed compromise plan.
> - □ Public certificates are automated and ready for 47-day lifetimes.
> - □ A post-quantum plan prioritizes long-lived data and long-lived systems, with hybrid key exchange where it protects such data and procurement requirements in place.
> - □ Cryptographic exceptions have owners, compensating controls and end dates.

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- An organization cannot manage cryptography it cannot see; a cryptographic inventory and crypto-agility make change possible without redesigning every system.
- Cryptography is only as strong as the protection of its keys, so key management decides where keys live, who administers them and how they are rotated and destroyed.
- PKI design covers hierarchies, issuance, revocation and the operating model of private certificate authorities.
- Post-quantum migration is driven by published standards and regulatory timelines, and hybrid key exchange lets organizations start before classical algorithms are retired.
- Cryptographic governance gives policy, ownership, exceptions, monitoring and evidence, so that decisions about algorithms and keys are made once.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  Why is a cryptographic inventory the starting point of agility, and how should teams consume cryptography (<a href="#sec-crypto-inventory-agility">Section 15.1</a>)?
2.  When should a class of keys be held in a cloud key service, a dedicated HSM or an external key manager (<a href="#sec-key-management-architecture">Section 15.2</a>)?
3.  What are the trade-offs of operating a private certificate authority as a cloud service, in-house with HSMs or through a managed PKI provider (<a href="#sec-pki-design">Section 15.3</a>)?
4.  Why does the chapter discuss hybrid key exchange as a step between waiting for products and post-quantum only (<a href="#sec-post-quantum-migration">Section 15.4</a>)?
5.  In the post-quantum migration plan, why did older handhelds fail after hybrid key exchange was enabled, and what changes were made to the rollout (<a href="#sec-crypto-worked-example">Section 15.6</a>)?

<a id="sec_15_8"></a>

## 15.8 Further Reading

<!-- library:further-reading ch15 -->

- Stallings, W. *Cryptography and Network Security: Principles and Practice*, 8th ed. Pearson, 2023.
- Barker, E. *NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management: Part 1 – General*. NIST, May 2020.
- National Institute of Standards and Technology. *Security Requirements for Cryptographic Modules*. FIPS 140-3, 2019.
- National Institute of Standards and Technology. *Module-Lattice-Based Key-Encapsulation Mechanism Standard*. FIPS 203, 2024.
- National Institute of Standards and Technology. *Module-Lattice-Based Digital Signature Standard*. FIPS 204, 2024.
- National Institute of Standards and Technology. *Stateless Hash-Based Digital Signature Standard*. FIPS 205, 2024.
- National Institute of Standards and Technology. *Transition to Post-Quantum Cryptography Standards*. NIST IR 8547, 2026.
- Barker, E. and Roginsky, A. *Transitioning the Use of Cryptographic Algorithms and Key Lengths*. NIST Special Publication 800-131A Revision 2, 2019.

<!-- /library -->

- Section 15.2 in the data trilogy: *Data Architecture Handbook*, [Section 17.3, Customer-Managed Keys and Hardware Security Modules](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms); *Data Engineering Handbook*, [Section 17.2, Envelope Encryption with Key Services](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch17-encryption-and-secrets-in-data-code.md#sec-envelope-encryption).

---

← [14. Data Security Architecture](ch14-data-security-architecture.md) · [Contents](../../README.md) · [16. Privacy Engineering Architecture](ch16-privacy-engineering-architecture.md) →
