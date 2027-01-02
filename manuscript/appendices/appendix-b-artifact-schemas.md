← [Appendix A — Worked Security Cases on the Reference Scenario](appendix-a-worked-security-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Security Architecture Artifact Schemas

The schemas in this appendix describe what each security architecture artifact should contain and what to write in every section. They are checklists of sections, not a mandate to fill all of them: match the depth to the risk tier of the system or decision, mark a section not applicable with the reason, and delete sections that no reader will use. Each schema states the section, the content expected and the quality check a reviewer applies. The chapters define the artifacts and explain when to use them; this appendix is the working outline.

**Using a schema.** Copy the section names into your template or repository metamodel, keep identifiers stable so that risks, controls, exceptions and decisions can link to each other, and record the artifact’s owner, status, classification and review date in its header. A section that is empty and not marked not applicable is a defect, because a reader cannot tell whether the omission was deliberate. Where the repository or the control framework holds the same information as structured data, such as control mappings or key inventories, the artifact should link to it rather than copy it. Security artifacts often describe weaknesses: classify them, restrict their distribution to the people who need them, and keep them out of public repositories.

**Scope of this appendix.** The schemas cover the artifacts that the practice reuses most: the security architecture document, security brief, threat model record, trust boundary model, security risk record, control mapping, security exception, key management plan, security debt item and recovery plan for an important business service. Enterprise artifacts such as principles, standards and dispensations are defined in the *Enterprise Architecture Handbook*’s <a href="#sec_app_b">Appendix B</a>; solution artifacts such as high-level designs and decision records in the *Solutions Architecture Handbook*’s <a href="#sec_app_b">Appendix B</a>.

<a id="sec_b_1"></a>

## B.1 Security Architecture Document

A security architecture document describes how one important system or service is protected: the risks it faces, the controls that treat them, where they sit and how they are assured (Sections <a href="../chapters/ch01-security-architecture-foundations.md#sec_1_1_4">1.1.4</a> and <a href="../chapters/ch01-security-architecture-foundations.md#sec_1_5_2">1.5.2</a>).

<a id="tbl-b-1"></a>



Table B.1: Schema for a security architecture document

| Section | What to write | Quality check |
|:---|:---|:---|
| Scope and context | The system or service, its business owner, the important business services it supports and its review tier | Scope is bounded; supported services and tier are stated |
| Security objectives | Business attributes or objectives with targets, including privacy, resilience and safety where relevant | Each objective is measurable and traced to a business need |
| Assets and data | Assets, data classes and their classification, crown jewels in scope | Every data store is classified and owned |
| Trust boundaries and flows | Zones, boundaries, identities and the flows that cross them (<a href="#sec_b_4">Appendix B.4</a>) | Every external and cross-zone flow is authenticated and authorized |
| Threats and attack paths | Summary of the threat model and the attack paths to crown jewels (<a href="#sec_b_3">Appendix B.3</a>) | Threats are specific to the system, not a generic list |
| Controls | Controls by function and layer, inherited platform controls and system-specific controls | Each significant threat has at least one control or a recorded acceptance |
| Identity and access | Authentication, authorization, privileged and workload access | Follows the identity standards; deviations recorded |
| Data protection and keys | Encryption, tokenization, key ownership and the key management plan (<a href="#sec_b_8">Appendix B.8</a>) | Key loss and recovery are addressed |
| Telemetry and response | Events the system must log, detection hooks and containment points | Security operations have accepted the telemetry |
| Resilience and recovery | Backups, recovery order and dependencies, recovery objectives | Recovery has been tested or a test is scheduled |
| Residual risks and exceptions | Risks accepted, open exceptions and their expiry | Each acceptance has an authorized owner and a date |
| Assurance | Reviews, tests and evidence that show the controls work | Evidence is current and covers the full population |



<a id="sec_b_2"></a>

## B.2 Security Brief

A security brief gives an initiative its security context before design starts: the baseline that applies, the patterns to use, the threat-modelling depth and the review checkpoints (Sections <a href="../chapters/ch02-security-architecture-practice.md#sec_2_3_1">2.3.1</a> and <a href="../chapters/ch02-security-architecture-practice.md#sec_2_3_2">2.3.2</a>).

<a id="tbl-b-2"></a>



Table B.2: Schema for a security brief

| Section | What to write | Quality check |
|:---|:---|:---|
| Initiative and tier | Initiative identifier, owner and security review tier with the triage rationale | Tier follows the published triage criteria |
| Data and services touched | Data classes processed, important business services affected | Matches the data inventory and service map |
| Applicable baseline | Requirement baseline and regulatory scopes that apply | Baseline version stated; scopes justified |
| Patterns and paved roads | Reference architectures, patterns and platform services to use | Departures must be named explicitly |
| Threat modelling | Required depth, method and participants | Depth matches the tier |
| Privacy screening | Whether a data protection impact assessment is needed | Screening recorded with the outcome |
| Checkpoints | Points at which the design and implementation are checked | Checkpoints appear in the delivery plan |
| Contacts | Security architect, champion and escalation path | Named people, not teams |



<a id="sec_b_3"></a>

## B.3 Threat Model Record

A threat model record documents what can go wrong with a system or service and what the design does about it, at the depth its tier requires (Sections <a href="../chapters/ch04-security-risk-engineering.md#sec-threat-modelling-scale">4.3</a> and <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-threat-modelling">16.1</a>).

<a id="tbl-b-3"></a>



Table B.3: Schema for a threat model record

| Section | What to write | Quality check |
|:---|:---|:---|
| Scope and version | System or composition modelled, model version and date | Version matches the design reviewed |
| Model of the system | Data-flow diagram or equivalent with trust boundaries | All flows in the design appear in the model |
| Threats | Threats found with the method used, such as STRIDE, <span data-source="linddun">LINDDUN</span> or attack trees, and relevant <span data-source="mitre-attack">ATT&CK;</span> techniques | Threats name the asset, actor and boundary |
| Assume-breach questions | What an attacker who controls a component can reach next | Blast radius is stated for privileged components |
| Mitigations | Controls or design changes for each threat, with status | Each mitigation is traceable to a requirement or backlog item |
| Accepted threats | Threats not mitigated, with the acceptance reference | Acceptance by an authorized owner |
| Validation | Tests, reviews or exercises that confirm the mitigations | At least one test per high-severity threat |
| Review triggers | Changes that require the model to be revisited | Triggers are concrete, such as new external interface or new data class |



<a id="sec_b_4"></a>

## B.4 Trust Boundary Model

A trust boundary model shows the zones, identities and enforcement points of an estate or a system and the flows allowed between them (Sections <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-logical-components">10.1</a>, <a href="../chapters/ch11-network-security-architecture.md#sec-segmentation">11.1</a> and <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-assume-breach-blast-radius">21.1</a>).

<a id="tbl-b-4"></a>



Table B.4: Schema for a trust boundary model

| Section | What to write | Quality check |
|:---|:---|:---|
| Zones and domains | Network zones, cloud accounts or projects, identity domains and site segments | Each zone has an owner and a purpose |
| Enforcement points | Firewalls, gateways, proxies, policy enforcement points and their placement | Every boundary has at least one enforcement point |
| Identities and trust relationships | Identity providers, directory trusts, federation and workload identity domains | Trusts are one-way where possible; each is justified |
| Allowed flows | Source, destination, protocol, identity and purpose for each permitted flow | Default deny; every flow has an owner and a review date |
| Management paths | How each zone is administered and from where | Management never shares a zone with user devices |
| Recovery and break-glass paths | Separate paths used for recovery and emergency access | Separate identity domain; tested |
| Scope boundaries | Regulated scopes such as the cardholder data environment | Scope validated by testing |
| Change and review | How the model is kept current and checked against reality | Model compared with discovered flows at a fixed interval |



<a id="sec_b_5"></a>

## B.5 Security Risk Record

A security risk record describes one risk scenario in terms that let an owner decide on its treatment and that link it to the architecture (Sections <a href="../chapters/ch04-security-risk-engineering.md#sec-risk-based-architecture">4.1</a> and <a href="../chapters/ch04-security-risk-engineering.md#sec-risk-treatment">4.5</a>).

<a id="tbl-b-5"></a>



Table B.5: Schema for a security risk record

| Section | What to write | Quality check |
|:---|:---|:---|
| Identifier and owner | Risk identifier, business owner and security analyst | Owner has authority over the affected activity |
| Scenario | Threat actor, asset, method and effect, in one or two sentences | Specific enough to estimate |
| Affected elements | Important business services, applications, data and components | Linked to repository entries |
| Analysis | Likelihood and impact on the organization’s scale, or frequency and loss ranges where quantified | Ranges and sources stated; assumptions recorded |
| Current controls | Controls that already reduce the risk and their effectiveness | Effectiveness based on evidence, not design intent |
| Treatment options | Options compared with cost and expected risk reduction | At least two options, including do nothing |
| Decision | Chosen treatment, decision maker and date | Within the decision maker’s authority |
| Residual risk | Risk after treatment and its comparison with appetite or tolerance | Above-appetite residual risk escalated |
| Monitoring | Key risk indicator, trigger and review date | Indicator measured automatically where possible |



<a id="sec_b_6"></a>

## B.6 Control Mapping

A control mapping links a control in the common control framework to the obligations it meets, the systems in its scope and the evidence that shows it works (Sections <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-control-catalogues">5.3</a> and <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-compliance-as-code">22.3</a>).

<a id="tbl-b-6"></a>



Table B.6: Schema for a control mapping

| Section | What to write | Quality check |
|:---|:---|:---|
| Control identifier and statement | Stable identifier and a testable control statement | Statement is testable and implementation-neutral |
| Owner and operator | Control owner and the team that operates it | Both named |
| Obligations | Requirements met, by framework and version, with the degree of coverage | Partial coverage stated explicitly |
| Scope and population | Systems, sites, accounts or identities the control must cover | Population is defined from the inventory, not from the tool |
| Implementation | Mechanisms and components that implement the control, inherited or local | Linked to component definitions where used |
| Test | Automated or manual test, frequency and pass criteria | Test compares its population with the full scope |
| Evidence | Evidence produced, its location and retention | Evidence is immutable and time-stamped |
| Exceptions | Open exceptions against the control | Each exception linked with expiry |



<a id="sec_b_7"></a>

## B.7 Security Exception

A security exception records a departure from a standard or control, the risk it creates, how it is compensated and when it ends (Sections <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-exceptions-risk-acceptance">22.4</a> and <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_5_3">15.5.3</a>).

<a id="tbl-b-7"></a>



Table B.7: Schema for a security exception

| Section | What to write | Quality check |
|:---|:---|:---|
| Identifier and requester | Exception identifier, requesting team and system | System linked to the inventory |
| Standard or control | The requirement departed from, with version | Exact requirement cited |
| Reason | Why the requirement cannot be met now | Reason is technical or economic, not convenience |
| Risk | Risk created, using the risk scales of <a href="#sec_b_5">Appendix B.5</a> | Risk rated by the security architect, not the requester |
| Compensating controls | Controls that reduce the risk in the meantime | Compensating controls are tested |
| Approval | Approver, according to the acceptance authority matrix | Approver matches the risk level |
| Expiry and plan | Expiry date and the plan to remove the exception | Expiry no longer than the policy allows; plan funded |
| Pattern | Whether the exception reflects a recurring gap that a pattern or standard change should close | Recurring exceptions reported to the design authority |



<a id="sec_b_8"></a>

## B.8 Key Management Plan

A key management plan describes the keys a system or service uses, who controls them and how they are created, rotated, recovered and destroyed (Sections <a href="../chapters/ch14-data-security-architecture.md#sec-encryption-architecture">14.3</a> and <a href="../chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture">15.2</a>).

<a id="tbl-b-8"></a>



Table B.8: Schema for a key management plan

| Section | What to write | Quality check |
|:---|:---|:---|
| Scope | System, data and services covered | Linked to the data classification |
| Key inventory | Keys by purpose, algorithm, length, location and owner | Matches the cryptographic inventory |
| Hierarchy | Root, key-encryption and data-encryption keys and their relationships | Separate hierarchies for production, non-production, backup and payment where required |
| Custody and access | Who can use, administer and recover each key; separation of duties | No single person can both administer and use a high-value key |
| Lifecycle | Generation, activation, rotation, cryptoperiod, deactivation and destruction | Cryptoperiods follow the standard |
| Backup, escrow and recovery | How keys are backed up or escrowed and how recovery is tested | Recovery tested with the backups it protects |
| Compromise response | Steps when a key is suspected compromised | Re-keying procedure is documented and rehearsed |
| Cryptographic agility | How algorithms and keys can be replaced, including for post-quantum migration | Algorithm is configurable, not hard-coded |



<a id="sec_b_9"></a>

## B.9 Security Debt Item

A security debt item records a known gap between the security architecture as built and the target, so that it can be prioritized and paid down (Sections <a href="../chapters/ch02-security-architecture-practice.md#sec-security-architecture-debt">2.5</a> and <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-modernizing-legacy-security">23.4</a>).

<a id="tbl-b-9"></a>



Table B.9: Schema for a security debt item

| Section | What to write | Quality check |
|:---|:---|:---|
| Identifier and owner | Debt identifier and the owner of the affected system | Owner accepts the item |
| Description | The gap and how it arose | Root cause identified |
| Root cause group | The shared root cause, such as legacy directories or flat networks | Items with the same cause grouped |
| Risk | Risk the debt creates, on the common scales | Linked to risk records where they exist |
| Interest | What the debt costs while it remains: exceptions, manual work, incidents | Interest estimated, even roughly |
| Repayment | Planned remediation, target date and funding source | Linked to the roadmap |
| Status | Open, in progress or closed, with evidence of closure | Closure verified by test |



<a id="sec_b_10"></a>

## B.10 Recovery Plan for an Important Business Service

A recovery plan describes how an important business service is restored after a destructive cyber attack, within its impact tolerance (Sections <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_2_5">21.2.5</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company">21.4</a> and <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-testing-resilience">21.5</a>).

<a id="tbl-b-10"></a>



Table B.10: Schema for a recovery plan

| Section | What to write | Quality check |
|:---|:---|:---|
| Service and tolerance | The service, its owner, its impact tolerance and its minimum viable form | Tolerance approved by the board or its delegate |
| Dependencies | Shared foundations such as identity, PKI, secrets and networks, and the applications and data the service needs | Dependencies traced, including suppliers |
| Recovery sequence | The order in which foundations, platforms, data and applications are restored | Sequence tested end to end |
| Clean recovery | Recovery environment, recovery identity and how restored systems are checked for compromise | Recovery does not depend on the production identity domain |
| Data | Immutable copies, retention, recovery points and integrity checks | Copies cannot be changed by production administrators |
| Degraded operation | Manual and offline procedures until recovery completes | Procedures exercised by the business |
| Decision points | Who decides isolation, restoration and communication, and when | Decision makers named with deputies |
| Test record | Date, scope and measured time of the last test, with findings | Measured time within tolerance, or a plan to close the gap |

---

← [Appendix A — Worked Security Cases on the Reference Scenario](appendix-a-worked-security-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
