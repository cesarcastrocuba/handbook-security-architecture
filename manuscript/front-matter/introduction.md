← [Document Control](document-control.md) · [Contents](../../README.md) · [The Security Architect Role](security-architect-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for designing security as a coherent architecture: traced from the business risks an organization must manage, through the security services and controls that treat them, to the evidence that shows the controls work. It explains what each security architecture concept means, why it matters, which options and trade-offs exist, and how to recognize whether a security design is sound. It is written to be consulted while setting up a security architecture practice, reviewing a design, choosing between control options, preparing for an audit or planning a security roadmap, rather than read once from cover to cover.

Most organizations do not lack security products. They lack a design that says which risks those products treat, where each control sits, how controls depend on one another and what happens when one of them fails. Without that design, security grows one audit finding, one incident and one purchase at a time, and nobody can answer simple questions: which controls protect online ordering, what an attacker who compromises a supplier laptop can reach, or how long it would take to restore the stores after a ransomware attack. This handbook gives the security architect the methods to answer those questions and to change the answers when they are wrong.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help a security architect, chief security architect or architect responsible for the security of a design:

<div class="rc2-list-group">

1.  Set up and run a security architecture practice inside the architecture function, with services, reviews and a managed security debt.
2.  Apply and tailor security frameworks such as SABSA, <span data-source="nist-csf-2">NIST CSF 2.0</span>, <span data-source="iso-iec-27001">ISO/IEC 27001</span> and the <span data-source="cis-controls-8-1">CIS Controls</span>, and quantify cyber risk to choose between designs.
3.  Design identity, authorization, workload identity and zero trust architectures.
4.  Design network, cloud, platform, data, cryptographic and privacy controls, including the migration to post-quantum cryptography.
5.  Secure applications, APIs, stores and operational technology, third parties and AI systems.
6.  Design for cyber resilience and recovery, and govern, measure and evolve the security architecture against current regulation.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** The security architecture practice: its mandate, services, roles, reviews and debt. Security frameworks and reference architectures, including SABSA, <span data-source="nist-csf-2">NIST CSF 2.0</span>, <span data-source="iso-iec-27001">ISO/IEC 27001</span> and 27002, the <span data-source="cis-controls-8-1">CIS Controls</span> and <span data-source="nist-sp-800-207">NIST SP 800-207</span>. Security risk engineering: ISO/IEC 27005, quantitative risk analysis, threat modelling at system-of-systems scale, attack paths and residual risk. Security requirements, control design, control catalogues and patterns. Identity architecture, authentication assurance, federation, sessions and tokens, authorization models and policy engines, identity governance, privileged access, customer and partner identity, workload and machine identity, and identity for AI agents. Zero trust architecture. Network, cloud, platform, workload and end-user device security. Data security, encryption, tokenization, key management, public key infrastructure, cryptographic agility and post-quantum migration. Privacy engineering. Application, API, browser and messaging security; operational technology, stores and connected devices; third-party, SaaS and acquisition security; security architecture for AI systems. Cyber resilience and recovery architecture, security governance, compliance as code, regulation, metrics, maturity and roadmaps.

**Out of scope.** Secure coding, security testing, the software supply chain, CI/CD and infrastructure-as-code security and product vulnerability management, which the *Secure Software Delivery Handbook* covers. Security operations, detection engineering, threat hunting, incident response, forensics, crisis management and regulatory incident notification, which the *Detection and Incident Response Handbook* covers. Enterprise risk, capability and portfolio management in general, the design documents of one solution and the internal structure of one system, which the architecture trilogy covers. Product-specific configuration, certification syllabi, and legal or audit advice: regulations are described so that architects can recognize their consequences, not interpret them.

<a id="B_sec_security_architecture_a_37083d0c55"></a>

## Security Architecture and the Two Trilogies

This handbook is the first book of a security trilogy that follows an architecture trilogy. The *Enterprise Architecture Handbook* decides which capabilities, information, applications and technologies the organization needs and in which order to change them. The *Solutions Architecture Handbook* designs one solution across several systems. The *Software Architecture Handbook* gives one system its internal structure. Each gives security one chapter — [Chapter 15 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk), [Chapter 13 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_ch_13) and [Chapter 18 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-secure-software-design) — which is enough to place security at each level of architecture but not to design it. This handbook designs it.

The two sibling security books take over where this one stops. The *Secure Software Delivery Handbook* builds and ships software that implements the controls designed here. The *Detection and Incident Response Handbook* operates them under attack: it detects what the controls did not prevent and responds when they fail. This book designs the interfaces with both — the telemetry a design must produce, the delivery controls a design assumes, the containment actions a design must allow — and links to them rather than repeating them.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the security trilogy

|  | Security architecture (this book) | Secure software delivery | Detection and incident response |
|:---|:---|:---|:---|
| Question | Which controls are needed, where do they sit and why? | How is software built and shipped so that it implements them? | How is an attack detected, contained and recovered from? |
| Time horizon | Months to years | Commits, releases and iterations | Minutes to weeks |
| Typical artifacts | Trust boundary models, control mappings, security architecture documents, exceptions, roadmaps | Threat models per change, pipeline policies, test results, software bills of materials | Detection rules, playbooks, incident records, post-incident reviews |
| Primary readers | Security, enterprise and solutions architects | Engineers, AppSec and platform teams | Security operations and incident responders |



The security trilogy is ordered by stage, not by level. The architecture and AI trilogies descend from the enterprise to the code, one level per book; the security books follow the life of a control instead: it is designed, then built and delivered, then operated while it is detected against and responded to. This book spans all three levels, enterprise, solution and system, because a control has to be placed at each of them.

Where a topic appears in the architecture trilogy, this handbook treats it in more depth, from the security architect’s perspective first, and then points to the section of the companion book that covers it at enterprise, solution or system level. Where a topic belongs to a sibling security book, this handbook describes what the architecture must provide and names the sibling book that continues. A cross-reference never stands in for an explanation.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are security architects, chief security architects and domain security architects. Enterprise, solutions and software architects use the handbook to own the security of their designs. CISOs and security managers use it to sponsor and govern security architecture; cloud, platform and identity engineers to implement security designs; and risk, compliance and audit professionals to assess them.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Chief security architect | Setting up, positioning and measuring the practice | The Security Architect Role; Chapters <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a>, <a href="../chapters/ch02-security-architecture-practice.md#sec-security-architecture-practice">2</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> and <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a> |
| Security architect | Frameworks, risk, requirements and control design | Part I, then the parts that match the domain |
| Enterprise architect | Security in the target, the roadmap and governance | Chapters <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a>, <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">3</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a> and <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> |
| Solutions architect | Security of one solution’s design and its review | Chapters <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a>, <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>, <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>, <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">7</a> and <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a>; <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |
| Software architect | Identity, authorization and application security in one system | Chapters <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>, <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">7</a>, <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a> and <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a> |
| Identity architect or engineer | Workforce, customer, partner and machine identity | Part II |
| Cloud and platform architect | Landing zones, workloads, networks and secrets | Chapters <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a> and <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a>–<a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a> |
| Data and privacy architect | Data protection, keys and privacy by design | Chapters <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">14</a>–<a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> |
| OT and store technology lead | Stores, distribution centres and connected devices | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a> |
| CISO or security manager | Risk, resilience, governance and reporting | Chapters <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">4</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a>, <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a> and <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a> |
| Risk, compliance or audit professional | Frameworks, controls, evidence and regulation | Chapters <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">3</a>, <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a> and <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">22</a>; Appendices <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a> and <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">G</a> |



Readers are assumed to know the basics of networks, cloud and software delivery and to have read, or to be able to consult, the security chapters of the architecture trilogy. No specific vendor, cloud provider or industry is assumed; where a framework or product is named, it is a labelled example. Specialized concepts are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Foundations and practice | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a>–<a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a> | What is security architecture, how is it practised, and how do risks become controls? |
| II — Identity and trust | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>–<a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">10</a> | Who and what may act, with which assurance, and how is trust decided? |
| III — Protecting infrastructure and data | <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a>–<a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a> | How are networks, clouds, platforms, data, keys and personal data protected? |
| IV — Applications, ecosystems and emerging domains | <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a>–<a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a> | How are applications, stores, suppliers and AI systems secured? |
| V — Resilience, governance and assurance | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a>–<a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a> | How does the organization recover, comply, measure and improve? |



- **The Security Architect Role** describes how the role works and how it relates to the CISO, risk and audit, and the enterprise, solutions and software architects.
- **Part I (Chapters <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">1</a>–<a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">5</a>)** covers security architecture foundations, the security architecture practice, security frameworks and reference architectures, security risk engineering, and security requirements and control design.
- **Part II (Chapters <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">6</a>–<a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">10</a>)** covers identity architecture, authorization and access governance, customer and partner identity, workload and machine identity, and zero trust architecture in depth.
- **Part III (Chapters <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">11</a>–<a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a>)** covers network, cloud, and platform and workload security, data security, cryptography and key management, and privacy engineering.
- **Part IV (Chapters <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">17</a>–<a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">20</a>)** covers application and API security, operational technology, stores and IoT, third-party and ecosystem security, and security architecture for AI systems.
- **Part V (Chapters <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">21</a>–<a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">23</a>)** covers cyber resilience architecture, security governance, compliance and regulation, and measuring and evolving security architecture.
- **Conclusions** draw the cross-cutting principles together. **Appendices** provide the worked security cases and the canonical facts of the reference scenario, artifact schemas, reference models and viewpoints, a security architecture review checklist with the coverage of the *Solutions Architecture Handbook*’s security requirements baseline, a catalog of patterns and anti-patterns, a decision catalog, the standards, frameworks and regulations cited, the glossary, and the answers to the review questions. **References** list the sources cited and recommended for further reading.

Every chapter follows the same anatomy: when to use it, a key takeaway, sections made of units that answer what a concept is, what it is for, what it includes and why it is needed, an example from the reference scenario for each section, a common pitfall, a decision and trade-off table, a worked example with its alternatives, costs and a failure scenario, a review checklist, a chapter review and further reading. The chapter review lists the key takeaways and asks five review questions; each question names the section that answers it. Each concept is explained in one primary location and referenced elsewhere.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows are ordered by the handbook’s reading sequence.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Explain what security architecture is for | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a> |
| Set up or reshape a security architecture practice | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a> |
| Choose and tailor a security framework | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a> |
| Quantify cyber risk or model attack paths | <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> |
| Turn risks into requirements and controls | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a> |
| Design authentication, federation, sessions and tokens | <a href="../chapters/ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a> |
| Choose an authorization model or govern access | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a> |
| Design customer or partner sign-in | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a> |
| Give services, pipelines and devices an identity | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a> |
| Plan a zero trust programme | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a> |
| Segment networks or protect the edge | <a href="../chapters/ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a> |
| Design a secure landing zone and cloud guardrails | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture">Chapter 12</a> |
| Harden containers, hosts and end-user devices | <a href="../chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a> |
| Classify and protect data | <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a> |
| Manage keys, certificates and the post-quantum migration | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a> |
| Build privacy into systems and data flows | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a> |
| Secure APIs, web front ends, events and business logic | <a href="../chapters/ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a> |
| Secure stores, warehouses and connected devices | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot">Chapter 18</a> |
| Manage suppliers, SaaS or an acquisition | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a> |
| Secure models, retrieval and AI agents | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security">Chapter 20</a> |
| Recover from ransomware or a destructive attack | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture">Chapter 21</a> |
| Map controls to regulation and automate evidence | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation">Chapter 22</a> |
| Report to the board and plan a security roadmap | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving">Chapter 23</a> |
| Review a design against a checklist | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Numbers, frameworks and products.** All numeric targets are illustrative and must be calibrated to each organization’s size, sector, threats and constraints. Frameworks, standards and products are named as labelled examples; the handbook does not endorse any vendor.

**Standards and regulation.** Standards are cited with the edition checked when the text was written. Regulations are cited to show their architectural consequences, with the version in force at that time. Readers should confirm current requirements with their legal and compliance functions.

**Attack techniques.** Attacks are described at the level needed to design against them: the path an attacker takes, the control that breaks it and the evidence that shows it holds. The handbook contains no exploit instructions.

**Cross-references.** References such as “<a href="../chapters/ch06-identity-architecture.md#sec-authentication-assurance">Section 6.2</a>” or “<a href="../chapters/ch06-identity-architecture.md#tbl-6-1">Table 6.1</a>” point within this handbook and, in the digital editions, are links to that place. References to the architecture trilogy name the companion book and link to the exact section in its published edition. References to the sibling security books name the book and the topic it continues.

**Sources.** Each chapter’s further reading lists the sources it draws on, including public standards and frameworks beyond the author’s own library.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All the handbooks of both trilogies use the same organization, so that examples describe it at different levels and from different perspectives. This handbook uses the fictitious, mid-size omnichannel retailer of the architecture trilogy. Its assumptions are fixed:

- The retailer sells through about 180 own stores, a web shop and a mobile app, with a contact centre and a marketplace channel. It has about 150 applications, a primary cloud provider and a remaining data centre that it is leaving, and four distribution centres.
- Its online ordering takes about 38,000 orders on a normal day and about 190,000 on Black Friday. Peaks reach 800 orders a minute. The checkout that the companion books design and build belongs to a separate example retailer. Card data is tokenized at the payment provider, which keeps most systems out of <span data-source="pci-dss-4-0-1">PCI DSS</span> scope.
- It has six important business services. To meet the NIS2 continuity duties (Article 21), the board set an impact tolerance for each: online ordering (4 hours), store sales and payment (2 hours, with tills that trade offline), click and collect, customer refunds, store replenishment and supplier payment.
- During the period the book describes, it acquires a regional competitor with 40 stores, falls under the <span data-source="eu-directive-2022-2555">NIS2 Directive</span>, introduces generative AI in customer service and suffers the attacks that its worked examples use to test the design.
- Its security architecture practice sits in the architecture function and works with a CISO organization that runs security operations, governance and risk.

The security facts the *Enterprise Architecture Handbook* published are inherited: the six important business services and their tolerances, the shared security services, the reduced PCI DSS scope and the consolidated workforce directory. Each chapter of this book adds facts of its own, such as the number of third parties, the recovery time of the minimum viable company or the cost of a programme. Numbers in examples illustrate the reasoning and are not benchmarks. <a href="../appendices/appendix-a-worked-security-cases.md#sec_app_a">Appendix A</a> assembles the worked examples into one consistent case and lists the canonical facts of the scenario.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Security Architect Role](security-architect-role.md) →
