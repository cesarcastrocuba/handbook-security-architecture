← [13. Platform and Workload Security](ch13-platform-and-workload-security.md) · [Contents](../../README.md) · [15. Cryptography and Key Management](ch15-cryptography-and-key-management.md) →

<a id="sec-data-security-architecture"></a>

# 14. Data Security Architecture

Most attacks end with data. Ransomware encrypts it, extortion groups steal it, fraudsters use it and insiders copy it. Data security architecture protects the data itself, wherever it travels: it finds out what data the organization holds and where, classifies it by the harm its loss would cause, attaches controls that follow the data rather than the system, encrypts it with keys whose custody matches the threat, replaces the most sensitive values with tokens so that fewer systems hold them, and lets analysts and data scientists use data without exposing it. This chapter covers discovery and classification, data-centric controls, encryption architecture, tokenization and scope reduction, and the security of analytics platforms and data products. The *Enterprise Architecture Handbook* sets data ownership and data products at enterprise level in [Section 10.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products) and privacy governance in [Section 10.6](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-privacy-data-ethics). The *Solutions Architecture Handbook* covers cryptography, keys and secrets for one solution in [Section 13.4.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_4_2) and tenant and environment segregation in [Section 13.4.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_4_3). <a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a> covers key management and cryptographic agility in depth, and <a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a> covers privacy engineering; this chapter covers how data is protected.

The data trilogy develops the subject of this chapter in three books. The *Data Governance Handbook* covers policy, privacy and the data lifecycle from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch01-data-governance-foundations.md#sec-what-data-governance-is-for). The *Data Architecture Handbook* covers stores, platforms and resilience from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch01-data-architecture-foundations.md#sec-what-data-architecture-decides). The *Data Engineering Handbook* covers pipelines, data products and their operation from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch01-data-engineering-foundations.md#sec-de-lifecycle).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say with confidence where customer, employee or payment data is stored.
> - Classification exists as a policy, but no system enforces it or even records it.
> - Encryption is switched on everywhere, yet everyone who can reach a database can read it.
> - Card numbers or personal data turn up in logs, tickets, spreadsheets and test environments.
> - Analysts need broad access to data, and the data platform has become the easiest place to steal it from.

> [!TIP]
>
> ### Key Takeaway
>
> Know where sensitive data is and who owns it before choosing controls; enforce classification through labels and policies that travel with the data; design encryption around who must not be able to read the data, not around compliance check boxes; tokenize the most sensitive values so that most systems never hold them; and give analysts the access their purpose needs through masked, audited and purpose-bound views rather than raw copies.

<a id="sec-data-discovery-classification"></a>

## 14.1 Discovery and Classification

Data cannot be protected if nobody knows it exists. Discovery finds data, classification describes the harm its loss would cause, and lifecycle rules decide how long it should exist at all. <a href="#fig-14-1">Figure 14.1</a> shows the path from discovery to controls by label.



<a id="fig-14-1"></a>

![From discovery to controls by label](../../assets/diagrams/rendered/ch14-classification.png)

*Figure 14.1: From discovery to controls by label*



<a id="sec_14_1_1"></a>

### 14.1.1 Data Inventory and Ownership

**Definition.** A data inventory is a maintained record of the data stores an organization operates, the categories of data each holds, their owners and their relationships to applications and business services.

**Purpose.** It gives every sensitive data store an accountable owner and makes protection decisions traceable.

**What it includes.** Data stores of all kinds: databases, file shares, object storage, SaaS tenants, data platforms, message topics, backups and exports. Data categories held in each, linked to the enterprise information model. A business owner who decides access and retention, and a technical custodian who operates the store. Links to the applications and important business services that use the store (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>). Data flows between stores, including copies and extracts. Status of controls such as encryption, masking and logging.

**Why it is needed.** Protection without ownership stalls. Access requests wait because nobody can approve them, retention is never applied because nobody decides it, and incidents take longer because nobody knows what a breached store held.

The inventory should extend the application repository rather than compete with it. Linking data stores to the applications already registered, and to the data domains and data products defined by enterprise architecture, avoids a separate spreadsheet that ages within months.

<a id="sec_14_1_2"></a>

### 14.1.2 Classification Schemes

**Definition.** A classification scheme is a small set of levels that describe the harm that unauthorized disclosure, alteration or loss of data would cause, each with handling rules.

**Purpose.** It lets the organization apply proportionate controls without deciding every case from scratch.

**What it includes.** Typically four levels, such as public, internal, confidential and restricted. Criteria for each level based on harm to customers, employees, the business and compliance obligations. Handling rules per level for storage, transmission, sharing, printing, retention and disposal. Special categories that carry specific obligations, such as payment card data, health data, credentials and personal data of minors. Default levels for unlabelled data. Guidance for aggregation, where a dataset is more sensitive than its individual fields.

A four-level scheme with retail examples and typical handling rules looks like this.

<a id="tbl-14-1"></a>



Table 14.1: A four-level data classification scheme with retail examples

| Level | Retail examples | Typical handling |
|:---|:---|:---|
| Public | Published prices, store locations | No restrictions |
| Internal | Store operating procedures, internal directories | Employees only; no public sharing |
| Confidential | Customer profiles, supplier contracts, sales figures | Need-to-know access, encrypted in transit and at rest |
| Restricted | Payment card data, credentials, health data, data of minors | Named access, strongest controls, specific obligations |



**Why it is needed.** Without a scheme, every team invents its own sense of sensitivity, and controls are either too weak for the most sensitive data or too heavy for everything else.

Simplicity matters more than precision. A scheme with eight levels is applied inconsistently because people cannot remember the differences. Four levels, plus a few tagged categories for regulated data, usually give enough discrimination. The handling rules, not the labels, carry the value: a label that changes no control is decoration.

<a id="sec_14_1_3"></a>

### 14.1.3 Automated Discovery

**Definition.** Automated discovery scans data stores to find and classify sensitive data using patterns, dictionaries, validation rules and machine learning.

