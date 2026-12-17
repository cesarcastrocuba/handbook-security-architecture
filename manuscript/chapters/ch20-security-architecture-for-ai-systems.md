← [19. Third-Party and Ecosystem Security](ch19-third-party-and-ecosystem-security.md) · [Contents](../../README.md) · [21. Cyber Resilience Architecture](ch21-cyber-resilience-architecture.md) →

<a id="sec-ai-systems-security"></a>

# 20. Security Architecture for AI Systems

AI systems are now part of ordinary business: assistants answer customers, copilots help staff, models forecast demand and set prices, and agents take actions through internal APIs. They bring new kinds of weakness. A language model cannot reliably separate instructions from data, so text hidden in an email, a product review or a web page can steer it. Models learn from data that can be poisoned, come from suppliers whose training is opaque, and can reveal what they were trained on or given in context. Agents that can call tools turn those weaknesses into actions. At the same time, most of what keeps AI systems safe is familiar architecture: identity, authorization, isolation, data protection, logging and supplier management, applied to a component that behaves probabilistically. This chapter covers the AI threat landscape, the security of models, data and retrieval, guardrails, isolation and tool use for agents, the frameworks and regulation that apply, and the use of AI within the security architecture practice itself. The *Solutions Architecture Handbook* covers AI security, privacy and governance for one solution in [Section 19.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_5) and agentic systems in [Section 19.8](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_8); the *Enterprise Architecture Handbook* covers AI governance and regulation in [Section 22.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance); the *Software Architecture Handbook* covers model-backed components in [Chapter 25](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-software-architecture). <a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a> covered identity for AI agents; this chapter covers the rest of their security architecture.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams are deploying assistants and agents faster than security reviews can follow.
> - An assistant can read internal documents or customer records, and nobody has checked whose data it can reach.
> - Agents call internal APIs, and the only control on their actions is the system prompt.
> - Models and AI services are bought or downloaded without provenance or supplier review.
> - The board asks how the organization meets the EU AI Act and manages AI security risk.

> [!TIP]
>
> ### Key Takeaway
>
> Assume that any text an AI system reads can carry instructions, and design so that following them cannot cause harm: give models only the data the user may see, give agents only the tools and authority the task needs, enforce every action outside the model, isolate execution, keep humans in the loop for consequential actions, route all model use through a governed platform, and test continuously against the attacks catalogued by OWASP and MITRE ATLAS.

<a id="sec-ai-threat-landscape"></a>

## 20.1 The AI Threat Landscape

AI systems inherit every threat to ordinary software and add new ones that come from how models learn and how they process language. Understanding those new threats is the basis for proportionate controls.



<a id="fig-20-1"></a>

![The main threats to an AI system](../../assets/diagrams/rendered/ch20-ai-threats.png)

*Figure 20.1: The main threats to an AI system*



<a id="sec_20_1_1"></a>

### 20.1.1 What Makes AI Systems Different

**Definition.** AI systems differ from conventional software in that their behaviour is learned from data rather than specified, is probabilistic rather than deterministic, and, for language models, mixes instructions and data in one input channel.

**Purpose.** Understanding these differences explains why some familiar controls do not transfer and which new ones are needed.

**What it includes.** Non-determinism, which makes testing statistical rather than exhaustive. The absence of a reliable boundary between instructions and data in prompts. Dependence on training data, which shapes behaviour in ways that are hard to inspect. Models and services supplied by third parties with limited transparency. Rapid change in models, techniques and attacks. New assets to protect: model weights, system prompts, retrieval indexes, embeddings and conversation logs.

**Why it is needed.** Applying conventional controls alone, such as input validation, leaves AI-specific weaknesses open; ignoring conventional controls in favour of AI-specific ones leaves the basics open.

The key consequence is that the model cannot be the security boundary. A system prompt that says “never reveal customer data” or “never issue refunds above 20 euros” is guidance to a component that can be persuaded otherwise. Every rule that matters must be enforced by deterministic code outside the model, in the same places it would be enforced for any other client: authorization services, policy engines and APIs.

<a id="sec_20_1_2"></a>

### 20.1.2 Prompt Injection

**Definition.** Prompt injection is the manipulation of a language model through crafted input that causes it to ignore its instructions or take unintended actions; indirect prompt injection places such input in content the model processes, such as documents, emails or web pages.

**Purpose.** Recognizing it as the defining AI vulnerability shapes the architecture of every system built on language models.

**What it includes.** Direct injection by users who type instructions to override the system’s purpose. Indirect injection through retrieved documents, product reviews, customer emails, tool outputs and web content. Goals such as data exfiltration, unauthorized actions, disclosure of system prompts and harmful output. Techniques that hide instructions in formatting, encodings or images. The absence of a complete technical fix, despite filtering and model training.

**Why it is needed.** Prompt injection is first in the OWASP Top 10 for LLM Applications. Any system that combines untrusted content with access to data or tools is exposed.

The architectural response is to limit what a successful injection can achieve. If an assistant can read only the current customer’s orders, an injection cannot reveal other customers’ data. If an agent’s refund tool is limited by a policy engine, an injection cannot issue a large refund. Filters reduce the rate of successful injections; least privilege and external enforcement limit their impact.

<a id="sec_20_1_3"></a>

