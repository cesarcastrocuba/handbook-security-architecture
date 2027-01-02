← [15. Cryptography and Key Management](ch15-cryptography-and-key-management.md) · [Contents](../../README.md) · [17. Application and API Security Architecture](ch17-application-and-api-security.md) →

<a id="sec-privacy-engineering-architecture"></a>

# 16. Privacy Engineering Architecture

Security protects data from people who should not have it. Privacy also limits what the organization itself does with personal data: what it collects, for which purposes, for how long, with whom it shares it and how people can see, correct, move or erase it. A system can be perfectly secure and still violate privacy, by collecting more than it needs, using data for purposes people never agreed to, or keeping it forever. Privacy engineering turns legal principles and policy into architecture: threat models that look for privacy harms, technologies that extract value from data while revealing less, systems that honour data subject rights at scale, deletion that actually deletes, and controls over where data travels and who can reach it from abroad. This chapter covers privacy threat modelling, privacy-enhancing technologies, data subject rights at scale, retention, deletion and sanitization, and transfers and residency. The *Enterprise Architecture Handbook* sets privacy and data ethics governance in [Section 10.6](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-privacy-data-ethics); the *Solutions Architecture Handbook* covers privacy engineering for one solution in [Section 13.9](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_9). This chapter covers the shared mechanisms that let every solution meet those obligations without building its own.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Data subject requests are handled by email and spreadsheets, and deadlines are missed.
> - Nobody can say with confidence whether a deleted customer is gone from every system and backup.
> - Threat models find security issues but never privacy harms such as profiling or unexpected linkage.
> - Analytics and partners want individual-level data, and the only options considered are “share it” or “refuse”.
> - Cloud and SaaS services process personal data in several countries, and transfer assessments are out of date.

> [!TIP]
>
> ### Key Takeaway
>
> Model privacy threats alongside security threats; use privacy-enhancing technologies where they let data be used with less exposure; build data subject rights and deletion as shared, automated services connected to every system that holds personal data; express retention as code and make deletion verifiable, including backups; and design residency and transfer controls into the platform rather than negotiating them per project.

<a id="sec-privacy-threat-modelling"></a>

## 16.1 Privacy Threat Modelling

Security threat models ask how an attacker could compromise confidentiality, integrity or availability. Privacy threat models also ask how the system, operating exactly as designed, could harm the people whose data it processes. <a href="#fig-16-1">Figure 16.1</a> shows STRIDE and LINDDUN on the same data flow diagram.



<a id="fig-16-1"></a>

![STRIDE and LINDDUN on the same data flow diagram](../../assets/diagrams/rendered/ch16-linddun.png)

*Figure 16.1: STRIDE and LINDDUN on the same data flow diagram*



<a id="sec_16_1_1"></a>

### 16.1.1 Privacy Harms and Security Threats

**Definition.** Privacy harms are adverse effects on individuals arising from the processing of their personal data, whether through a breach or through legitimate but inappropriate processing.

**Purpose.** Distinguishing them from security threats ensures that architecture reviews look for both.

**What it includes.** Harms from breaches, such as identity theft and fraud. Harms from processing as designed, such as excessive profiling, discrimination, unexpected inferences, surveillance of employees, loss of control over one’s data and decisions people cannot understand or contest. Harms from linkage, where combining datasets reveals more than either alone. Harms to groups as well as individuals. The organization’s own staff and partners as possible sources of harm.

**Why it is needed.** A security review that finds no vulnerabilities says nothing about whether the system should process the data at all. Many privacy enforcement actions concern lawful-looking processing, not breaches.

The two disciplines share mechanisms but differ in their adversary. In security, the adversary is outside or acting outside their role. In privacy, the organization itself can be the source of harm. That is why privacy reviews ask questions that security reviews do not: is this data necessary, would customers expect this use, what could be inferred, and could the outcome be unfair?

<a id="sec_16_1_2"></a>

### 16.1.2 LINDDUN

**Definition.** <span data-source="linddun">LINDDUN</span> is a privacy threat modelling framework whose categories — linking, identifying, non-repudiation, detecting, data disclosure, unawareness and non-compliance — describe the main kinds of privacy threats.

**Purpose.** It gives architects a structured way to find privacy threats, comparable to STRIDE for security.