**Purpose.** It finds data that nobody registered and checks that registered stores hold what their owners believe.

**What it includes.** Connectors for databases, object storage, file shares, SaaS applications, email and endpoints. Detectors for identifiers such as card numbers with checksum validation, national identifiers, bank accounts, email addresses and credentials. Sampling strategies that balance coverage against cost and load. Confidence scores and review queues for uncertain matches. Scheduled rescans and scans triggered by new stores. Results written back to the inventory and to the posture management tools described in <a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>.

**Why it is needed.** Sensitive data spreads through exports, logs, test copies and spreadsheets faster than any manual process can track. Discovery shows the organization the data it actually holds rather than the data it designed.

False positives decide whether discovery is trusted. A scanner that flags every sixteen-digit number as a card number buries real findings under order numbers and barcodes. Discovery results should feed decisions, such as deleting a stray copy or moving it into a protected store, rather than accumulate in a dashboard.

<a id="sec_14_1_4"></a>

### 14.1.4 Labelling and Metadata Propagation

**Definition.** Labelling attaches classification and category metadata to data — files, documents, tables, columns, messages and data products — so that systems can enforce controls automatically.

**Purpose.** It lets controls follow the data as it moves between systems rather than depend on where the data happens to be.

**What it includes.** Labels applied to documents and email by users, by default or by detection. Tags on tables, columns and object storage applied by data catalogues and pipelines. Propagation rules that carry labels from sources to derived datasets, extracts and reports. Label inheritance for containers and folders. Labels exposed to access policies, data loss prevention, encryption and retention services. Monitoring of downgraded or removed labels.

**Why it is needed.** A classification scheme that lives only in a policy document cannot be enforced. Machine-readable labels turn classification into input for controls.

Propagation is where labelling usually breaks. A restricted column copied into a new table by a transformation job loses its tag unless the pipeline carries it. Lineage tools in modern data platforms can propagate tags along transformations, and data contracts can declare the classification of each published field.

Labels are also the control that keeps AI retrieval honest. An assistant that retrieves from indexes built over documents and records can respect classification and audience only if the labels travel into the index and the retrieval layer filters on them. The retailer learned this when an unlabelled staff guide reached the customer assistant’s index (<a href="ch20-security-architecture-for-ai-systems.md#sec-ai-worked-example">Section 20.6</a>); its rule now is that content without an audience label is excluded from every index, and that training and fine-tuning datasets carry the classification of their most sensitive source. Data used to train or ground a model is data like any other, with an owner, a retention period and deletion obligations.

<a id="sec_14_1_5"></a>

### 14.1.5 Retention, Minimization and Disposal

**Definition.** Data lifecycle controls decide how long each category of data is kept, reduce what is collected and stored, and destroy data reliably when it is no longer needed.

**Purpose.** They shrink the amount of data that can be stolen, lost or misused.

**What it includes.** Retention schedules per data category, linked to legal, contractual and business needs. Minimization rules for collection, such as not storing full dates of birth when age verification suffices. Automated deletion or anonymization jobs with evidence. Legal holds that suspend deletion for specific records. Treatment of backups, replicas, logs and exports in the same schedule. Disposal methods for storage media (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>).

**Why it is needed.** Data that no longer exists cannot be breached. Retaining everything indefinitely multiplies the impact of every incident and conflicts with data protection law.

Retention is hard because data has many copies. Deleting a customer record from the operational database while it remains in the data platform, three exports and seven years of backups only moves the problem. Lifecycle design should start from the inventory’s data flows and decide, for each copy, whether it inherits the retention of its source or has a shorter one of its own. <a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a> covers retention from the privacy perspective, including data subject requests.

**Example.** Data discovery had been one of the two shared security services without an owner (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>). The reference retailer gave it to the data platform team and scanned about 2,300 data stores across its 150 applications, cloud accounts and SaaS tenants. It found personal data in 410 stores, of which 37 were unregistered copies of customer data, mostly exports for campaigns and analysis. Card numbers appeared in 9 places, including support tickets and an old log archive. It adopted four classification levels with tagged categories for payment, credential, health and employee data. After a year, 96% of stores holding personal data had a named owner and a retention rule, and 29 of the 37 copies had been deleted.

> [!WARNING]
>
> ### Common Pitfall
>
> Classification without consequences. Users are asked to label every document and data owners to classify every table, but no control reads the labels. Labelling becomes a chore, labels are chosen at random, and the effort discredits the programme. Connect each label to at least one automatic control before asking anyone to apply it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how data is classified.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual classification by owners | Small number of structured stores; strong owner engagement | Accurate where done; incomplete and slow at scale |
> | Automated discovery and labelling | Large, changing estate; many unstructured stores | Broad coverage; false positives need tuning and review |
> | Defaults by system and domain, refined by discovery | Most organizations | Practical baseline quickly; exceptions need owner review |

<a id="sec-data-centric-controls"></a>

## 14.2 Data-Centric Controls

Data-centric controls protect data according to its classification, whatever system it is in. They complement network and identity controls, which decide who can reach a system, by deciding what each person or workload can do with the data inside it. <a href="#fig-14-2">Figure 14.2</a> shows data-centric controls driven by classification.



<a id="fig-14-2"></a>

![Data-centric controls driven by classification](../../assets/diagrams/rendered/ch14-data-centric.png)

*Figure 14.2: Data-centric controls driven by classification*



<a id="sec_14_2_1"></a>

### 14.2.1 Data Access Policies

**Definition.** Data access policies decide, at the level of datasets, rows, columns or fields, which identities may read or change which data for which purposes.

**Purpose.** They narrow access within a system to what each role and purpose requires.

**What it includes.** Attribute-based policies that combine identity attributes, data labels and context, such as “analysts in the supply chain domain may read confidential stock data”. Row-level filters, for example by region or business unit. Column-level rules that hide or mask restricted fields. Tag-based policies that apply automatically to any column carrying a label. Policy definitions stored as code with review and tests. Integration with the authorization architecture of <a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>.