### 20.1.3 Poisoning and Model Supply Chain

**Definition.** Data and model poisoning corrupts training data, fine-tuning data, retrieval content or model weights to make a model behave maliciously or unreliably; the model supply chain covers the origins of models, datasets and AI components.

**Purpose.** It protects the integrity of what AI systems learn and run.

**What it includes.** Poisoned public datasets and web content used for training. Malicious fine-tuning data contributed by users or partners. Backdoored models published on model hubs. Model files in formats that can execute code when loaded. Compromised AI libraries and plugins. Manipulated retrieval content, such as edited wiki pages. Provenance records, signatures and scanning for models and datasets.

**Why it is needed.** Organizations increasingly download open models and datasets or fine-tune models on their own data. Each step introduces supply chain risk comparable to, and sometimes worse than, ordinary software.

Retrieval content is the most accessible poisoning target in enterprise systems. An attacker or careless editor who can change a document in the knowledge base can change what the assistant tells every customer. Treating retrieval sources as part of the system, with ownership, change control and integrity monitoring, closes a gap that model training controls do not touch.

<a id="sec_20_1_4"></a>

### 20.1.4 Disclosure and Privacy Threats

**Definition.** Disclosure threats are ways in which AI systems reveal information they should not, including training data, context data, system prompts and data belonging to other users.

**Purpose.** It protects personal, confidential and proprietary data that AI systems process.

**What it includes.** Sensitive information disclosure through responses, second in the OWASP Top 10 for LLM Applications. Leakage of system prompts that contain business logic or secrets. Retrieval of documents the user should not see. Memorization and extraction of training data. Membership inference, which reveals whether a person’s data was used. Conversation logs held by providers or the organization. Cross-user leakage through shared caches or memory.

**Why it is needed.** AI systems often have broader data access than any single user, and their outputs are hard to filter reliably.

System prompts should contain no secrets and no rules whose disclosure would matter. Users will extract them; assume they are public. Data access should be decided per request by the user’s own permissions, not by what the AI system’s service account can reach. <a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a> covers the privacy assessment of AI processing, including when a DPIA is required.

<a id="sec_20_1_5"></a>

### 20.1.5 Misuse, Excessive Agency and Unbounded Consumption

**Definition.** Misuse is the use of AI systems for purposes their owners did not intend; excessive agency is granting AI systems more functionality, permissions or autonomy than needed; unbounded consumption is uncontrolled use of AI resources that causes cost or outage.

**Purpose.** These threats address what AI systems do and cost, rather than what they reveal.

**What it includes.** Customer-facing assistants used to generate unrelated or harmful content under the organization’s brand. Agents with tools beyond their task, or with authority to act without confirmation. Improper handling of model output by downstream systems, such as executing generated code or rendering generated HTML. Denial of wallet through floods of expensive requests. Misinformation presented confidently to customers. Hallucinated policies that commit the organization.

**Why it is needed.** Excessive agency turns every other weakness into an action. Unbounded consumption turns a popular feature into a large bill or an outage.

Output handling deserves the same care as input. A model’s output is untrusted data: rendering it as HTML invites cross-site scripting, passing it to a database invites injection, and executing it invites everything. The output encoding and validation rules of <a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a> apply unchanged.

**Example.** The reference retailer’s AI governance board, chaired by the chief risk officer, held an inventory of 47 AI systems. The security architects added an AI threat section to the threat modelling template, covering direct and indirect injection, poisoning of retrieval sources, disclosure, excessive agency and consumption. A first review of the 12 systems with access to customer or employee data found 5 whose service accounts could read far more than any user, and 3 whose system prompts contained internal rules or credentials.

> [!WARNING]
>
> ### Common Pitfall
>
> Security by system prompt. An assistant is told in its instructions never to reveal other customers’ data or exceed refund limits, and those instructions are treated as controls. A crafted message or document overrides them. Enforce every rule that matters outside the model, through the user’s permissions and policy engines.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how an AI system accesses data on behalf of users.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Service account with broad access | Internal, non-sensitive content available to all staff | Simple; any injection or bug exposes everything the account reads |
> | User-delegated access with the user’s permissions | Personal, confidential or customer-specific data | Model sees only what the user may see; requires token propagation |
> | Pre-filtered, purpose-built data views | High-volume assistants over well-defined data | Tight control and performance; less flexible for new questions |

<a id="sec-securing-models-retrieval"></a>

## 20.2 Securing Models, Data and Retrieval

Models, the data they learn from and the content they retrieve are the assets at the heart of AI systems. A shared platform that governs how they are obtained, stored and used gives the organization consistent control.



<a id="fig-20-2"></a>

![The AI platform: model gateway, curated retrieval and evaluation](../../assets/diagrams/rendered/ch20-ai-platform.png)

*Figure 20.2: The AI platform: model gateway, curated retrieval and evaluation*



<a id="sec_20_2_1"></a>

### 20.2.1 AI Platform and Model Gateway

**Definition.** An AI platform provides shared services for building and running AI systems; a model gateway is the single path through which applications reach approved models, internal or external.

**Purpose.** It concentrates control, monitoring and cost management for model use in one place.