**What it includes.** Data flow diagrams of the system, as in security threat modelling (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Threat categories applied to each element and flow. Threat trees and examples for each category. Lighter variants for quick reviews and more thorough variants for high-risk systems. Mapping of identified threats to mitigations such as minimization, pseudonymization, transparency and user control.

The seven LINDDUN categories each name a different privacy threat, as the table shows with retail examples and typical mitigations.

<a id="tbl-16-1"></a>



Table 16.1: The seven LINDDUN privacy threat categories

| Category | Threat | Retail example | Typical mitigation |
|:---|:---|:---|:---|
| Linking | Data items or actions are linked to each other | Joining loyalty and web browsing histories | Separate pseudonyms per domain |
| Identifying | A person is identified from data | Re-identifying a customer from purchase patterns | Minimization, generalization |
| Non-repudiation | A person cannot deny an action when they should be able to | Permanent records of sensitive purchases | Limited retention, plausible deniability |
| Detecting | Someone learns that data about a person exists | Inferring membership from a service’s responses | Uniform responses |
| Data disclosure | Personal data is disclosed beyond what is needed | Sharing full profiles with a marketing partner | Minimization, purpose-based access |
| Unawareness | People do not know or control what happens to their data | Unexplained personalization | Transparency, user control |
| Non-compliance | Processing breaks law, policy or consent | Using data beyond its consented purpose | Purpose binding, privacy impact assessments |



**Why it is needed.** Without a structure, privacy reviews depend on the reviewer’s memory and tend to focus only on disclosure, missing threats such as linkage, inference and lack of transparency.

LINDDUN works best combined with the security threat model, not run separately. The same data flow diagram, reviewed once with security categories and once with privacy categories, gives both views at little extra cost. Linking and identifying threats are especially relevant to analytics and data products (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>), where datasets are combined by design.

<a id="sec_16_1_3"></a>

### 16.1.3 Purpose and Data Flow Mapping

**Definition.** Purpose and data flow mapping records, for each processing activity, the personal data used, the purpose, the legal basis, the systems and parties involved, and the flows between them.

**Purpose.** It provides the factual basis for privacy threat modelling, records of processing, impact assessments and data subject rights.

**What it includes.** Processing activities linked to applications and data stores in the inventory (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Purposes from a controlled catalogue, shared with the purpose-based access of <a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>. Legal bases, such as contract, legal obligation, legitimate interests or consent. Data categories, including special categories. Recipients, processors and transfers. Retention per purpose. Flows derived from integration and lineage metadata where possible.

**Why it is needed.** The <span data-source="eu-regulation-2016-679">GDPR</span> requires records of processing activities, but more importantly, every privacy mechanism — from consent enforcement to deletion — depends on knowing which systems process which personal data for which purpose.

Maintaining the map is the challenge. A record of processing written for compliance and never updated is useless for engineering. Generating as much as possible from system metadata — the application repository, data catalogue, integration platform and cloud resource tags — and asking owners only to confirm purposes and legal bases keeps it current.

<a id="sec_16_1_4"></a>

### 16.1.4 Privacy Impact Assessments

**Definition.** A privacy impact assessment evaluates the privacy risks of a processing activity and the measures to address them; a data protection impact assessment (DPIA) is the form required by the <span data-source="eu-regulation-2016-679">GDPR</span> for processing likely to result in a high risk.

**Purpose.** It ensures that high-risk processing is examined, mitigated and approved before it starts.

**What it includes.** Screening questions that decide whether a full assessment is needed. Description of the processing, its necessity and proportionality. Privacy threat modelling results. Measures to reduce risk. Consultation with the data protection officer. Residual risk and approval. Integration with the architecture review tiers of <a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>, so that one review covers security and privacy. Review when the processing changes.

**Why it is needed.** High-risk processing, such as large-scale profiling, systematic monitoring or new technologies, must be assessed under the GDPR, and doing it late leads to expensive redesign.

Assessments should produce architecture decisions, not only documents. An assessment that concludes “pseudonymize identifiers before analytics” or “retain location data for 30 days” should become a requirement in the design and a control that can be tested. Combining the privacy and security reviews into one design authority step, with shared templates, avoids two late reviews of the same design.

AI systems are a frequent trigger for assessment. Using personal data to train, fine-tune or ground a model, or using a model to profile customers or monitor staff, is likely to need a data protection impact assessment, and the <span data-source="eu-regulation-2024-1689">AI Act</span> adds a fundamental rights impact assessment for some deployers of high-risk systems. <span data-source="iso-iec-42005">ISO/IEC 42005:2025</span> gives guidance on AI system impact assessment that covers effects on individuals and groups more broadly. One assessment with privacy, security and AI questions, rather than three, keeps the findings consistent. The questions that matter most for architecture are which personal data reaches the model or its context, whether it can be extracted or memorized, how long prompts and outputs are logged, and how an erasure request reaches indexes, logs and fine-tuned models (<a href="#sec-data-subject-rights">Section 16.3</a>).

<a id="sec_16_1_5"></a>

### 16.1.5 Privacy by Design and by Default

**Definition.** Privacy by design builds privacy protections into systems from the start; privacy by default means that, without any action by the individual, only the personal data necessary for each purpose is processed.

**Purpose.** They make privacy a property of the architecture rather than a correction applied afterwards.

**What it includes.** Article 25 of the <span data-source="eu-regulation-2016-679">GDPR</span>, which requires both. <span data-source="iso-iec-31700-1">ISO 31700-1</span> for consumer products and services. Defaults that collect the minimum, share nothing optional and keep data for the shortest period. Privacy patterns such as minimization at collection, pseudonymization, aggregation, local processing and user dashboards. Paved-road components for consent, deletion and access requests. Privacy requirements in the baselines of <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>.

**Why it is needed.** Privacy added late is expensive and partial. Data already collected cannot be uncollected, and systems built without deletion are hard to retrofit.

Defaults are the strongest lever. Most customers never change settings, so whatever the system does by default is what happens to most data. A loyalty programme that defaults to personalized offers without explicit consent, or a mobile app that collects precise location when approximate location would do, sets the privacy outcome for millions of people with one design choice.

**Example.** The reference retailer added <span data-source="linddun">LINDDUN</span> categories to its threat modelling template, applying them in the same session as the security categories. Screening questions were added to tier 1 and tier 2 architecture briefs, so that the design authority reviewed privacy and security together. In the first year, 34 designs went through screening, 9 required a full DPIA, and 3 changed significantly as a result: a store footfall analysis moved from device identifiers to aggregated counts, a workforce scheduling tool dropped performance profiling, and a personalization feature changed to opt-in.

> [!WARNING]
>
> ### Common Pitfall
>
> Privacy review as a legal sign-off at the end. The DPIA is written after the design is built, by someone who was not involved, and its findings cannot be applied without rework. Screen designs at the brief stage and run privacy threat modelling with the architects, in the same session as security threat modelling.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how privacy threat modelling is integrated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate privacy review by the privacy team | Few high-risk processing activities; strong privacy team | Expert analysis; late, duplicated effort and weak link to design |
> | Combined security and privacy threat modelling | Most organizations with an architecture review process | One review, shared diagrams; reviewers need privacy training |
> | Self-service screening with escalation | Many low-risk changes by autonomous teams | Scales; depends on honest screening and spot checks |

<a id="sec-privacy-enhancing-technologies"></a>

## 16.2 Privacy-Enhancing Technologies

Privacy-enhancing technologies (PETs) let organizations use data while revealing less of it. They range from long-established techniques such as aggregation to newer cryptographic and statistical methods. Choosing among them requires understanding what each protects and what it costs. <a href="#fig-16-2">Figure 16.2</a> shows privacy-enhancing technology patterns.



<a id="fig-16-2"></a>

![Privacy-enhancing technology patterns](../../assets/diagrams/rendered/ch16-pets.png)

*Figure 16.2: Privacy-enhancing technology patterns*



<a id="sec_16_2_1"></a>

### 16.2.1 De-identification and Anonymization

**Definition.** De-identification removes or transforms identifying information in a dataset; anonymization is de-identification strong enough that individuals can no longer be identified by any means reasonably likely to be used.

**Purpose.** It allows data to be used or shared with reduced or, when truly anonymous, without data protection obligations.

**What it includes.** Removal of direct identifiers. Generalization of quasi-identifiers such as dates, postcodes and ages. Suppression of rare values. Aggregation to group level. Models such as k-anonymity and its refinements. Re-identification risk assessment against realistic attackers and available external data. Distinction from pseudonymization, which keeps the ability to re-identify (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>).

**Why it is needed.** Many uses of data, such as reporting, research and sharing with partners, do not need individuals to be identifiable.

True anonymization is harder than it appears. Studies have repeatedly shown that a few attributes, such as postcode, birth date and gender, or a handful of purchase records, identify most people. Removing names and customer numbers is pseudonymization at best. Anonymization claims should rest on a documented risk assessment, and data that cannot meet that standard should be treated as personal data with the protections of <a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>.

<a id="sec_16_2_2"></a>

### 16.2.2 Differential Privacy

**Definition.** Differential privacy is a mathematical guarantee that the output of an analysis changes only slightly whether or not any individual’s data is included, achieved by adding calibrated random noise.

**Purpose.** It allows statistics and models to be published or shared with a provable limit on what they reveal about any individual.

**What it includes.** A privacy budget, epsilon, that quantifies the permitted leakage and is consumed by each query. Noise mechanisms for counts, sums and other statistics. Central differential privacy, where a trusted curator adds noise, and local differential privacy, where each device adds noise before sending data. Libraries and platforms that manage budgets. Accuracy analysis for intended uses.

Central and local differential privacy place trust and noise in different places, as the table compares.

<a id="tbl-16-2"></a>



Table 16.2: Central and local differential privacy compared

| Variant | Who adds noise | Trust required | Accuracy |
|:---|:---|:---|:---|
| Central | A trusted curator, after collecting raw data | The curator sees raw data | Higher for the same budget |
| Local | Each device, before sending | None in the collector | Lower; needs many contributors |



**Why it is needed.** Aggregates and models can leak information about individuals through repeated or carefully designed queries. Differential privacy bounds that leakage regardless of the attacker’s background knowledge.

Differential privacy is powerful but demanding. Choosing an epsilon is a policy decision with no universal answer; small datasets lose accuracy quickly; and every query spends budget. It suits published statistics, clean-room outputs and telemetry from large populations. For internal analysis by trusted staff under access controls, pseudonymization and purpose-based access are usually more practical.

<a id="sec_16_2_3"></a>

### 16.2.3 Secure Computation and Homomorphic Encryption

**Definition.** Secure multi-party computation lets several parties compute a joint result without revealing their inputs to each other; homomorphic encryption allows computation on encrypted data without decrypting it.

**Purpose.** They enable collaboration and outsourcing of computation where no party, including the operator, should see the raw data.

**What it includes.** Private set intersection, used to find common customers between two organizations without revealing the rest. Secure aggregation of contributions from many parties. Fully and partially homomorphic encryption schemes for specific computations. Trusted execution environments as an alternative based on hardware rather than cryptography (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>). Performance and complexity assessment.

**Why it is needed.** Some collaborations, such as measuring the effect of advertising on in-store sales, require combining data from parties that must not share it.

These technologies are maturing but remain specialized. Private set intersection is used in production for advertising measurement and contact matching; fully homomorphic encryption remains costly for general workloads. Architects should consider them for specific, high-value collaborations, often delivered through clean-room products, rather than as general platforms. Confidential computing is often the more practical choice where its trust assumptions are acceptable.

<a id="sec_16_2_4"></a>

### 16.2.4 Federated and On-Device Processing

**Definition.** Federated and on-device processing keep personal data on the individual’s device or at its source, sending only results, models or aggregates to central systems.

**Purpose.** They avoid central collection of data that is only needed for local computation.

**What it includes.** On-device personalization, such as ranking recommendations in a mobile app from local history. Federated learning, where models are trained on devices or at sites and only updates are aggregated. Secure aggregation and differential privacy for those updates. Edge processing in stores, such as counting footfall locally and sending only counts. Assessment of what updates and results reveal.

**Why it is needed.** Data that is never collected centrally cannot be breached centrally, repurposed or demanded by others.

Edge processing is often simpler than it sounds. A store camera system that counts people locally and sends hourly counts achieves the business goal of footfall analysis without central video storage. The architecture question is whether the central system needs the raw data or only a result, and in many cases a result suffices.

<a id="sec_16_2_5"></a>

### 16.2.5 Synthetic Data and Choosing a Technology

**Definition.** Synthetic data is artificially generated data that reproduces statistical properties of a real dataset without containing its records; choosing a technology means matching PETs to the use case, risk and cost.

**Purpose.** It helps architects select the least complex technology that adequately protects the data for a given use.

**What it includes.** Synthetic data for testing, development, demonstrations and some analytics (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Evaluation of utility and of residual disclosure risk, since generators can memorize rare records. A decision guide covering the use case, who receives outputs, the level of trust in the operator and the accuracy required. Combinations, such as pseudonymization plus purpose-based access internally and differential privacy for external outputs.

**Why it is needed.** PETs are often proposed as answers before the question is clear. A decision guide keeps choices proportionate.

The simplest adequate technique usually wins. Aggregation, minimization and pseudonymization solve most problems. Differential privacy, secure computation and confidential computing earn their complexity where outputs leave the organization, parties do not trust each other, or data is especially sensitive. A decision record should state why the chosen technique is sufficient and which simpler options were rejected.

**Example.** The reference retailer published a PET decision guide with five patterns: aggregation, pseudonymization with purpose-based access, synthetic data for testing, a differentially private statistics service for published reports, and clean rooms for partner analysis. The store footfall analysis counted visitors on store edge devices and sent hourly counts. An advertising measurement with a media partner used private set intersection through the partner’s clean room, returning only aggregated uplift figures. Synthetic customer data generated for the loyalty platform’s test environment passed a memorization check before use.

> [!WARNING]
>
> ### Common Pitfall
>
> Calling pseudonymized data “anonymous”. Names and customer numbers are removed, the dataset is labelled anonymous, and it is shared with a partner or kept indefinitely. Purchase histories and postcodes identify people easily. Treat such data as personal data unless a documented re-identification assessment supports the anonymity claim.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a privacy-enhancing technology for sharing results with a partner.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Aggregated reports with minimum group sizes | Partner needs only summary figures | Simple and understood; limited detail and repeated-query risk |
> | Clean room with private set intersection | Both parties contribute individual-level data to a joint measurement | Neither side sees the other’s records; product cost and setup |
> | Differentially private outputs | Results will be published or widely shared | Provable leakage bound; accuracy loss and budget management |

<a id="sec-data-subject-rights"></a>

## 16.3 Data Subject Rights at Scale

Individuals have rights over their personal data: to access it, correct it, erase it, receive it in portable form, object to its use and withdraw consent. Honouring these rights for millions of customers and thousands of employees across a hundred or more systems is an architectural problem, not an administrative one. <a href="#fig-16-3">Figure 16.3</a> shows handling a data subject request across systems.



<a id="fig-16-3"></a>

![Handling a data subject request across systems](../../assets/diagrams/rendered/ch16-dsr-flow.png)

*Figure 16.3: Handling a data subject request across systems*



<a id="sec_16_3_1"></a>

### 16.3.1 Rights, Deadlines and Volumes

**Definition.** Data subject rights are the rights granted to individuals by data protection law, each with conditions, exceptions and response deadlines.

**Purpose.** Understanding them precisely lets architects design services that meet obligations without over- or under-delivering.

**What it includes.** Under the <span data-source="eu-regulation-2016-679">GDPR</span>, the rights of access, rectification, erasure, restriction, portability and objection, and rights related to automated decision-making. Response within one month, extendable by two further months for complex or numerous requests. Exceptions, such as legal obligations to retain records. Expected volumes by right and by population, such as customers, employees and job applicants. Channels through which requests arrive. Measures of timeliness and completeness.

**Why it is needed.** A design built for a handful of requests a month collapses when a campaign, a breach notification or a viral post brings thousands.

Volumes vary with events. Erasure requests rise after news of a breach; access requests rise when former employees are in disputes. Designing for several times the normal volume, with automation for the common cases and human handling for the complex ones, keeps the organization within deadlines when it matters most.

<a id="sec_16_3_2"></a>

### 16.3.2 Verifying Requesters

**Definition.** Requester verification confirms that a person making a data subject request is the data subject, or is authorized to act for them.

**Purpose.** It prevents data subject rights from becoming a channel for disclosing or destroying someone else’s data.

**What it includes.** Verification through the existing customer or employee identity where the person has an account (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>). Proportionate checks for people without accounts, using information the organization already holds rather than collecting new identity documents. Procedures for authorized agents and representatives. Protection against social engineering of support staff. Logging of verification decisions.

**Why it is needed.** Access requests are a known vector for obtaining other people’s data, and erasure requests can be abused to destroy evidence or disrupt accounts.

Verification should not create new privacy risks. Asking every requester for a copy of a passport collects sensitive data the organization did not hold before. Signing in to an existing account, or confirming control of the email address and a recent order, usually provides adequate assurance for customers. Stronger checks belong to requests with greater consequences, such as access to employee records.

<a id="sec_16_3_3"></a>

### 16.3.3 Locating Personal Data

**Definition.** Locating personal data means finding every record about a data subject across the organization’s systems, using identifiers that link those records.

**Purpose.** It makes complete responses to access and erasure requests possible.

**What it includes.** An identity graph that links a person’s identifiers across systems: customer number, loyalty card, email addresses, phone numbers, device identifiers, employee number. The personal data inventory and processing map (<a href="#sec_16_1_3">16.1.3</a>). Discovery results for unstructured stores (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Matching rules, with confidence levels and human review for uncertain matches. Coverage of SaaS services, processors and backups.

**Why it is needed.** A response that misses a system breaks the law; a response that includes another person’s data is a breach.

Matching is where errors happen. Customers share email addresses within households, change phone numbers and hold several accounts. Matching on verified account identifiers, using weaker identifiers only to find candidates for review, avoids both incomplete answers and deletion of the wrong person’s data. The identity graph is itself sensitive and should be protected as restricted data.

<a id="sec_16_3_4"></a>

### 16.3.4 Request Orchestration

**Definition.** Request orchestration coordinates the processing of a data subject request across all systems that hold the person’s data, tracks progress and assembles evidence.

**Purpose.** It turns a request into a reliable, auditable workflow instead of a series of emails.

**What it includes.** A privacy request service that receives requests, verifies requesters and creates tasks. Connectors to systems, through APIs or events, that export, correct or delete data. Manual tasks for systems without connectors. Tracking of deadlines and escalation. Assembly of access responses in readable and portable formats. Evidence of completion per system. Reporting of volumes, timeliness and exceptions.

**Why it is needed.** Manual coordination does not scale and leaves no reliable evidence. Each missed system or deadline is a compliance failure and a loss of trust.

Connectors should be a standard part of every system that holds personal data. A paved-road requirement that new applications expose export and delete operations for a data subject, or subscribe to a deletion event, prevents the backlog of manual tasks from growing. Commercial privacy platforms provide orchestration and many SaaS connectors; the architecture work lies in connecting internal systems and defining what each must do.

<a id="sec_16_3_5"></a>

### 16.3.5 Consent, Objection and Preference Propagation

**Definition.** Consent, objection and preference propagation distributes changes in a person’s choices — consent withdrawn, objection to direct marketing, preference updated — to every system that relies on them.

**Purpose.** It ensures that a person’s decision takes effect everywhere, promptly.

**What it includes.** A consent and preference service as the source of truth (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>). Events published on change, consumed by marketing, analytics, data products and partners. Enforcement at the point of use, such as campaign selection checking consent at send time. Propagation to processors and partners through APIs or contractual processes. Monitoring of lag and failures. Evidence of when each system applied the change.

**Why it is needed.** Withdrawn consent that reaches the campaign tool a week later, or never reaches a partner, results in unlawful processing and complaints.

Checking at the point of use is more robust than relying on propagation alone. A copy of consent status in a downstream system can be stale; a check against the consent service, or a consent filter applied in the data product as in <a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>, uses the current value. Propagation still matters for systems that cannot check in real time, and its lag should be measured.

**Example.** The reference retailer received about 1,900 erasure requests and 700 access requests a month from customers, and smaller numbers from employees and applicants. Requests had been handled by the privacy team through email and spreadsheets, with a median completion time of 41 days and frequent extensions. Customers verified requests by signing in to their account or confirming their email and a recent order. The identity graph was built from the customer data product’s identity resolution. The consent service already published events to 14 systems (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>), and campaign selection was changed to check consent at send time.

> [!WARNING]
>
> ### Common Pitfall
>
> Matching requesters to records by email address alone. Household members share addresses, and an erasure request deletes the wrong person’s loyalty history, or an access response discloses someone else’s orders. Match on verified account identifiers, and send uncertain matches to human review.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how systems participate in data subject requests.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual tasks per system | Few systems or rare requests | No integration cost; slow, error-prone and weak evidence |
> | Orchestrator calling system APIs | Systems can expose export and delete operations | Reliable and auditable; connector work for each system |
> | Event-driven, systems subscribe to request events | Many autonomous teams and systems | Scales and decouples; needs completion acknowledgements and monitoring |

<a id="sec-retention-deletion"></a>

## 16.4 Retention, Deletion and Sanitization

Deletion is the privacy control that most often fails silently. Records are marked as deleted but remain in tables, copies, logs and backups. A deletion architecture defines what deletion means for each kind of data, implements it consistently and proves that it happened. <a href="#fig-16-4">Figure 16.4</a> shows retention and deletion of customer data.



<a id="fig-16-4"></a>

![Retention and deletion of customer data](../../assets/diagrams/rendered/ch16-retention.png)

*Figure 16.4: Retention and deletion of customer data*



<a id="sec_16_4_1"></a>

### 16.4.1 Retention Rules as Code

**Definition.** Retention rules as code express retention periods and their triggers in machine-readable form, linked to data categories and purposes, and executed automatically.

**Purpose.** They make retention schedules enforceable and auditable rather than aspirational.

**What it includes.** Retention periods per data category and purpose, from the schedule in <a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>. Triggers, such as end of contract, last activity, account closure or end of a legal retention period. Rules stored in a shared service or library that systems query. Scheduled jobs that apply deletion or anonymization. Exceptions, such as legal holds (<a href="#sec_16_4_4">16.4.4</a>). Reports of records past retention per system.

**Why it is needed.** Retention schedules written in policy documents are rarely implemented. Data accumulates, and with it the impact of every breach and the cost of every access request.

The trigger is often harder than the period. “Seven years after the end of the customer relationship” requires knowing when the relationship ended, which may depend on the last order, the loyalty programme status and open disputes across several systems. Defining triggers as events from systems of record, published once and consumed by all holders of the data, avoids each system inventing its own interpretation.

<a id="sec_16_4_2"></a>

### 16.4.2 Deletion Semantics

**Definition.** Deletion semantics define what deleting a record means in each system: soft deletion, hard deletion, anonymization or cryptographic erasure.

**Purpose.** They make deletion consistent and honest across systems.

**What it includes.** Soft deletion, which hides a record while keeping it, acceptable only as a short holding step. Hard deletion, which removes the record from the live store. Anonymization, which keeps non-identifying data such as sales totals while removing the link to the person. Crypto-shredding, which destroys a per-person or per-tenant key so that encrypted data becomes unreadable (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>). Cascading rules for related records. Treatment of derived data, caches, search indexes and analytics copies.

**Why it is needed.** “Deleted” means different things in different systems. Without defined semantics, a system that only hides records reports the same result as one that removes them.

Anonymization is often the right answer for transactional data. Sales records are needed for finance, stock and tax, but the link to the customer is not. Replacing the customer reference with a non-reversible placeholder keeps the business data and removes the personal data. Crypto-shredding suits data that is hard to delete selectively, such as event streams and archives, but only if each person’s data is encrypted under its own key from the start.

<a id="sec_16_4_3"></a>

### 16.4.3 Backups, Logs and Copies

**Definition.** Deletion in backups, logs and copies extends deletion to data held outside live systems, where selective deletion is often impractical.

**Purpose.** It ensures that deleted data does not reappear after a restore and does not persist indefinitely in secondary stores.

**What it includes.** Backup retention periods short enough that deleted data ages out in a known time. A deletion log of identifiers deleted since each backup, reapplied automatically after any restore. Backups treated as “beyond use”: protected, not accessed for other purposes and expired on schedule. Log retention and redaction of personal data at source (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Inclusion of exports, caches, search indexes and data platform copies in deletion workflows. Crypto-shredding for immutable stores.

**Why it is needed.** A customer deleted from production but restored from last month’s backup reappears with all their data, as if they had never asked.

Regulators generally accept that backups cannot be edited record by record, provided data is not restored into use and expires on schedule. The deletion log is the key mechanism: it lets the organization restore a system and immediately reapply all deletions since the backup was taken. It must itself be minimal, holding identifiers and dates rather than personal data.

<a id="sec_16_4_4"></a>

### 16.4.4 Legal Holds and Conflicting Obligations

**Definition.** Legal holds suspend deletion of specific data because of litigation, investigation or regulatory requirement; conflicting obligations arise when one law requires deletion and another requires retention.

**Purpose.** They let the organization meet retention duties without blocking deletion of everything else.

**What it includes.** Holds applied to specific people, records or matters, not to whole systems. Integration of holds with retention jobs and deletion workflows, so that held data is skipped and reported. Release of holds when the matter closes. Rules for partial deletion when some data must be kept, such as keeping invoices for tax law while deleting marketing profiles. Records of the legal basis for retaining each category.

**Why it is needed.** Blanket holds and “keep everything just in case” defeat retention. Precise holds and partial deletion keep only what is required.

Partial deletion is the common case. A customer’s erasure request rarely means deleting every trace: invoices, payment records and warranty information may have to be kept for years under tax and consumer law. The response should delete or anonymize everything not required, restrict access to what remains, and explain this to the customer.

<a id="sec_16_4_5"></a>

### 16.4.5 Sanitization and Verification

**Definition.** Sanitization renders data on storage media unrecoverable; verification confirms that deletion and sanitization achieved their intended result.

**Purpose.** They provide assurance that deleted data is actually gone.

**What it includes.** Sanitization methods for media at end of life, following <span data-source="nist-sp-800-88r2">NIST SP 800-88</span> Revision 2: clear, purge and destroy (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>). Cryptographic erase for encrypted media. Certificates of sanitization from disposal providers. Verification of deletion in systems through sampling and automated checks, such as searching for deleted identifiers in live stores and the data platform. Evidence attached to data subject requests and retention reports.

The three sanitization methods of NIST SP 800-88 differ in strength and in what remains usable afterwards, as the table shows.

<a id="tbl-16-3"></a>



Table 16.3: The NIST SP 800-88 sanitization methods

| Method | What it does | Media reusable | Typical use |
|:---|:---|:---|:---|
| Clear | Overwrites or resets data against simple recovery | Yes | Reuse inside the organization |
| Purge | Makes recovery infeasible even with laboratory techniques; includes cryptographic erase | Yes | Media leaving the organization’s control |
| Destroy | Physically destroys the media | No | Failed media or the most sensitive data |



**Why it is needed.** Deletion without verification is a claim. Audits, regulators and customers may ask the organization to prove that data is gone.

Automated verification catches the systems that drift. A weekly job that searches the data platform, search indexes and main stores for a sample of identifiers deleted in the previous month finds copies that deletion workflows missed. The findings improve connectors and the inventory, and they show regulators that deletion is managed rather than assumed.

**Example.** The reference retailer stored retention rules in a shared service that systems queried by data category and trigger. Order records were anonymized rather than deleted after the retention period required for finance, and marketing profiles were deleted 24 months after the customer’s last activity. Backups of customer systems were kept for 35 days, and a deletion log was reapplied automatically after every restore. Legal holds were applied per matter through the same service. A weekly verification job sampled 500 deleted identifiers and searched for them in the data platform and the main customer stores.

> [!WARNING]
>
> ### Common Pitfall
>
> Soft deletion reported as deletion. Applications set a “deleted” flag, the data remains in tables and every downstream copy, and reports show deletion requests as completed. Define deletion semantics per system, use soft deletion only as a short holding step, and verify that data is gone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a category of personal data is deleted.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hard deletion | Profiles and data with no further business or legal need | Clean removal; cascades and copies must be handled |
> | Anonymization in place | Transactional data needed for finance, stock or statistics | Keeps business value; anonymization must be robust |
> | Crypto-shredding | Immutable stores, event streams and archives | Deletion without rewriting data; requires per-person keys from the start |

<a id="sec-transfers-residency"></a>

## 16.5 Transfers and Residency

Personal data travels: to cloud regions, SaaS providers, support teams, partners and affiliates in other countries. Data protection law restricts transfers outside the European Economic Area, and some contracts and regulators require data to stay in specific locations. Architecture decides where data is stored, processed and accessed from, and how that is proven. <a href="#fig-16-5">Figure 16.5</a> shows residency and transfer controls for personal data.



<a id="fig-16-5"></a>

![Residency and transfer controls for personal data](../../assets/diagrams/rendered/ch16-residency.png)

*Figure 16.5: Residency and transfer controls for personal data*



<a id="sec_16_5_1"></a>

### 16.5.1 Transfer Mechanisms and Assessments

**Definition.** Transfer mechanisms are the legal instruments that allow personal data to be transferred outside the European Economic Area; transfer impact assessments evaluate whether the destination’s laws and practices undermine the protection those instruments provide.

**Purpose.** They make international processing lawful and its risks understood.

**What it includes.** Adequacy decisions, including the EU–US Data Privacy Framework for certified organizations, which remains subject to legal challenge. Standard contractual clauses and binding corporate rules. Transfer impact assessments that consider government access to data in the destination. Supplementary measures, such as encryption with keys held in the EEA and pseudonymization before transfer. A register of transfers linked to the processing map (<a href="#sec_16_1_3">16.1.3</a>).

**Why it is needed.** Transfers happen through ordinary design choices: a SaaS service with support in another country, a cloud region outside the EEA, a monitoring tool that sends telemetry abroad. Each needs a mechanism and an assessment.

Architecture provides the supplementary measures that make transfers defensible. Data encrypted with keys the provider cannot access (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>), pseudonymized before it leaves, or processed only in EEA regions reduces the risk that a transfer mechanism alone cannot address. Recording these measures with each transfer allows assessments to be updated quickly when legal conditions change.

<a id="sec_16_5_2"></a>

### 16.5.2 Data Residency Architecture

**Definition.** Data residency architecture controls the geographic location where data is stored and processed, through region choices, policies and monitoring.

**Purpose.** It ensures that data stays in the locations required by law, contract or policy.

**What it includes.** Approved regions per data classification and category. Organization-level policies in cloud landing zones that deny resource creation outside approved regions (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>). Residency settings in SaaS services, where available. Attention to backups, replicas, logs, support copies and disaster recovery regions. Monitoring of data location through posture tools and provider reports. Documentation of residency per system for customers and regulators.

**Why it is needed.** Data drifts across regions through default settings, global services and disaster recovery configurations. Without enforcement, residency claims become inaccurate.

Global services are the common exception. Identity, content delivery, email security and monitoring services often process data globally by design. Residency architecture should identify them, assess what data they handle, apply transfer mechanisms and minimize what they receive, rather than pretend that all processing stays in one region.

<a id="sec_16_5_3"></a>

### 16.5.3 Access from Other Countries

**Definition.** Access from other countries covers remote access to personal data by staff, suppliers and providers located outside the region where the data is stored.

**Purpose.** It recognizes that remote access is a transfer and controls it accordingly.

**What it includes.** Support and operations staff of providers and suppliers in other countries. The organization’s own staff travelling or working abroad. Just-in-time, approved and logged access for provider support. Provider controls that restrict support access to staff in specific regions. Key management that prevents provider staff from reading data without the organization’s cooperation (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Monitoring and reporting of access by location.

**Why it is needed.** Data stored in an EEA region but readable by support engineers elsewhere is still transferred. Regulators and customers increasingly ask who can access data, not only where it is stored.

Provider support access is often the largest exposure. Contracts and provider settings that require approval for support access, limit it to specific regions, and log it in the organization’s own audit trail turn an invisible risk into a managed one. For the most sensitive data, external key management makes support access technically dependent on the organization.

<a id="sec_16_5_4"></a>

### 16.5.4 Processors and Sub-Processors

**Definition.** Processors handle personal data on behalf of the organization; sub-processors are the processors’ own suppliers that also handle the data.

**Purpose.** Managing them ensures that privacy obligations extend through the supply chain.

**What it includes.** Data processing agreements with each processor. Registers of sub-processors and notification of changes. Assessment of security and privacy controls proportionate to the data (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>). Requirements for deletion or return of data at the end of the contract. Audit rights and certifications such as ISO/IEC 27701. Integration of processors into data subject request and deletion workflows.

**Why it is needed.** Many breaches and violations occur at processors, and the organization remains responsible as controller.

Sub-processor changes deserve monitoring. A SaaS provider that adds a sub-processor in another country changes the transfer picture without any change by the organization. Subscribing to sub-processor notifications, reviewing them against the transfer register and objecting where needed keeps the picture accurate.

<a id="sec_16_5_5"></a>

### 16.5.5 Sovereignty and Exit

**Definition.** Sovereignty requirements limit the influence of foreign jurisdictions and providers over data and services; exit capability is the ability to move data and processing away from a provider.

**Purpose.** They protect the organization’s control over its data against legal, political and commercial change.

**What it includes.** Assessment of exposure to foreign laws that can compel providers to disclose data. Sovereign or regionally operated cloud offerings where required. Encryption and key custody that keep data unreadable without the organization. Portability of data in standard formats. Exit plans for critical providers, aligned with enterprise exit planning. Rights under the EU <span data-source="eu-regulation-2023-2854">Data Act</span> to switch between data processing services.

**Why it is needed.** Legal conditions for transfers have changed several times in a decade, and may change again. An architecture that can adapt — by moving data, changing keys or switching providers — reduces the cost of each change.

Sovereignty is a spectrum, not a switch. Most data needs only EEA residency and good key management; a small set may justify sovereign offerings or external keys. Applying the strongest option everywhere wastes money and features; applying none leaves the organization exposed when conditions change. The classification and transfer register should drive the choice per data category.

**Example.** The reference retailer’s processing map listed 31 transfers outside the EEA, mostly SaaS support and global security services. Each had a transfer impact assessment recorded with its supplementary measures. Landing zone policies restricted personal data to EU regions (<a href="ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a>), and three SaaS services were moved to EU data residency options. Provider support access to the customer data product required approval and was logged in the retailer’s own audit trail. Sub-processor notifications from 40 processors fed the transfer register, and one notification led to an objection and a change of the provider’s support location.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating residency as storage location only. Data is stored in an EU region, the residency box is ticked, and support engineers, monitoring tools and disaster recovery copies outside the region are ignored. Map where data is stored, processed and accessed from, and apply transfer controls to each.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the residency and sovereignty level for a data category.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Global processing with transfer mechanisms | Low-sensitivity data in global services | Full features and resilience; depends on legal mechanisms that may change |
> | Regional residency with customer-managed keys | Personal and confidential data | Meets most obligations; global support and services still need controls |
> | Sovereign offerings or external key management | Data with strict legal, contractual or public-sector requirements | Strongest control; cost, fewer features and operational effort |

<a id="sec-privacy-worked-example"></a>

## 16.6 Worked Example — Deletion Across 150 Applications

**Context and constraints.** The reference retailer received about 1,900 customer erasure requests a month, rising to over 5,000 in the month after a competitor’s widely reported breach. The privacy team handled them by email and spreadsheets, sending tasks to system owners. Median completion was 41 days, beyond the one-month deadline without extension. Discovery (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>) had found personal data in 410 stores across 86 of the 150 applications, including 19 SaaS services. Order and payment records had to be kept for finance and tax purposes, and the customer data product, the loyalty platform and the acquired customer accounts (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>) all held overlapping identities. The data protection officer wanted requests completed within 14 days, with evidence per system, within one year.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-16-4"></a>



Table 16.4: Options considered for deletion across 150 applications

| Option | Description | Main drawback |
|:---|:---|:---|
| Improve the manual process | Ticketing workflow with tasks per system owner and deadline tracking | Still slow and dependent on dozens of owners; weak evidence |
| Crypto-shredding everywhere | Encrypt each customer’s data under a per-customer key and destroy it on erasure | Requires redesigning most systems; impractical for SaaS and existing data |
| Central orchestration with connectors and deletion semantics | Privacy request service, identity graph, connectors or events per system, defined semantics and verification | Connector work for 86 applications; governance of semantics per system |



**Outcome.** The retailer chose central orchestration. A privacy request service received requests from the customer account portal and the contact centre, verified requesters through customer identity, and resolved identifiers through the identity graph built from the customer data product. Each application with personal data was given deletion semantics: hard deletion for profiles and marketing data, anonymization for order and payment records after their legal retention, and crypto-shredding for the event streams of the order platform, which already encrypted customer payloads per customer. Fifty-four internal applications received connectors or subscribed to a deletion event, 19 SaaS services were connected through their privacy APIs, and 13 legacy applications kept documented manual tasks with deadlines. Backups expired after 35 days, and a deletion log was reapplied after any restore. A weekly verification job searched for samples of deleted identifiers. New applications holding personal data had to support the deletion event to pass the architecture review.

**Costs and measures.** The work took about 11 months and cost about 0.9 million euros, mostly in connector development and changes to legacy applications. Median completion of erasure requests fell from 41 days to 6, and 97% of requests completed without manual tasks. Each completed request carried evidence from every system. The post-breach spike of more than 5,000 requests a month was absorbed without extensions. Weekly verification found deleted identifiers in 4 places in the first two months, including a search index and a marketing export folder, all added to the workflows; later samples were clean.

**Failure scenario.** Two months after go-live, an erasure request from one customer deleted the loyalty history and preferences of 23 other customers in the same households. The acquired customer accounts included shared household email addresses (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>), and the identity graph had linked accounts by email where no stronger identifier existed. Loyalty points were restored from the loyalty platform’s backup and the deletion log was corrected, but the affected customers had already received account closure messages, and the incident was recorded and assessed by the data protection officer. The team changed matching to require verified account identifiers, sent requests with multiple candidate matches to human review, and introduced a 14-day holding period with soft deletion in high-impact systems before irreversible deletion, still within the deadline.

> [!NOTE]
>
> ### Review Checklist — Privacy Engineering Architecture
>
> - □ Privacy threat modelling with <span data-source="linddun">LINDDUN</span> runs alongside security threat modelling, and screening happens at the brief stage.
> - □ Processing activities, purposes and legal bases are mapped from system metadata and kept current.
> - □ A PET decision guide favours the simplest adequate technique, and anonymity claims rest on re-identification assessments.
> - □ Data subject requests are orchestrated across all systems holding personal data, with verified requesters and reviewed matches.
> - □ Consent and objection are checked at the point of use and propagated with measured lag.
> - □ Retention rules are code, deletion semantics are defined per system, backups age out and deletions are reapplied after restores.
> - □ Transfers, residency, remote access and sub-processors are mapped, assessed and enforced through platform controls.

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- Privacy threat models ask not only how an attacker could compromise data, but also how the system, working as designed, could harm the people whose data it holds.
- Privacy-enhancing technologies let organizations use data while revealing less of it, from aggregation to cryptographic and statistical methods.
- Honouring data subject rights for millions of customers across many systems is an architecture problem, not only a process.
- Deletion is the privacy control that most often fails silently, because records remain in tables, copies, logs and backups.
- Transfers and residency rules restrict where personal data can go and who can reach it.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  How does a privacy threat model differ from a security threat model, and how can the two be combined (<a href="#sec-privacy-threat-modelling">Section 16.1</a>)?
2.  When are aggregated reports, a clean room or differentially private outputs the right way to share results with a partner (<a href="#sec-privacy-enhancing-technologies">Section 16.2</a>)?
3.  What are the trade-offs between manual tasks, an orchestrator and event-driven participation for data subject requests (<a href="#sec-data-subject-rights">Section 16.3</a>)?
4.  When is crypto-shredding a better deletion method than hard deletion or anonymization (<a href="#sec-retention-deletion">Section 16.4</a>)?
5.  In the deletion across 150 applications, why did one erasure request delete data of 23 other customers, and how were matching and deletion changed (<a href="#sec-privacy-worked-example">Section 16.6</a>)?

<a id="sec_16_8"></a>

## 16.8 Further Reading

<!-- library:further-reading ch16 -->

- Wuyts, K., Sion, L. and Joosen, W. *LINDDUN: Privacy Threat Modeling Framework*. DistriNet, KU Leuven, current version.
- ISO/IEC 27701:2025. *Privacy Information Management Systems — Requirements and Guidance*.
- ISO 31700-1:2023, *Consumer protection — Privacy by design for consumer goods and services — Part 1: High-level requirements*.
- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- National Institute of Standards and Technology. *NIST Privacy Framework*, Version 1.1. NIST CSWP 40, December 2026 (Version 1.0, January 2020, archived).
- National Institute of Standards and Technology. *Guidelines for Media Sanitization*. NIST Special Publication 800-88 Revision 2, 2025.
- Dwork, C. and Roth, A. *The Algorithmic Foundations of Differential Privacy*. Foundations and Trends in Theoretical Computer Science, 2014.

<!-- /library -->

- Section 16.2 in the data trilogy: *Data Governance Handbook*, [Section 11.5, Privacy-Enhancing Technologies](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch11-de-identification-and-obfuscation.md#sec-privacy-enhancing-technologies).
- Section 16.3 in the data trilogy: *Data Governance Handbook*, [Section 10.4, Data Subject Rights at Scale](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch10-privacy-governance.md#sec-data-subject-rights).
- Section 16.4 in the data trilogy: *Data Governance Handbook*, [Section 15.4, Disposal and Defensible Deletion](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch15-data-lifecycle-management.md#sec-disposal-and-defensible-deletion) and [Section 16.5, Proving Deletion](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-proving-deletion).
- Section 16.5 in the data trilogy: *Data Governance Handbook*, [Section 13.1, Residency and Sovereignty](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.md#sec-residency-and-sovereignty) and [Section 13.2, International Transfers](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.md#sec-international-transfers).

---

← [15. Cryptography and Key Management](ch15-cryptography-and-key-management.md) · [Contents](../../README.md) · [17. Application and API Security Architecture](ch17-application-and-api-security.md) →