**Why it is needed.** Most data stores grant access at the level of a whole database or schema. Without finer policies, anyone who needs one column can read all of them.

Tag-based policies scale better than policies written per table. When a policy says “columns tagged as direct identifiers are masked for everyone without the customer service purpose”, every new table with tagged columns is protected from the moment it is created. This depends on reliable labelling (<a href="#sec_14_1_4">14.1.4</a>), which is why classification and access policy should be designed together.

<a id="sec_14_2_2"></a>

### 14.2.2 Masking and Redaction

**Definition.** Masking replaces sensitive values with altered values for display or use, and redaction removes sensitive values from documents, logs and outputs.

**Purpose.** They let people and systems work with data without seeing the parts they do not need.

**What it includes.** Dynamic masking applied at query time according to the caller, such as showing only the last four digits of a phone number. Static masking applied when data is copied, for example into test environments. Partial masking, hashing, generalization such as replacing a date of birth with an age band, and nulling. Redaction of logs, traces and error messages before storage. Redaction of documents before sharing. Tests that check masked outputs cannot be reversed easily.

**Why it is needed.** Many tasks need records but not their sensitive fields. A store manager needs to see that a customer has an order, not the customer’s full address and phone number.

Masking is not anonymization. A masked dataset often keeps enough fields to re-identify people, for example a postcode, an age band and a purchase history. Masking reduces casual exposure; it does not make data safe to publish. <a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a> covers de-identification techniques for data that must leave the organization’s control.

<a id="sec_14_2_3"></a>

### 14.2.3 Data Loss Prevention

**Definition.** Data loss prevention (DLP) detects and blocks the movement of sensitive data through channels where it should not go, such as email, web uploads, SaaS sharing, removable media and printing.

**Purpose.** It catches accidental and deliberate leaks at the points where data leaves controlled systems.

**What it includes.** Policies based on labels and content detectors. Enforcement points in email, web gateways and the security service edge, SaaS platforms, endpoints and cloud storage. Actions graduated from logging to warning, justification and blocking. Exact data matching against known sensitive datasets, such as the customer table, to reduce false positives. Incident queues with context for review. Coaching messages that explain why an action was stopped.

**Why it is needed.** Data leaves organizations mostly through ordinary channels: an export emailed to a personal address, a spreadsheet shared publicly, a file uploaded to an unapproved tool.

DLP fails when it tries to block everything from the start. A programme that begins in monitoring mode, measures what moves and where, and then blocks a few clearly harmful flows, such as restricted data to personal email, gains acceptance. DLP is a last line: it should catch what access policies and minimization have not prevented, not replace them.

<a id="sec_14_2_4"></a>

### 14.2.4 Rights Management and Protected Documents

**Definition.** Information rights management encrypts documents and email and binds them to policies that control who can open, edit, print, forward or copy them, wherever the file goes.

**Purpose.** It protects documents after they leave the system that created them.

**What it includes.** Encryption applied automatically by label or manually by users. Policies naming people, groups or partner domains. Expiry dates and revocation. Restrictions on printing, copying and forwarding where the client supports them. Access logs for protected documents. Integration with collaboration platforms so that search and preview keep working.

**Why it is needed.** Board papers, acquisition documents, salary data and incident reports travel by email and file sharing. Once a copy leaves, network and storage controls no longer apply.

Rights management works best for a narrow set of high-value documents. Applied broadly, it breaks integrations, search, archiving and legal discovery, and users find workarounds such as screenshots.

<a id="sec_14_2_5"></a>

### 14.2.5 Database Activity Monitoring and Data Audit

**Definition.** Database activity monitoring and data audit record and analyse who accessed which data, when and how, in databases, data platforms and SaaS applications.

**Purpose.** They detect misuse of legitimate access and provide evidence of who saw what.

**What it includes.** Native audit logs from databases and data platforms, including query text where feasible. Monitoring of privileged and service account activity. Baselines of normal query volumes per identity. Alerts for bulk reads, unusual hours, access to restricted columns and queries from new locations. Retention of audit records aligned with investigation and legal needs. Feeds to the detection platform covered in [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage).

**Why it is needed.** Many data breaches use valid credentials. Without audit at the data layer, an investigation can show that an account signed in but not what it read.

Audit volume must be planned. Logging every query on a busy data platform produces large volumes, so the design should log all access to restricted data and all privileged activity in full, and sample or summarize the rest.

**Example.** The reference retailer introduced tag-based column policies on its data platform, so that columns tagged as direct identifiers or payment data were masked unless the caller’s role carried a matching purpose. DLP started in monitoring mode on email, the security service edge and the main collaboration SaaS. In the first month, it logged about 4,100 transfers of confidential or restricted data to external destinations; most were legitimate supplier exchanges, which moved to the sanctioned file transfer service. Blocking was then enabled for restricted data to personal email and public links. Rights management was limited to board, acquisition and payroll documents.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating DLP as the data security programme. A DLP product is bought, thousands of alerts appear, and nobody has time to review them, while the underlying problem — too many people with access to too much data — remains. Reduce access and copies first, and use DLP for the residual risk.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where fine-grained data access is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In each application | Few applications own the data; logic depends on business context | Precise; inconsistent across applications and hard to audit |
> | In the data platform with tag-based policies | Shared analytical data used by many consumers | Consistent and scalable; depends on labelling quality |
> | In a data access proxy or gateway | Many heterogeneous stores need one policy layer | Central control; added latency and a critical component to operate |

<a id="sec-encryption-architecture"></a>

## 14.3 Encryption Architecture

Encryption is widely deployed and widely misunderstood. Turning on storage encryption protects against a stolen disk; it does not protect against an attacker who queries the database with a stolen password. Encryption architecture decides which layer encrypts, who holds the keys and which threats each choice addresses. <a href="#fig-14-3">Figure 14.3</a> shows encryption layers and key management.



<a id="fig-14-3"></a>