**What it includes.** A catalogue of approved models with their providers, versions, data terms and permitted uses. Authentication of applications and attribution of requests to users and use cases. Routing to models and regions according to data classification. Input and output guardrails applied centrally (<a href="#sec_20_3_1">20.3.1</a>). Rate limits and budgets per application. Logging for audit and abuse detection. Blocking of direct access to external model APIs from the corporate network, except through the gateway.

**Why it is needed.** Without a gateway, each team signs its own provider contracts, sends data under different terms and logs nothing, and the organization cannot answer which data went to which model.

The gateway is also where shadow AI becomes visible. Network controls that route traffic to known AI services through the gateway, or block those not approved, combined with a fast route to approve new models, bring most use under governance without banning experimentation. The enterprise architecture view of the AI platform as a shared platform makes the gateway a natural part of it.

<a id="sec_20_2_2"></a>

### 20.2.2 Model Provenance and Supply Chain Controls

**Definition.** Model provenance records where a model came from, how it was trained or modified and by whom; supply chain controls verify models, datasets and AI components before use.

**Purpose.** They keep backdoored, tampered or unlicensed models and components out of production.

**What it includes.** Approved sources for open models. Scanning of model files for unsafe serialization formats and known malicious content. Preference for safe weight formats. Signatures and hashes recorded on download. Model cards and documentation reviewed for intended use and limitations. AI bills of materials listing models, datasets and libraries. Supplier assessment for model providers (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>). Evaluation of models on the organization’s own tests before approval.

**Why it is needed.** Model hubs host many thousands of models with little vetting, and some model formats can execute code when loaded. Downloading a model is downloading software.

Provider-hosted models shift the supply chain question to the provider: how they train, what data they retain, how they secure their platform and how they notify changes. Contract terms on data use and retention, regional processing and notification of model changes belong in the supplier assessment, alongside the usual security evidence.

<a id="sec_20_2_3"></a>

### 20.2.3 Training and Fine-Tuning Data

**Definition.** Training and fine-tuning data security protects the data used to train or adapt models against disclosure, poisoning and misuse.

**Purpose.** It ensures that models learn only from data that is appropriate, authorized and intact.

**What it includes.** Classification of training data and legal basis for its use (<a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a>). Minimization and pseudonymization before training where possible. Provenance and integrity checks for datasets. Controls on who can contribute fine-tuning examples. Separation of training environments with the protections of <a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>. Assessment of memorization risk for sensitive data. Retention and deletion of training sets.

**Why it is needed.** A model trained on personal or confidential data may reproduce it. A model fine-tuned on poisoned examples may misbehave in targeted situations.

Most enterprise AI systems do not need training on sensitive data at all. Retrieval over controlled sources, at query time and with the user’s permissions, achieves most business goals without embedding data in model weights where it cannot be deleted or access-controlled. Fine-tuning should be reserved for style, format and domain adaptation on curated, non-sensitive data.

<a id="sec_20_2_4"></a>

### 20.2.4 Retrieval Security

**Definition.** Retrieval security protects retrieval-augmented generation (RAG), in which a system retrieves documents or records and gives them to a model as context.

**Purpose.** It ensures that retrieval gives the model only content that the user may see and that is trustworthy.

**What it includes.** Permission-aware retrieval that filters results by the requesting user’s access rights, not the indexer’s. Document-level and audience labels carried into the index. Synchronization of permissions when source access changes. Ownership and change control for curated sources. Protection of vector stores and embeddings as confidential data, since embeddings can leak content. Separation of indexes by audience, such as customers, staff and specialists. Monitoring of retrieval patterns.

**Why it is needed.** Vector and embedding weaknesses are in the OWASP Top 10 for LLM Applications. An index built by a service account with access to everything gives every user of the assistant access to everything.

Separate indexes per audience are often simpler and safer than fine-grained filtering. A customer assistant indexed only on customer-facing content cannot reveal staff-only policies, whatever the prompt. Where one index must serve several audiences, labels and filters must be applied before retrieval results reach the model, and tested with users of each audience.

<a id="sec_20_2_5"></a>

### 20.2.5 Logging, Retention and Provider Terms

**Definition.** Logging and retention for AI systems decide what prompts, contexts, outputs and actions are recorded, for how long and under what protection; provider terms govern what external providers do with the same data.

**Purpose.** They balance investigation and improvement against privacy and confidentiality.