![Encryption layers and key management](../../assets/diagrams/rendered/ch14-encryption-layers.png)

*Figure 14.3: Encryption layers and key management*



<a id="sec_14_3_1"></a>

### 14.3.1 Encryption Layers and Threats

**Definition.** Encryption layers are the points at which data can be encrypted at rest — storage, file system, database, and application or field — each protecting against a different set of threats.

**Purpose.** They let architects choose encryption that addresses real threats rather than satisfying a requirement on paper.

**What it includes.** Storage and volume encryption, which protects against lost or stolen media and improper disposal. Database transparent encryption, which protects data files and backups but not queries. Column or field encryption in the database or application, which protects specific values from administrators and from anyone who reads the database without the key. Application-level encryption before data reaches the store. Encryption in transit between all components (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). A threat matrix that maps each layer to what it does and does not prevent.

Each encryption layer stops some threats and not others, which is why the threat matrix matters more than the number of layers.

<a id="tbl-14-2"></a>



Table 14.2: Encryption layers: what each protects against and what it does not

| Layer | Protects against | Does not protect against |
|:---|:---|:---|
| Storage and volume | Lost or stolen media, improper disposal | Anyone who can query the running system |
| Database transparent encryption | Copied data files and backups | Queries by users and administrators |
| Column or field encryption | Administrators and readers without the key | The application that holds the key |
| Application-level encryption | The store and its operators | A compromised application |
| Encryption in transit | Interception between components | Compromised endpoints |



**Why it is needed.** Each layer has a cost in complexity and capability. Encrypting at the wrong layer gives a false sense of security or breaks search, sorting and joins without protecting against the threat that matters.

The question to ask is “who must not be able to read this data?”. If the answer is a thief with a disk, storage encryption suffices. If it is a database administrator or a cloud operator, keys must be held outside their reach, and encryption must happen above the layer they control. If it is a compromised application, encryption does not help, because the application must decrypt the data to use it; access policies and monitoring do.

<a id="sec_14_3_2"></a>

### 14.3.2 Envelope Encryption

**Definition.** Envelope encryption encrypts data with a data encryption key and then encrypts that key with a key encryption key held in a key management service or hardware security module.

**Purpose.** It lets large volumes of data be encrypted locally and efficiently while the master keys never leave protected hardware.

**What it includes.** Data encryption keys generated per object, file, record set or tenant. Encrypted data keys stored alongside the data. Key encryption keys held in a key management service, with access controlled by identity and policy. Caching of decrypted data keys for limited periods to reduce latency and cost. Re-wrapping of data keys when key encryption keys rotate, without re-encrypting the data. Logs of every unwrap request.

**Why it is needed.** Sending every piece of data to a key service would be slow and expensive, and storing keys next to data defeats the purpose. Envelope encryption separates the two concerns.

Envelope encryption also gives architects a control point. Because every decryption needs an unwrap request, the key service’s policies decide which workloads can read which data, and its logs show when they did. Revoking a workload’s permission on a key encryption key stops it from reading new data even if it still holds the encrypted data.

<a id="sec_14_3_3"></a>

### 14.3.3 Customer-Managed and Bring-Your-Own Keys

**Definition.** Customer-managed keys are keys that the organization creates and controls in a cloud provider’s key management service; bring-your-own-key (BYOK) means the organization generates key material outside and imports it.

**Purpose.** They give the organization control over key policies, rotation and destruction for data held in cloud and SaaS services.

**What it includes.** Keys created per service, data domain or tenant rather than one key for everything. Key policies that separate administration of keys from use of keys. Rotation schedules. The ability to disable or destroy a key and so make data unreadable. For BYOK, generation in the organization’s own hardware security module and secure import, with retained copies for recovery. Monitoring of key usage by the provider’s services.

**Why it is needed.** Provider-managed keys protect against physical theft but give the organization no say in who can use the keys. Customer-managed keys allow separation of duties, revocation and evidence for regulators and customers.

Customer-managed keys do not keep data from the provider. The provider’s service still uses the key to decrypt data when it processes it, and the key service runs on the provider’s infrastructure. These options are about governance and revocation, not about excluding the provider; that requires the models in the next section.

<a id="sec_14_3_4"></a>

### 14.3.4 Hold-Your-Own-Key and External Key Management

**Definition.** Hold-your-own-key (HYOK) and external key management keep the keys that protect cloud or SaaS data in a key service operated outside the provider, so that each decryption requires a call to the organization’s own service.

**Purpose.** They protect data against access by the provider or by legal demands addressed to the provider, and give the organization an immediate kill switch.

**What it includes.** An external key manager, often backed by the organization’s or a third party’s hardware security modules. Provider integrations that call the external key for each unwrap. Policies and justification codes that decide which requests are honoured. Availability engineering, since the external service becomes a dependency of every operation on the data. Client-side encryption as an alternative, where data is encrypted before it reaches the provider at all.

**Why it is needed.** Some data is so sensitive, or so constrained by regulation or contract, that the organization must be able to show that the provider cannot read it without its cooperation.

The cost is real. If the external key service is down, the cloud data is unreadable. Latency rises, provider features such as search or analytics may not work, and the organization takes on operations that the provider would otherwise perform. HYOK suits a small set of data with a clear justification; applying it broadly turns a security improvement into an availability risk. <a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a> covers key custody and the hardware that holds external keys.

<a id="sec_14_3_5"></a>

### 14.3.5 Backups, Replicas and Key Loss

**Definition.** Encryption of backups and replicas extends protection to every copy of data, and key loss planning ensures that encrypted data remains recoverable.

**Purpose.** It closes the gap through which encrypted production data reappears unencrypted elsewhere, and prevents encryption from destroying data by accident.

**What it includes.** Backups encrypted with keys separate from production keys, so that a compromise of one does not expose the other. Replicas and snapshots that inherit encryption settings. Key backup and escrow for keys whose loss would be catastrophic. Recovery tests that restore data using only the documented key recovery procedure. Deletion schedules for keys of expired backups, aligned with retention. Immutable backups protected against ransomware (<a href="ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">Chapter 21</a>).

**Why it is needed.** Attackers look for the weakest copy. And an organization that loses the key to its backups has lost the backups, however well they were protected.

Key loss is the encryption failure that receives least attention. A key deleted by mistake, a hardware module reset without a backup, or an external key provider that goes out of business can make data unrecoverable.

**Example.** The reference retailer used provider-managed storage encryption by default, customer-managed keys for the customer data product and the order database (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>), and field-level application encryption for bank account details in the supplier payment service. External key management was used only for the employee-records archive, where a works agreement required that the provider could not read it. Backups used a separate key hierarchy in the backup account. A recovery test restored the customer data product into an isolated account using escrowed keys within 3 hours.

> [!WARNING]
>
> ### Common Pitfall
>
> “Encrypted at rest” as the answer to every data question. A database is reported as protected because its volumes are encrypted, while hundreds of accounts can query it in clear text. Ask which threat each encryption layer addresses, and protect against the threats it does not address with access policies and monitoring.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who controls the keys for cloud and SaaS data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider-managed keys | Internal or confidential data with no specific requirement | No effort; no separation from the provider or revocation control |
> | Customer-managed or BYOK keys | Confidential and restricted data; regulators expect key control | Policy, rotation and revocation control; provider still decrypts in service |
> | External key management or client-side encryption | Data that the provider must not be able to read | Strongest separation; availability dependency, latency and lost features |

<a id="sec-tokenization-scope"></a>

## 14.4 Tokenization and Scope Reduction

The safest place for sensitive data is in as few systems as possible. Tokenization replaces sensitive values with substitutes that are useless outside a controlled service, so that most systems process tokens instead of real data. <a href="#fig-14-4">Figure 14.4</a> shows tokenization at the payment provider and scope reduction.



<a id="fig-14-4"></a>

![Tokenization at the payment provider and scope reduction](../../assets/diagrams/rendered/ch14-tokenization.png)

*Figure 14.4: Tokenization at the payment provider and scope reduction*



<a id="sec_14_4_1"></a>

### 14.4.1 Tokenization Models

**Definition.** Tokenization replaces a sensitive value, such as a card number or national identifier, with a token that has no exploitable meaning, while a protected service can map the token back to the original value.

**Purpose.** It removes sensitive values from systems that do not need them while keeping the ability to recover them where justified.

**What it includes.** Vaulted tokenization, in which a token vault stores the mapping between tokens and values. Vaultless tokenization, in which tokens are derived cryptographically, for example with format-preserving encryption such as FF1 from <span data-source="nist-sp-800-38g">NIST SP 800-38G</span>. Format choices: tokens that preserve length, character set or the last four digits so that existing systems accept them. Single-use and multi-use tokens. Deterministic tokens that allow joins and counting, and randomized tokens that do not.

**Why it is needed.** Encryption protects data while keeping it in every system; tokenization takes it out of most systems entirely.

Each model trades security against utility. Deterministic tokens let analysts count distinct customers and join datasets without seeing identifiers, but anyone who can tokenize a guessed value can test whether it is present. Randomized tokens prevent that but break joins. The choice should be made per data category and use, and recorded as a pattern (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>).

<a id="sec_14_4_2"></a>

### 14.4.2 Payment Tokenization and PCI Scope

**Definition.** Payment tokenization replaces primary account numbers with tokens issued by a payment service provider, a card network or an internal token service, so that merchant systems never store or process the card number.

**Purpose.** It reduces the systems in scope for <span data-source="pci-dss-4-0-1">PCI DSS</span> and the impact of a breach of merchant systems.