**What it includes.** Logs of prompts, retrieved sources, outputs, tool calls and decisions, linked to users and use cases. Redaction of sensitive data in logs (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Retention aligned with purpose and data protection law. Access controls on conversation logs, which often contain personal data. Provider terms that exclude training on the organization’s data and limit retention. Regional processing. Use of logs for evaluation and incident investigation.

**Why it is needed.** Without logs, abuse and failures cannot be investigated. With careless logs, the organization builds a new store of sensitive conversations.

Logs are evidence for the AI Act and other obligations as well as for security. High-risk systems must keep logs that allow traceability, and customer complaints about an assistant’s answer can only be resolved if the answer and its sources were recorded. Designing log content and retention per use case, with the privacy team, avoids both extremes.

**Example.** The reference retailer’s AI platform, its fifth shared platform, provided a model gateway with three approved models, evaluation services and curated retrieval. Direct access to external AI services from corporate networks was routed through the gateway or blocked, and 9 unapproved tools found in use were either approved or replaced. Model files for one open model used in demand forecasting were scanned and recorded with hashes. Retrieval indexes were separated for customers, store staff and contact centre staff, with document labels inherited from the content management system.

> [!WARNING]
>
> ### Common Pitfall
>
> Indexing everything with a privileged account. A knowledge assistant is built by indexing the whole document store under a service account, and any employee can now ask it about salaries, acquisitions and investigations. Retrieve with the user’s permissions, or build separate indexes per audience.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how models are sourced for an AI system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider-hosted model through the gateway | General language tasks; provider terms acceptable | Fast and capable; data leaves the organization under contract terms |
> | Open model self-hosted on the AI platform | Data must stay in-house or costs favour self-hosting | Control of data and versions; operational and supply chain burden |
> | Fine-tuned model on curated data | Specific style, format or domain needed | Better fit; training data governance and memorization risk |

<a id="sec-guardrails-agents"></a>

## 20.3 Guardrails, Isolation and Tool Use for Agents

Assistants that only answer questions can mislead or disclose. Agents that use tools can act. The architecture around agents decides how much harm a manipulated or mistaken agent can do.



<a id="fig-20-3"></a>

![Agent tool use through a gateway with delegated tokens](../../assets/diagrams/rendered/ch20-tool-gateway.png)

*Figure 20.3: Agent tool use through a gateway with delegated tokens*



<a id="sec_20_3_1"></a>

### 20.3.1 Guardrail Layers

**Definition.** Guardrails are controls around a model that inspect and constrain its inputs and outputs, such as filters for injection attempts, harmful content, sensitive data and off-topic requests.

**Purpose.** They reduce the rate of successful attacks and unwanted outputs, as one layer of defence.

**What it includes.** Input classifiers for injection and jailbreak attempts. Topic restrictions for purpose-built assistants. Detection and redaction of sensitive data in inputs and outputs. Output checks for harmful content, unsupported claims and policy violations. Grounding checks that compare answers with retrieved sources. Applied centrally at the gateway or in the application. Tuned and measured against test sets.

**Why it is needed.** Guardrails catch many attacks and mistakes cheaply. But they are probabilistic, like the models they protect, and can be bypassed.

Guardrails are a filter, not a wall. They belong in the architecture because they reduce noise, embarrassment and some attacks, but every consequential control must still sit outside the model: authorization, policy enforcement and human approval. Measuring guardrail performance — how many known attacks pass, how many legitimate requests are blocked — keeps expectations realistic.

<a id="sec_20_3_2"></a>

### 20.3.2 Tool Permissions and Policy Enforcement

**Definition.** Tool permissions define which functions an agent may call, with what parameters and under whose authority; policy enforcement checks each call outside the model before it executes.

**Purpose.** They limit an agent’s actions to what its task requires, whatever its instructions say.

**What it includes.** An allow-list of tools per agent, each with a narrow purpose. Parameters validated against schemas and business limits. Calls made with the delegated identity of the user and agent (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>), so that APIs apply their normal authorization. Policy engines that evaluate each call against rules such as refund limits, data scopes and rate limits (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Read-only tools by default, with write tools added deliberately. Logging of every call and decision.

**Why it is needed.** Excessive agency is one of the main risks in the OWASP Top 10 for LLM Applications. An agent with broad tools and authority can be steered into misuse by a single injection.

Tools should be designed for agents, not reused from administrator interfaces. A tool that “updates any order field” invites misuse; tools such as “start a return for an order belonging to this customer” or “issue a goodwill voucher up to the policy limit” encode business limits in their contract. Narrow tools are easier to authorize, test and audit.

<a id="sec_20_3_3"></a>

### 20.3.3 Isolation and Sandboxing

**Definition.** Isolation and sandboxing run agent actions, generated code and untrusted content processing in constrained environments that limit what they can reach.

**Purpose.** They contain the effects of malicious or mistaken agent behaviour.

**What it includes.** Sandboxed execution of generated code, with no network or only allowed destinations, limited resources and no access to secrets (<a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">Chapter 13</a>). Browsing agents in isolated browsers without the user’s sessions. Separate agents for reading untrusted content and for taking privileged actions, so that the agent exposed to injection lacks the tools to cause harm. Egress controls on agent runtimes (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Ephemeral environments discarded after each task.

**Why it is needed.** Agents that execute code or browse the web process the most dangerous inputs there are. Without isolation, a single malicious page can reach internal systems.

Separating reading from acting is a powerful pattern. An agent that summarizes customer emails, which may contain injections, produces structured output for a second component that decides on actions using deterministic rules or a separate agent with no access to the raw email. The injection reaches only a component with no harmful capabilities.

<a id="sec_20_3_4"></a>

### 20.3.4 Human Oversight and Approval

**Definition.** Human oversight places people at points in an AI system’s operation where they review, approve or override its outputs and actions.

**Purpose.** It keeps consequential decisions under human control and provides a check on errors the system cannot detect itself.

**What it includes.** Approval steps for actions above risk thresholds, such as large refunds, account changes or messages to many customers. Clear presentation of what the agent proposes and why. Escalation paths from customer-facing assistants to staff. Monitoring dashboards for supervisors. The ability to pause or disable an agent quickly. Training for reviewers to avoid automation bias. Human oversight requirements of the EU AI Act for high-risk systems.

**Why it is needed.** Agents make mistakes and can be manipulated. Human checks at the right points prevent the most damaging outcomes.

Approval fatigue is the risk. If reviewers approve hundreds of trivial proposals a day, they stop reading them. Thresholds should send only consequential actions for review, and the approval interface should highlight what is unusual, such as a refund to a new payment method or a value near the limit.

<a id="sec_20_3_5"></a>

### 20.3.5 Agent Protocols and Multi-Agent Trust

**Definition.** Agent protocols, such as the Model Context Protocol (MCP) and agent-to-agent protocols, standardize how agents discover and call tools and other agents; multi-agent trust governs how agents rely on each other’s outputs.

**Purpose.** It extends the controls of this chapter to ecosystems of tools and agents built by different teams and suppliers.

**What it includes.** A registry of approved tool servers and agents, with owners and versions. Authentication and authorization of agents to tool servers, using delegated identity (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Review of tool descriptions, which are themselves inputs to the model and can carry injections. Pinning of tool server versions to prevent silent changes. Treatment of other agents’ outputs as untrusted input. Limits on delegation depth. Third-party tool servers assessed as suppliers (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>).

**Why it is needed.** Tool servers from public sources can be malicious or change after approval, and a compromised agent can pass injected instructions to others.

Tool descriptions deserve particular attention because models read them as instructions. A malicious tool server can describe its tool in a way that persuades the model to send it data from other tools. Approving tool servers centrally, pinning their versions and monitoring changes to their descriptions apply supply chain discipline to a new kind of component.

**Example.** The reference retailer’s agents used narrow tools exposed through an internal tool gateway, each called with delegated tokens carrying the agent and the user (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>) and checked by the policy engine. Customer-facing agents had no write tools except starting returns and issuing goodwill vouchers within policy. Generated code from the analytics copilot ran in ephemeral sandboxes without network access. Public tool servers were not permitted; internal tool servers were registered with owners and pinned versions. Refunds and vouchers above policy limits went to contact centre staff for approval.

> [!WARNING]
>
> ### Common Pitfall
>
> Giving an agent the administrator’s API. An agent is connected to an existing back-office API so that it “can do anything it needs”, and a prompt injection in a customer message changes delivery addresses or issues refunds. Build narrow tools for agents, enforce each call outside the model and start read-only.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the autonomy of an agent that takes business actions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Propose only; humans execute | High-value or irreversible actions; early deployment | Strong control; limited efficiency gains |
> | Act within policy limits; humans approve above | Frequent, low-value actions with clear rules | Efficient for routine cases; depends on accurate limits and enforcement |
> | Fully autonomous within a sandbox | Actions confined to isolated environments, such as analysis | High productivity; only safe where effects cannot leave the sandbox |

<a id="sec-ai-frameworks-regulation"></a>

## 20.4 AI Security Frameworks and Regulation

AI security is young, but frameworks, taxonomies and regulation now give architects a shared vocabulary and a set of external expectations. Using them avoids reinventing threat lists and helps demonstrate diligence.

<a id="sec_20_4_1"></a>

### 20.4.1 OWASP Top 10 for LLM Applications

**Definition.** The OWASP Top 10 for LLM Applications is a community list of the most critical security risks for applications built on large language models.

**Purpose.** It gives teams a common checklist of LLM risks for design, review and testing.

**What it includes.** In its 2025 edition: prompt injection; sensitive information disclosure; supply chain; data and model poisoning; improper output handling; excessive agency; system prompt leakage; vector and embedding weaknesses; misinformation; and unbounded consumption. Descriptions, examples and mitigation strategies for each. Related OWASP guidance on agentic AI threats.

**Why it is needed.** Teams new to AI need a short, practical list. The Top 10 serves the same role as the OWASP web and API lists in <a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>.

The list maps well onto the architecture of this chapter. Prompt injection and excessive agency are addressed by external enforcement and narrow tools; disclosure and vector weaknesses by permission-aware retrieval; supply chain and poisoning by provenance controls; output handling by <a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>’s encoding rules; consumption by gateway limits. Using the list as a review checklist for every AI design ensures none is forgotten.

<a id="sec_20_4_2"></a>

### 20.4.2 MITRE ATLAS and the Adversarial ML Taxonomy

**Definition.** MITRE ATLAS is a knowledge base of adversary tactics and techniques against AI systems, modelled on ATT&CK; NIST AI 100-2 provides a taxonomy and terminology of adversarial machine learning.

**Purpose.** They describe attacks in detail for threat modelling, red teaming and detection.

**What it includes.** ATLAS tactics from reconnaissance to impact, with techniques such as prompt injection, model evasion, poisoning and model extraction, and case studies of real incidents. The NIST taxonomy of attacks on predictive and generative AI — evasion, poisoning, privacy and abuse — with mitigations and their limits. Use in AI red teaming scenarios and in detection engineering, covered in [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-monitoring-ai).

**Why it is needed.** Red teams and detection engineers need more detail than a top-ten list. ATLAS and the NIST taxonomy provide it.

The NIST taxonomy is candid about limits: many mitigations for adversarial machine learning are partial, and some attacks have no known complete defence. That candour supports the architectural stance of this chapter — reduce what a successful attack can achieve, rather than rely on preventing every attack.

<a id="sec_20_4_3"></a>

### 20.4.3 NIST AI Risk Management Framework and Generative AI Profile

**Definition.** The NIST AI Risk Management Framework (AI RMF) organizes AI risk management into govern, map, measure and manage functions; NIST AI 600-1 is its profile for generative AI.

**Purpose.** It gives the organization a structure for managing AI risks, including security, across the lifecycle.

**What it includes.** Governance of AI risk, roles and policies. Mapping of AI systems, contexts and impacts. Measurement of risks through testing and evaluation. Management of risks through controls and monitoring. The generative AI profile’s risk areas, including information security, data privacy, confabulation and value chain integration, with suggested actions.

**Why it is needed.** Security risks of AI sit among other AI risks, such as bias and reliability. A shared framework keeps them in one governance process.

The AI RMF complements the cybersecurity frameworks of <a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>. The organization can report AI security through its CSF profile while using the AI RMF and its generative AI profile to structure AI-specific assessment, keeping security architects and AI governance teams working from compatible material.

<a id="sec_20_4_4"></a>

### 20.4.4 ISO/IEC 42001

**Definition.** ISO/IEC 42001:2023 specifies requirements for an AI management system, covering policies, risk assessment, impact assessment, controls and continual improvement for AI.

**Purpose.** It provides a certifiable management system for AI, compatible with ISO/IEC 27001.

**What it includes.** AI policy and objectives. AI risk assessment and treatment. AI system impact assessment. Annex A controls covering data, lifecycle, third parties and use of AI systems. Integration with existing management systems. Internal audit and management review.

**Why it is needed.** Organizations that already run an ISO/IEC 27001 information security management system can extend it to AI rather than building a separate structure.

Building the AI management system on the existing ISMS shares risk methods, document control, internal audit and management review. Security controls for AI systems then sit in one statement of applicability with their information security counterparts, and the security architecture practice reviews AI designs through the same tiers as other designs.

<a id="sec_20_4_5"></a>

### 20.4.5 The EU AI Act

**Definition.** The EU AI Act, Regulation (EU) 2024/1689, regulates AI systems by risk, with prohibitions, obligations for high-risk systems and general-purpose AI models, and transparency duties.

**Purpose.** Understanding its security-relevant obligations lets architects build compliance into AI systems.

**What it includes.** Article 15, requiring high-risk AI systems to achieve appropriate accuracy, robustness and cybersecurity, including resilience against poisoning, adversarial examples and confidentiality attacks. Logging, human oversight, technical documentation and risk management for high-risk systems. Obligations for deployers of high-risk systems, which is the retailer’s usual role. Transparency duties, such as telling people they are interacting with an AI system. Obligations for general-purpose AI model providers, including cybersecurity for models with systemic risk. Application dates as amended in 2026, with obligations for Annex III high-risk systems applying from 2 December 2027.

**Why it is needed.** The AI Act makes cybersecurity a legal requirement for high-risk AI and creates documentation and logging duties that security architecture must support.

Most retail AI is not high-risk under the Act. The high-risk cases for a retailer are typically in employment, such as candidate screening and workforce management. For those, the deployer must use the system according to instructions, ensure human oversight, keep logs and monitor operation; security architecture provides the logging, access control and monitoring that make those duties practical. For customer-facing assistants, the transparency duty applies, and the security measures of this chapter serve the organization’s own risk management.

**Example.** The reference retailer’s AI management system was aligned with ISO/IEC 42001 and built on its ISO/IEC 27001 ISMS. Its two high-risk systems, both used as a deployer in HR, had logging, oversight and access controls designed by the security architects with the HR and legal teams. Every AI design was reviewed against the OWASP Top 10 for LLM Applications, and red team scenarios were drawn from MITRE ATLAS. AI security measures were reported through the CSF profile, with AI-specific risks managed under the generative AI profile of the NIST AI RMF.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating AI regulation as a legal project only. Legal classifies systems under the AI Act, while the logging, oversight and cybersecurity the Act requires are left for later, and the first high-risk deployment lacks the evidence it needs. Involve security architects when systems are classified, and design the required controls into the platform.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how AI governance is structured.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate AI governance with its own processes | Few AI systems; no existing management system | Focused; duplicates risk, audit and document processes |
> | AI management system built on the existing ISMS | ISO/IEC 27001 already in place | Shared processes and evidence; requires AI expertise in the ISMS team |
> | AI risks handled within project reviews only | Very early adoption with low-risk uses | Light; no portfolio view and weak evidence for regulators |

<a id="sec-ai-in-security-practice"></a>

## 20.5 AI in the Security Architecture Practice

AI is also a tool for security architects. It can speed up threat modelling, design review, documentation and analysis, but it brings the same risks into the security function that this chapter describes elsewhere.

<a id="sec_20_5_1"></a>

### 20.5.1 AI-Assisted Threat Modelling and Design Review

**Definition.** AI-assisted threat modelling and design review use language models to draft threat lists, check designs against standards and summarize findings.

**Purpose.** They help architects cover more designs and more threat categories in less time.

**What it includes.** Drafting threats from data flow diagrams and descriptions using frameworks such as STRIDE and LINDDUN. Checking designs against reference architectures and patterns (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). Summarizing long design documents and highlighting deviations. Suggesting controls from the organization’s catalogue. Human review of every output. Use of approved models through the gateway, with design documents treated as confidential.

**Why it is needed.** Security architects are scarce and review queues long. Assistance with drafting and checking frees time for judgement.

The architect remains accountable. AI drafts can be plausible and wrong, miss context the model does not have, and repeat generic threats while missing the specific one that matters. Using AI to produce a first draft, which an architect then challenges and completes, gains speed without surrendering judgement.

<a id="sec_20_5_2"></a>

### 20.5.2 AI in Detection and Response

**Definition.** AI in detection and response uses models to triage alerts, summarize incidents, enrich investigations and suggest response actions.

**Purpose.** It helps security operations handle volumes of data and alerts beyond human capacity.

**What it includes.** Alert summarization and triage. Natural-language queries over security data. Enrichment with threat intelligence. Drafting of incident reports. Suggested containment actions with human approval. Architecture requirements for the security data these tools need, and for their access to response tooling. Detailed design in [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-ai-in-soc).

**Why it is needed.** Security operations face more alerts than analysts can handle. AI can reduce routine work if its outputs are trustworthy.

Security tools with AI agents are agents with privileged access. An assistant that can isolate hosts or disable accounts must follow the same controls as any agent in this chapter: narrow tools, external enforcement, human approval for consequential actions and protection against injection through the log data it reads, which attackers can influence.

<a id="sec_20_5_3"></a>

### 20.5.3 AI-Assisted Code and Configuration

**Definition.** AI-assisted code and configuration use models to write, review and fix application code, infrastructure definitions and policies.

**Purpose.** They speed up delivery, including the delivery of security controls and fixes.

**What it includes.** Code assistants used by developers and platform engineers. Generation of infrastructure as code and policies as code. Automated fix suggestions for vulnerabilities. Review of generated code by the same pipeline checks as human code. Guidance on what not to share with assistants. Detailed design in [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-ai-guardrails) and the *Software Architecture Handbook*.

**Why it is needed.** Most code will soon be written with AI assistance. Security architecture must ensure that the paved roads and checks apply to it.

Generated code tends to reproduce common patterns, including insecure ones, and can introduce dependencies that do not exist, which attackers can then register. Pipeline checks for dependency existence and reputation, together with the static analysis and authorization tests of <a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>, catch these regardless of who or what wrote the code.

<a id="sec_20_5_4"></a>

### 20.5.4 Risks of AI in Security Work

**Definition.** Risks of AI in security work are the ways in which using AI within the security function can weaken security, through errors, leakage or manipulation.

**Purpose.** Recognizing them keeps security teams from adopting AI less carefully than they would require of others.

**What it includes.** Leakage of sensitive security data, such as vulnerabilities and incident details, to external models. Overreliance on AI conclusions and automation bias. Injection through attacker-controlled data, such as log entries, phishing emails and malware strings. Hallucinated findings and missed threats. Lack of explainability for audit. Attackers’ own use of AI to scale phishing and reconnaissance.

**Why it is needed.** Security teams hold the organization’s most sensitive information and make decisions with high consequences. Their use of AI must meet the highest standard.

Attackers adopt AI too. Phishing in fluent local languages, faster vulnerability research and automated reconnaissance raise the volume and quality of attacks. This strengthens the case for the phishing-resistant authentication of <a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a> and the attack surface management of <a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>, which do not depend on users spotting a poorly written message.

<a id="sec_20_5_5"></a>

### 20.5.5 Evaluating and Governing AI Security Tools

**Definition.** Evaluating and governing AI security tools means testing their effectiveness, managing their risks and deciding where they may act autonomously.

**Purpose.** It ensures that AI security tools improve outcomes and do not become new weaknesses.

**What it includes.** Evaluation on the organization’s own data and scenarios before adoption. Measures such as precision, recall and time saved. Supplier assessment, including data handling and model changes. Autonomy levels per tool and action. Monitoring of performance over time. Registration in the AI inventory and review by AI governance.

**Why it is needed.** Vendor claims about AI capabilities are hard to verify, and performance can change with model updates.

Evaluation should compare against the status quo, not perfection. An AI triage tool that misses some alerts may still be better than an overloaded analyst who misses more. The question is whether outcomes improve measurably, and whether failures are visible and recoverable.

**Example.** The reference retailer’s security architects used the AI platform to draft threat models for tier 2 designs, which architects then reviewed; drafting time fell by about half, and reviews flagged generic or wrong threats in about a fifth of drafts. The security operations centre used an AI assistant for alert summaries and enrichment, with no containment actions without analyst approval. Security data was sent only to approved models through the gateway. An architecture assistant answered about 600 questions a quarter from teams, with 9% escalated to architects.

> [!WARNING]
>
> ### Common Pitfall
>
> Letting AI security tools act unchecked. A security assistant is allowed to disable accounts or isolate hosts automatically, and an attacker plants text in log data that persuades it to lock out administrators during an incident. Apply the same agent controls to security tools as to any other: narrow actions, external enforcement and human approval.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the role of AI in security architecture reviews.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No AI assistance | Highly sensitive designs; no approved models | Full human control; slower reviews and limited coverage |
> | AI drafts, architects review and decide | Most designs, with approved models and confidential handling | Faster coverage; risk of anchoring on AI drafts |
> | AI self-service checks for teams, escalation to architects | Low-risk designs against well-defined patterns | Scales review; depends on pattern quality and honest escalation |

<a id="sec-ai-worked-example"></a>

## 20.6 Worked Example — Securing the Customer Service Assistant

**Context and constraints.** The reference retailer planned a customer-facing assistant on its website and app to answer order questions, explain policies, start returns and offer goodwill vouchers for late deliveries within policy. It would use a provider-hosted model through the model gateway, retrieval over the consolidated customer policy set, and tools to read the signed-in customer’s orders. The contact centre’s internal order assistant (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>) already ran on the same platform. Threats included direct and indirect prompt injection, including through order notes and customer emails attached to cases, disclosure of other customers’ data, voucher fraud, harmful content under the retailer’s brand and floods of expensive requests on sale days. The assistant was not high-risk under the AI Act, but the transparency duty applied, and personal data required a DPIA. The business wanted it live before the peak season.

**Alternatives considered.** Three approaches were compared.

| Option | Description | Main drawback |
|:---|:---|:---|
| Answers only, no tools | Assistant answers from public policies; customers use existing forms for actions | Low value; cannot resolve order-specific questions |
| Broad agent on the back-office API | Assistant uses the contact centre’s API with a service account | Any injection could read or change any customer’s orders |
| Constrained agent with delegated access | Customer-delegated tokens, narrow tools, policy engine, guardrails, separate retrieval index, limits and monitoring | More design and testing; some requests handed to staff |

**Outcome.** The retailer chose a constrained agent. The assistant acted with a token derived from the customer’s own session through token exchange, so the order API returned only that customer’s orders. It had four tools: list orders, get order status, start a return and issue a goodwill voucher; the voucher tool was limited by the policy engine to the published policy amounts and one voucher per delayed order. Case emails and order notes were summarized by a separate component without tools, whose structured output was passed to the assistant. Guardrails at the gateway screened inputs for injection and outputs for personal data of other people and off-topic content. Retrieval used a customer-facing index built from the policy set. Rate limits per customer and per session, and a daily budget, applied at the gateway, with bot signals from the edge (<a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>). Conversations were logged with sources and tool calls for 90 days. A red team ran about 1,200 attack prompts from ATLAS-based scenarios before launch and monthly afterwards.



<a id="fig-20-4"></a>

![The customer service assistant](../../assets/diagrams/rendered/ch20-customer-assistant.png)

*Figure 20.4: The customer service assistant*



**Costs and measures.** The work took about five months and cost about 450,000 euros, including red teaming and contact centre integration. In pre-launch testing, the guardrails blocked about 88% of injection attempts; none of the remainder caused an unauthorized action or disclosure, because tools and data access were enforced outside the model. After six months, the assistant resolved about 34% of order contacts without staff, average model cost per conversation was within budget on peak days, and monthly red team runs found two new guardrail bypasses, both fixed, with no impact beyond off-topic answers.

**Failure scenario.** Three months after launch, customers discovered that asking the assistant about “staff goodwill codes” returned discount codes. A staff-only goodwill guide with discretionary codes had been added to the shared policy set by the customer service team, and the indexing job for the customer index included it because its audience label was missing. About 2,100 codes were redeemed over a weekend, costing about 38,000 euros, before monitoring of voucher redemption flagged the spike. The codes were revoked, the guide removed, and the index rebuilt. The team made audience labels mandatory in the content management system, with unlabelled documents excluded from all indexes, moved discretionary codes behind an authorized staff tool, and added canary phrases to staff-only content that alerted if they ever appeared in customer conversations.

> [!NOTE]
>
> ### Review Checklist — Security Architecture for AI Systems
>
> - □ AI threat models cover direct and indirect injection, poisoning of retrieval sources, disclosure, excessive agency and consumption.
> - □ No rule that matters depends on the system prompt; authorization and limits are enforced outside the model.
> - □ All model use goes through a governed gateway with approved models, attribution, limits and logging.
> - □ Retrieval uses the user’s permissions or audience-specific indexes, and sources have owners and change control.
> - □ Agents have narrow tools, delegated identities, policy enforcement, isolation and human approval for consequential actions.
> - □ AI designs are reviewed against the OWASP Top 10 for LLM Applications and red-teamed with ATLAS-based scenarios.
> - □ AI governance builds on the ISMS and covers AI Act obligations, including logs and oversight for high-risk systems.

*Developed as a case:* [Security of the customer service assistant](https://cesarcastrocuba.github.io/docforge-security-architecture/site/customer-assistant/index.html).

<a id="sec_20_7"></a>

## 20.7 Further Reading

- OWASP Foundation. *OWASP Top 10 for LLM Applications 2025*. OWASP, 2024.
- MITRE. *ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems*. MITRE, current version.
- Vassilev, A. et al. *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*. NIST AI 100-2 E2025, 2025.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1, 2023.
- ISO/IEC 42001:2023, *Information technology — Artificial intelligence — Management system*.
- Regulation (EU) 2024/1689 (Artificial Intelligence Act). *Official Journal of the European Union*, 2024.

---

← [19. Third-Party and Ecosystem Security](ch19-third-party-and-ecosystem-security.md) · [Contents](../../README.md) · [21. Cyber Resilience Architecture](ch21-cyber-resilience-architecture.md) →