**What it includes.** Card data captured directly by the payment provider through hosted payment fields, payment pages or point-to-point encrypted terminals (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Provider tokens stored by the merchant for refunds, recurring payments and customer wallets. Network tokens that card schemes issue and update when cards are replaced. Clear separation between token-handling systems, which may be out of scope, and any system that can detokenize, which stays in scope. Contracts and responsibility matrices with the provider.

**Why it is needed.** Every system that stores, processes or transmits card numbers falls in PCI DSS scope, along with the systems connected to it. Tokenization at the provider is the most effective way to shrink that scope.

Scope reduction depends on details. A web page that loads payment fields from the provider still matters for PCI DSS, because a malicious script on the page could capture card data (<a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>). Systems that can request detokenization, or that hold keys for vaultless tokens, remain in scope. The architecture should document which systems handle only tokens, which can obtain card data, and which controls keep them apart, and should be confirmed with the qualified assessor before the design is fixed.

<a id="sec_14_4_3"></a>

### 14.4.3 Pseudonymization of Identifiers

**Definition.** Pseudonymization replaces direct identifiers, such as customer numbers, email addresses and loyalty card numbers, with pseudonyms, keeping the information needed to re-identify people separate and protected.

**Purpose.** It lets analytics and sharing work on individual-level data while reducing the risk that people are identified.

**What it includes.** Keyed hashing or tokenization of identifiers with keys held by a separate service. Different pseudonyms per domain or consumer, so that datasets cannot be linked without authorization. Separation of the re-identification key from the analytical environment. Rules for when re-identification is allowed, such as fulfilling a data subject request or contacting a customer who has consented. Assessment of indirect identifiers that remain in the data.

**Why it is needed.** Analysts need to follow a customer’s purchases over time, not to know who the customer is. Pseudonymization gives them the first without the second.

Pseudonymized data is still personal data under the <span data-source="eu-regulation-2016-679">GDPR</span>, because re-identification is possible with additional information. It reduces risk and is recognized as a safeguard, but it does not remove obligations. Simple unkeyed hashes of email addresses or phone numbers are weak pseudonyms, because they can be reversed by hashing candidate values. Keys, domain separation and governance of re-identification are what make pseudonymization meaningful. <a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a> develops the privacy side of this technique.

<a id="sec_14_4_4"></a>

### 14.4.4 Detokenization Control

**Definition.** Detokenization control decides which identities may convert tokens back to original values, for which purposes and in what volumes.

**Purpose.** It keeps the token service from becoming a convenient way to retrieve the data that tokenization was meant to protect.

**What it includes.** Detokenization rights limited to named workloads, not people, wherever possible. Purpose codes and business context on each request. Rate limits and volume baselines per caller. Partial detokenization, such as returning only the last four digits. Strong authentication of callers through workload identity (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Full audit of every detokenization, monitored for anomalies.

**Why it is needed.** A token service that detokenizes for any authenticated caller is a database of sensitive values with an API. Its controls decide whether tokenization reduced risk or only moved it.

Volume is the key signal. A refund service that detokenizes a few hundred values a day and suddenly requests tens of thousands is either broken or compromised. Rate limits per caller, sized to normal business volumes with headroom for peaks, contain both cases.

<a id="sec_14_4_5"></a>

### 14.4.5 Validating Scope Reduction

**Definition.** Scope reduction validation confirms that sensitive data really is absent from systems declared out of scope, and stays absent.

**Purpose.** It turns scope reduction from a design claim into evidence.

**What it includes.** Discovery scans of out-of-scope systems for sensitive data patterns (<a href="#sec_14_1_3">14.1.3</a>). Data flow diagrams kept current and compared with observed traffic. Tests that try to retrieve sensitive values through out-of-scope systems. Checks of logs, traces, crash dumps and support tools, where sensitive data leaks most often. Periodic confirmation with assessors. Alerts when sensitive data appears where it should not.

**Why it is needed.** Sensitive data leaks into logs, analytics events and tickets after every change. A system that was out of scope at the last assessment may not be today.

Logging is the most common leak. A developer adds request logging for debugging, and full card numbers or customer addresses flow into the log platform, which is out of scope and widely accessible. Log redaction at the source, discovery scans of log stores and alerts on detected patterns catch this.

**Example.** The reference retailer’s online and store payments already used tokens from its payment provider, but discovery found card numbers in 9 places, including the contact centre’s ticketing tool, where agents pasted card details from customer emails. The ticketing tool gained a redaction rule for card patterns, and customer emails were scanned and redacted on arrival. Loyalty and customer identifiers were pseudonymized for analytics with keyed tokens per domain. The refund service’s detokenization was limited to provider tokens for its own transactions, with a rate limit of about three times its peak daily volume.

> [!WARNING]
>
> ### Common Pitfall
>
> Tokenizing data while leaving detokenization open. Card numbers or identifiers are replaced with tokens everywhere, but every service account and support role can call the token service. The sensitive data has simply moved behind an API. Restrict detokenization to the few workloads that need it and monitor its volume.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a tokenization model for a data category.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider or network tokens | Payment card data handled through a payment provider | Largest scope reduction; dependency on the provider and its token formats |
> | Internal vaulted tokenization | Identifiers needing strict detokenization control and revocation | Strong control; vault becomes a critical, sensitive service |
> | Vaultless, format-preserving or keyed tokens | High volumes, joins and analytics on pseudonymous data | Scalable, no vault; key compromise exposes all tokens |

<a id="sec-securing-analytics"></a>

## 14.5 Securing Analytics and Data Products

Analytics platforms concentrate data from many systems and give many people access to it. They are where data creates most value, and increasingly where it is stolen. Securing them means building protection into the platform and into each data product rather than locking data away from the people who need it.

<a id="sec_14_5_1"></a>

### 14.5.1 Data Platform Security Architecture

**Definition.** Data platform security architecture applies identity, network, encryption, access policy and monitoring controls to the warehouses, lakes and processing services that hold analytical data.

**Purpose.** It keeps the concentration of data in one platform from becoming a concentration of risk.

**What it includes.** Private network access to the platform and its storage, with no public endpoints. Single sign-on and workforce identities for people, workload identities for pipelines. Separation of raw, curated and published zones with different access. Tag-based access policies (<a href="#sec_14_2_1">14.2.1</a>). Customer-managed keys for sensitive zones. Controls on exports, external tables and sharing features. Audit of queries and administrative actions. Posture checks for the platform’s own configuration (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>).

**Why it is needed.** A data platform that holds copies of customer, sales, supplier and employee data is a single target with high value.

The raw zone deserves particular attention. It holds data as delivered by sources, before minimization or masking, and is often accessible to data engineers broadly. Limiting raw-zone access to pipeline identities and a few named engineers, and building curated and published zones with protection applied, reduces exposure without blocking work.

<a id="sec_14_5_2"></a>

### 14.5.2 Data Product Security Contracts

**Definition.** A data product security contract declares, as part of a data product’s published contract, the classification of each field, the protections applied, the permitted purposes and the obligations of consumers.

**Purpose.** It lets data products be shared across domains with security built in rather than negotiated for each consumer.

**What it includes.** Field-level classification and category tags. Protections applied by default, such as masked or pseudonymized identifiers. Permitted purposes and prohibited uses. Access request and approval workflow. Consumer obligations on onward sharing, retention and derived datasets. Quality and lineage information. Versioning, so that a change in sensitivity is visible to consumers. Automated checks in the publishing pipeline.

**Why it is needed.** Data products spread data to many consumers by design (see [Section 10.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products)). Without a security contract, each consumer receives raw data and applies its own controls, or none.

The contract shifts protection to the producer, which knows the data best. A customer data product that publishes pseudonymized identifiers and masked contact details by default, with a separate, tightly controlled interface for re-identification, makes the safe choice the easy one.

<a id="sec_14_5_3"></a>

### 14.5.3 Purpose-Based Access for Analysts

**Definition.** Purpose-based access grants analysts and data scientists access to data according to declared purposes, such as demand forecasting or fraud analysis, rather than according to their position.

**Purpose.** It aligns access to data with the reason for using it, which is also what data protection law requires.

**What it includes.** A catalogue of approved purposes, each with the data categories and protections it allows. Access requests that name a purpose and are approved by data owners. Purpose attributes used by access policies at query time. Time-limited access for projects. Separate workspaces per purpose for sensitive data. Review and expiry of purposes. Logs that tie queries to purposes.

**Why it is needed.** Analysts often accumulate access to everything over time. When a data scientist working on store layouts can read customer contact details, both security and privacy are weakened.

Purpose-based access needs a pragmatic catalogue. Twenty well-defined purposes covering most analytical work are workable; two hundred are not. Exploratory work, where the purpose is not yet clear, can use a sandbox with pseudonymized and minimized data, and move to a defined purpose when a project starts.

<a id="sec_14_5_4"></a>

### 14.5.4 Non-Production and Test Data

**Definition.** Non-production data controls decide what data development, test and training environments may hold, and how realistic test data is produced without copying production data.

**Purpose.** They keep sensitive data out of environments that are less protected than production.

**What it includes.** A rule that restricted and personal data do not leave production without masking or approval. Static masking pipelines that preserve formats and relationships. Synthetic data generation for functional and performance testing. Subsetting to reduce volumes. Controls for the exceptional cases when production data is needed for diagnosis, such as time-limited access in a protected environment. Discovery scans of non-production stores.

**Why it is needed.** Test environments have weaker access controls, more people, more tools and less monitoring. Production copies there are a common source of breaches.

Masked data must stay useful, or teams will find ways to copy production data again. Masking that preserves formats, referential integrity across tables and realistic distributions lets tests pass. Synthetic data generators can produce data with the statistical shape of production without its records, though they too can leak information when trained on small datasets.

<a id="sec_14_5_5"></a>

### 14.5.5 Data Sharing and Clean Rooms

**Definition.** Secure data sharing provides partners and other organizations with controlled access to data, and clean rooms let parties analyse combined data without either seeing the other’s records.

**Purpose.** They allow collaboration on data, such as supplier analytics or joint marketing measurement, without uncontrolled copies.

**What it includes.** Sharing through governed interfaces such as data sharing features, APIs or exports with agreements. Minimized and aggregated outputs where possible. Clean rooms with agreed queries, minimum aggregation thresholds and output review. Confidential computing for clean rooms where neither party should trust the operator (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>). Contracts covering purpose, retention, onward sharing and deletion. Monitoring and audit of partner access.

**Why it is needed.** Retailers share data with suppliers, marketplaces, loyalty partners and advertisers. Each copy that leaves without controls extends the attack surface to the partner’s environment (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>).

Aggregation thresholds are the core control of a clean room. A query that returns results for groups of fewer than a minimum number of customers can identify individuals, so clean rooms enforce minimum group sizes and limit repeated queries that could isolate people by difference. Where stronger guarantees are needed, differential privacy adds calibrated noise to results; <a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a> covers its use.

**Example.** The reference retailer’s data platform had private endpoints only, separated raw, curated and published zones and allowed raw-zone access to pipeline identities and six named engineers. Each of its data products carried a security contract in its catalogue entry, checked at publishing. It defined 18 analytical purposes. Test environments received masked data from a nightly pipeline, and discovery scans of non-production stores found production customer data in two of them, which were cleaned. Joint loyalty analysis with a grocery partner ran in the confidential computing clean room described in <a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>, with a minimum group size of 50 customers.

> [!WARNING]
>
> ### Common Pitfall
>
> Giving data scientists raw data because masking “breaks the models”. The raw zone becomes the default workspace, and customer contact details are copied into notebooks and personal storage. Pseudonymized identifiers preserve the joins and patterns that models need; reserve direct identifiers for the few use cases that act on individual customers.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how analysts get access to sensitive data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Role-based access to curated datasets | Non-sensitive data; stable analytical teams | Simple; access accumulates and drifts from need |
> | Purpose-based access with masked and pseudonymized views | Personal and confidential data used by many analysts | Aligned with law and need; requires a purpose catalogue and labels |
> | Isolated workspaces or clean rooms per project | Restricted data, partner data or high re-identification risk | Strongest containment; more setup, less flexibility for exploration |

<a id="sec-data-security-worked-example"></a>

## 14.6 Worked Example — Protecting the Customer Data Product

**Context and constraints.** The reference retailer’s customer data product combined online accounts, loyalty membership, order history and consent records for about 7.2 million customer accounts, after the acquired accounts were merged (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>). It fed marketing, customer service analytics, demand forecasting, fraud detection and the contact centre. Discovery showed that the product’s data had been copied into 37 places outside the platform, about 140 people could read direct identifiers such as email addresses and phone numbers, the campaign tool and two other services read the product through service accounts with full access, and query audit covered only administrative actions. The product was one of the 19 crown jewels (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>) and fell under the <span data-source="eu-regulation-2016-679">GDPR</span> and the consent rules of <a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>. The data domain owner wanted protection in place within nine months without stopping marketing campaigns or forecasting work.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-14-3"></a>



Table 14.3: Options considered for protecting the customer data product

| Option | Description | Main drawback |
|:---|:---|:---|
| Central lockdown | Remove all analyst access; the data team runs queries on request | Bottleneck for every analysis; pushes teams back to unofficial copies |
| Application-level encryption of all personal fields | Encrypt every personal field with keys held by the product team | Breaks joins and analytics; access still needed to decrypt for most uses |
| Layered protection by design | Pseudonymized identifiers, masked contact fields, purpose-based access, controlled re-identification interface, audit and copy removal | Requires labelling, a purpose catalogue and changes for every consumer |



**Outcome.** The domain owner chose layered protection by design. Every field received a classification and category tag in the product’s contract. Customer identifiers were replaced in the published views with keyed pseudonyms, different for marketing, forecasting and fraud, so that their outputs could not be joined without authorization. Email addresses, phone numbers and addresses were masked unless the caller’s purpose was customer contact or customer service. A small re-identification interface, callable only by the campaign execution service and the contact centre, returned contact details for customers whose consent record allowed the purpose. The order database and the product used customer-managed keys, and raw-zone access was limited to pipeline identities. Query audit was extended to all reads of restricted columns, with volume baselines per identity. Copies outside the platform were deleted or replaced by governed views, and DLP rules used exact data matching against the product’s contact fields. <a href="#fig-14-5">Figure 14.5</a> shows purpose-based access to the customer data product.



<a id="fig-14-5"></a>

![Purpose-based access to the customer data product](../../assets/diagrams/rendered/ch14-data-product.png)

*Figure 14.5: Purpose-based access to the customer data product*



**Costs and measures.** The work took about nine months and cost about 0.8 million euros, mostly in changes to consumers and in the purpose catalogue. People able to read direct identifiers fell from about 140 to 12, all in customer service and campaign operations. Copies outside the platform fell from 37 to 6, all registered with owners and retention dates. Forecasting and fraud models were retrained on pseudonymized data with no measurable loss of accuracy. All reads of restricted columns were audited, and the first quarter’s review found two analysts querying contact data outside their purpose, both resolved with their managers. Campaign throughput was unchanged.

**Failure scenario.** Three months after go-live, the campaign tool sent a promotional email to about 18,000 customers who had withdrawn marketing consent. Its legacy service account, created years earlier for a nightly export, still held a full-read role on the raw zone that the migration had missed, and the export job used it instead of the re-identification interface, bypassing the consent filter. The data protection officer assessed the incident, the affected customers received an apology, and the organization recorded it in its register of breaches of processing rules. The team removed every full-read role from service accounts, added a monthly check that no non-pipeline identity held raw-zone access, moved the consent filter into the product’s published views as well as the re-identification interface, and added an egress check that blocked exports of contact fields from the platform except through the interface.

> [!NOTE]
>
> ### Review Checklist — Data Security Architecture
>
> - □ Sensitive data stores are inventoried, linked to applications and owned by the data domain.
> - □ A short classification scheme exists, and every label drives at least one automatic control.
> - □ Discovery scans run continuously, including logs, tickets and non-production environments.
> - □ Fine-grained access policies use tags, and DLP covers residual risk rather than replacing access control.
> - □ Each encryption layer is mapped to the threat it addresses, and key custody matches who must not read the data.
> - □ Tokenization removes payment and identifier data from most systems, and detokenization is limited and monitored.
> - □ Data products publish security contracts, analysts work through purpose-based, masked views, and service accounts hold no broad raw access.

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- Data cannot be protected if nobody knows it exists: discovery finds it, classification describes the harm of its loss and lifecycle rules decide how long it exists.
- Data-centric controls protect data according to its classification wherever it is, deciding what each person or workload may see.
- Storage encryption protects against a stolen disk, not against an attacker who queries the database with a stolen password; key control determines what encryption really protects.
- Tokenization keeps sensitive values in as few systems as possible and reduces the scope of regulation.
- Analytics platforms concentrate data and access, so they need purpose-based access, masking and pseudonymization.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  Why does the chapter combine defaults by system and domain with automated discovery for classification (<a href="#sec-data-discovery-classification">Section 14.1</a>)?
2.  Where can fine-grained data access be enforced, and what are the trade-offs of each place (<a href="#sec-data-centric-controls">Section 14.2</a>)?
3.  What does each key control model, from provider-managed keys to external key management, protect against (<a href="#sec-encryption-architecture">Section 14.3</a>)?
4.  When are provider or network tokens, internal vaulted tokenization or vaultless tokens the better fit (<a href="#sec-tokenization-scope">Section 14.4</a>)?
5.  In the customer data product, how did a legacy service account bypass the consent filter, and which controls were added (<a href="#sec-data-security-worked-example">Section 14.6</a>)?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*. Technics Publications, 2nd edition, 2017.
- Scarfone, K., Souppaya, M. and Sexton, M. *Guide to Storage Encryption Technologies for End User Devices*. NIST Special Publication 800-111, 2007.
- Dworkin, M. *Recommendation for Block Cipher Modes of Operation: Methods for Format-Preserving Encryption*. NIST Special Publication 800-38G, 2016.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- PCI Security Standards Council. *Information Supplement: PCI DSS Tokenization Guidelines*. PCI SSC, 2011.
- European Union Agency for Cybersecurity. *Pseudonymisation Techniques and Best Practices*. ENISA,
  2019. 
- Tranquillin, M., Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O’Reilly Media, 2023.

<!-- /library -->

- Section 14.1 in the data trilogy: *Data Governance Handbook*, [Section 6.1, Classification Schemes](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch06-classification-and-sensitivity.md#sec-classification-schemes) and [Section 6.3, Automated Discovery and Labelling](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch06-classification-and-sensitivity.md#sec-automated-discovery).
- Section 14.2 in the data trilogy: *Data Architecture Handbook*, [Section 16.2, Row, Column and Attribute Security](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch16-data-security-architecture.md#sec-row-column-attribute-security).
- Section 14.3 in the data trilogy: *Data Architecture Handbook*, [Section 17.1, Encryption at Rest, Layer by Layer](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch17-encryption-key-management-data.md#sec-encryption-at-rest-layer-by-layer); *Data Governance Handbook*, [Section 12.2, Encryption Policy at Rest, in Transit and in Use](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch12-protection-and-encryption-policy.md#sec-encryption-policy).
- Section 14.4 in the data trilogy: *Data Architecture Handbook*, [Section 16.3, Masking and Tokenization Services](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch16-data-security-architecture.md#sec-masking-and-tokenization-services); *Data Engineering Handbook*, [Section 16.2, Masking and Tokenization Implemented](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-masking-tokenization).
- Section 14.5 in the data trilogy: *Data Architecture Handbook*, [Section 16.5, Securing the Analytics Platform](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch16-data-security-architecture.md#sec-securing-the-analytics-platform).

---

← [13. Platform and Workload Security](ch13-platform-and-workload-security.md) · [Contents](../../README.md) · [15. Cryptography and Key Management](ch15-cryptography-and-key-management.md) →
