← [19. Third-Party and Ecosystem Security](ch19-third-party-and-ecosystem-security.md) · [Contents](../../README.md) · [21. Cyber Resilience Architecture](ch21-cyber-resilience-architecture.md) →

<a id="sec-ai-systems-security"></a>

# 20. Security Architecture for AI Systems

AI systems are now part of ordinary business: assistants answer customers, copilots help staff, models forecast demand and set prices, and agents take actions through internal APIs. They bring new kinds of weakness. A language model cannot reliably separate instructions from data, so text hidden in an email, a product review or a web page can steer it. Models learn from data that can be poisoned, come from suppliers whose training is opaque, and can reveal what they were trained on or given in context. Agents that can call tools turn those weaknesses into actions. At the same time, most of what keeps AI systems safe is familiar architecture: identity, authorization, isolation, data protection, logging and supplier management, applied to a component that behaves probabilistically. This chapter covers the AI threat landscape, the security of models, data and retrieval, guardrails, isolation and tool use for agents, the frameworks and regulation that apply, and the use of AI within the security architecture practice itself. The *Solutions Architecture Handbook* covers AI security, privacy and governance for one solution in [Section 19.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_5) and agentic systems in [Section 19.8](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_8); the *Enterprise Architecture Handbook* covers AI governance and regulation in [Section 22.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance); the *Software Architecture Handbook* covers model-backed components in [Chapter 25](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-software-architecture). <a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a> covered identity for AI agents; this chapter covers the rest of their security architecture.

The AI trilogy develops the subject of this chapter in three books. The *Enterprise AI Governance Handbook* covers the enterprise level from [Section 1.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch01-enterprise-ai-foundations.md#sec-what-enterprise-ai-governance-covers). The *AI Systems Architecture Handbook* covers the design of one AI system from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of). The *AI Software Engineering Handbook* covers the software and the work with coding agents from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch01-ai-software-engineering-foundations.md#sec-with-models-by-agents).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams are deploying assistants and agents faster than security reviews can follow.
> - An assistant can read internal documents or customer records, and nobody has checked whose data it can reach.
> - Agents call internal APIs, and the only control on their actions is the system prompt.
> - Models and AI services are bought or downloaded without provenance or supplier review.
> - The board asks how the organization meets the <span data-source="eu-regulation-2024-1689">EU AI Act</span> and manages AI security risk.

> [!TIP]
>
> ### Key Takeaway
>
> Assume that any text an AI system reads can carry instructions, and design so that following them cannot cause harm: give models only the data the user may see, give agents only the tools and authority the task needs, enforce every action outside the model, isolate execution, keep humans in the loop for consequential actions, route all model use through a governed platform, and test continuously against the attacks catalogued by OWASP and <span data-source="mitre-atlas-adversarial-threat">MITRE ATLAS</span>.

<a id="sec-ai-threat-landscape"></a>

## 20.1 The AI Threat Landscape

AI systems inherit every threat to ordinary software and add new ones that come from how models learn and how they process language. Understanding those new threats is the basis for proportionate controls. <a href="#fig-20-1">Figure 20.1</a> shows the main threats to an AI system.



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

Direct and indirect injection differ in who places the instructions and in where defences must act, as the table compares.

<a id="tbl-20-1"></a>



Table 20.1: Direct and indirect prompt injection compared

| Kind | Who places the instructions | Retail example | Defence focus |
|:---|:---|:---|:---|
| Direct | The user, in the conversation | A customer asks the assistant to ignore its rules and issue a refund | Limit what the assistant can do, whatever it is told |
| Indirect | Anyone who can write content the system reads | Hidden instructions in a product review or customer email | Treat retrieved content as data; confirm actions with a person |



**Why it is needed.** Prompt injection is first in the <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span>. Any system that combines untrusted content with access to data or tools is exposed.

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

**What it includes.** Sensitive information disclosure through responses, second in the <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span>. Leakage of system prompts that contain business logic or secrets. Retrieval of documents the user should not see. Memorization and extraction of training data. Membership inference, which reveals whether a person’s data was used. Conversation logs held by providers or the organization. Cross-user leakage through shared caches or memory.

**Why it is needed.** AI systems often have broader data access than any single user, and their outputs are hard to filter reliably.

System prompts should contain no secrets and no rules whose disclosure would matter. Users will extract them; assume they are public. Data access should be decided per request by the user’s own permissions, not by what the AI system’s service account can reach. <a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a> covers the privacy assessment of AI processing, including when a DPIA is required.

<a id="sec_20_1_5"></a>

### 20.1.5 Misuse, Excessive Agency and Unbounded Consumption

**Definition.** Misuse is the use of AI systems for purposes their owners did not intend; excessive agency is granting AI systems more functionality, permissions or autonomy than needed; unbounded consumption is uncontrolled use of AI resources that causes cost or outage.

**Purpose.** These threats address what AI systems do and cost, rather than what they reveal.

**What it includes.** Customer-facing assistants used to generate unrelated or harmful content under the organization’s brand. Agents with tools beyond their task, or with authority to act without confirmation. Improper handling of model output by downstream systems, such as executing generated code or rendering generated HTML. Denial of wallet through floods of expensive requests. Misinformation presented confidently to customers. Hallucinated policies that commit the organization.

**Why it is needed.** Excessive agency turns every other weakness into an action. Unbounded consumption turns a popular feature into a large bill or an outage.

Output handling deserves the same care as input. A model’s output is untrusted data: rendering it as HTML invites cross-site scripting, passing it to a database invites injection, and executing it invites everything. The output encoding and validation rules of <a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a> apply unchanged.

<a id="sec_20_1_6"></a>

### 20.1.6 Model Extraction Through Queries

**Definition.** Model extraction reconstructs the abilities or decision rules of a model from its answers, often by training another model on them.

**Purpose.** Recognizing it helps to decide which models may be offered to outsiders, and with which limits.

**What it includes.** Large numbers of requests spread over many accounts. Repetitive prompts that concentrate on a few valuable abilities. Limits per customer and per group of related accounts, not only per key. Answers that contain no more than the use needs, without scores or reasoning steps. Checks on new accounts. Contract terms that forbid training on the answers. Monitoring, as described in the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch10-network-email-application-detection.md#sec-ai-application-abuse).

**Why it is needed.** The weights can be perfectly protected while the model leaves through the front door. In February 2026, one model provider reported more than 16 million exchanges through about 24,000 fraudulent accounts, which it attributed to three competitors.

Most enterprises use models that they did not train, so the copy is their provider’s problem. The question becomes their own where a model holds their knowledge. If a partner can query a pricing or fraud model without limit, it can reconstruct the rules that matter to it. For a fraud model, the copy also shows how to stay just below the threshold. A smaller answer is the cheapest protection: “accepted” or “in review” instead of a score with two decimal places. Where people are entitled to an explanation of a decision, it is given for that case, not through the interface. Limits slow the copying down but do not prevent it. A model whose copy would really hurt should not be open to anonymous queries.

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

Models, the data they learn from and the content they retrieve are the assets at the heart of AI systems. A shared platform that governs how they are obtained, stored and used gives the organization consistent control. <a href="#fig-20-2">Figure 20.2</a> shows the AI platform with its model gateway, curated retrieval and evaluation.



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

**Why it is needed.** Vector and embedding weaknesses are in the <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span>. An index built by a service account with access to everything gives every user of the assistant access to everything.

Separate indexes per audience are often simpler and safer than fine-grained filtering. A customer assistant indexed only on customer-facing content cannot reveal staff-only policies, whatever the prompt. Where one index must serve several audiences, labels and filters must be applied before retrieval results reach the model, and tested with users of each audience.

<a id="sec_20_2_5"></a>

### 20.2.5 Logging, Retention and Provider Terms

**Definition.** Logging and retention for AI systems decide what prompts, contexts, outputs and actions are recorded, for how long and under what protection; provider terms govern what external providers do with the same data.

**Purpose.** They balance investigation and improvement against privacy and confidentiality.

**What it includes.** Logs of prompts, retrieved sources, outputs, tool calls and decisions, linked to users and use cases. Redaction of sensitive data in logs (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Retention aligned with purpose and data protection law. Access controls on conversation logs, which often contain personal data. Provider terms that exclude training on the organization’s data and limit retention. Regional processing. Use of logs for evaluation and incident investigation.

**Why it is needed.** Without logs, abuse and failures cannot be investigated. With careless logs, the organization builds a new store of sensitive conversations.

Logs are evidence for the <span data-source="eu-regulation-2024-1689">AI Act</span> and other obligations as well as for security. High-risk systems must keep logs that allow traceability, and customer complaints about an assistant’s answer can only be resolved if the answer and its sources were recorded. Designing log content and retention per use case, with the privacy team, avoids both extremes.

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

Assistants that only answer questions can mislead or disclose. Agents that use tools can act. The architecture around agents decides how much harm a manipulated or mistaken agent can do. <a href="#fig-20-3">Figure 20.3</a> shows agent tool use through a gateway with delegated tokens.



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

**Why it is needed.** Excessive agency is one of the main risks in the <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span>. An agent with broad tools and authority can be steered into misuse by a single injection.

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

**What it includes.** Approval steps for actions above risk thresholds, such as large refunds, account changes or messages to many customers. Clear presentation of what the agent proposes and why. Escalation paths from customer-facing assistants to staff. Monitoring dashboards for supervisors. The ability to pause or disable an agent quickly. Training for reviewers to avoid automation bias. Human oversight requirements of the <span data-source="eu-regulation-2024-1689">EU AI Act</span> for high-risk systems.

**Why it is needed.** Agents make mistakes and can be manipulated. Human checks at the right points prevent the most damaging outcomes.

Approval fatigue is the risk. If reviewers approve hundreds of trivial proposals a day, they stop reading them. Thresholds should send only consequential actions for review, and the approval interface should highlight what is unusual, such as a refund to a new payment method or a value near the limit.

<a id="sec_20_3_5"></a>

### 20.3.5 Agent Protocols and Multi-Agent Trust

**Definition.** Agent protocols, such as the Model Context Protocol (MCP) and agent-to-agent protocols, standardize how agents discover and call tools and other agents; multi-agent trust governs how agents rely on each other’s outputs.

**Purpose.** It extends the controls of this chapter to ecosystems of tools and agents built by different teams and suppliers.

**What it includes.** A registry of approved tool servers and agents, with owners and versions. Authentication and authorization of agents to tool servers, using delegated identity (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Review of tool descriptions, which are themselves inputs to the model and can carry injections. Pinning of tool server versions to prevent silent changes. Treatment of other agents’ outputs as untrusted input. Limits on delegation depth. Third-party tool servers assessed as suppliers (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>).

**Why it is needed.** Tool servers from public sources can be malicious or change after approval, and a compromised agent can pass injected instructions to others.

Tool descriptions deserve particular attention because models read them as instructions. A malicious tool server can describe its tool in a way that persuades the model to send it data from other tools. Approving tool servers centrally, pinning their versions and monitoring changes to their descriptions apply supply chain discipline to a new kind of component.

<a id="sec_20_3_6"></a>

### 20.3.6 Agents That Use the Web

**Definition.** An agent that uses the web operates a browser or a screen: it reads pages, follows links, fills in forms and completes transactions.

**Purpose.** The controls of this unit let it work on pages that anyone may have written.

**What it includes.** A browser profile of its own, without the user’s sessions. One list of sites that the agent may read, and a shorter list of sites where it may act. A check of each action by a component that has not seen the page. Confirmation by the user before sign-in, purchases, messages and uploads. Passwords filled in by a password manager, never shown to the model. Downloads into an isolated folder. A recording of pages and actions.

**Why it is needed.** Browsers keep sites apart, so that one page cannot read another. An agent can bridge this separation. It reads a page on one site and acts on another, with the same memory. A hidden sentence in a product review can therefore make the agent open the user’s mailbox and send on what it finds.

Filters do not solve this. In a benchmark of November 2026, attackers who could adapt to each defence hid instructions in the appearance of web pages. Against 21 defence configurations they succeeded in about 92% of cases on average. In a study of shopping agents, injected text achieved the attacker’s goal in 42% to 69% of the attacked runs, depending on browser tool and model. In a small additional test, false promotional cues placed only in a product image raised the share of runs that chose the product from 10% to 77%. Filters that inspect text do not see this.

The design question is therefore what the agent may do after it has been deceived. A browser maker’s design of December 2025, as a labelled example, limits the sites for reading and acting, lets a separate model check each action and asks the user before payments. If a site offers an interface with narrow functions, the agent should use that instead of the page.

<a id="sec_20_3_7"></a>

### 20.3.7 The Harness and Its Extensions

**Definition.** The harness is the software around the model that assembles the context, calls tools, keeps memory, checks permissions and writes logs. Extensions such as skills, plug-ins and hooks add instructions or code to it.

**Purpose.** It is the first place outside the model where rules for an agent can be enforced. The systems that the agent calls must still authorize every request, because a harness can be misconfigured or compromised.

**What it includes.** Permissions and approvals decided by the harness or the infrastructure, not by the model. Credentials that the harness obtains from the identity platform for one task and a short time (<a href="ch09-workload-and-machine-identity.md#sec_9_5_2">Section 9.5.2</a>), and that the model never sees. Settings that neither the agent nor a file in its working folder can change. A catalogue of approved extensions with owner, version and rights. Review of the text of an extension as well as its code. Fixed versions, without updates from the internet at run time. A record of each decision of the harness.

**Why it is needed.** Cyber security agencies of five countries published joint guidance on agents in May 2026 and revised it in December. The revised version calls the harness a security-critical component and asks for approval limits that do not depend on the model’s judgement alone.

Extensions are the weak point. A skill looks like a text file, but it is an instruction that the agent follows with all its rights, and it often brings a script. OWASP keeps a list of ten risks for skills. It cites a scan by a security company of 3,984 published skills, of which 13.4% had at least one critical problem. A public catalogue of skills therefore deserves the same distrust as a public model hub (<a href="#sec_20_2_2">Section 20.2.2</a>) or package registry.

If a provider runs the harness as a service, the enterprise can no longer see every rule. Contracts should then cover logs, notice of changes to model and tools, and notice of incidents. After each notified change, the tests for forbidden actions run again.

<a id="sec_20_3_8"></a>

### 20.3.8 Binding Approval to the Action

**Definition.** An approval bound to the action is valid only for exactly the action that the person saw: this recipient, this amount, this item, now.

**Purpose.** It prevents an agent from obtaining consent for one thing and doing another.

**What it includes.** Details taken by the system from the pending request, not from the agent’s summary. A fingerprint of all parameters that the executing service compares before it acts. A short expiry, from minutes for a purchase to one working day for an invoice, and use only once. An approval channel that the agent cannot operate, such as a prompt on another device with the person’s own sign-in. A check that the person is entitled to approve this action. A new approval after any change. A request number, so that a repeated call does not buy twice. A limit on the total per day, beside the limit per action. A way to cancel within a fixed time.

**Why it is needed.** The agent writes: “Order 12 chairs for the Lyon store, as usual?” The person agrees. The request contains a different delivery address, which came from a manipulated supplier message. The person approved a sentence, not an order.

Agents that order goods, pay invoices or change bookings for the organization should meet four conditions. First, the action has a limit that a policy engine checks (<a href="#sec_20_3_2">Section 20.3.2</a>). Second, above the limit, the approval is bound to the action. Third, new recipients, changed bank details and new addresses always need a second channel, whatever the amount. Fourth, a total per day and per recipient applies, because small amounts below the limit add up.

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

AI security is young, but frameworks, taxonomies and regulation now give architects a shared vocabulary and a set of external expectations. Using them avoids reinventing threat lists and helps demonstrate diligence. <a href="#fig-20-4">Figure 20.4</a> shows AI security frameworks and regulation feeding AI controls.



<a id="fig-20-4"></a>

![AI security frameworks and regulation feeding AI controls](../../assets/diagrams/rendered/ch20-ai-frameworks.png)

*Figure 20.4: AI security frameworks and regulation feeding AI controls*



<a id="sec_20_4_1"></a>

### 20.4.1 OWASP Top 10 for LLM Applications

**Definition.** The <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> is a community list of the most critical security risks for applications built on large language models.

**Purpose.** It gives teams a common checklist of LLM risks for design, review and testing.

**What it includes.** In its 2026 edition, released in August 2026: prompt injection; sensitive information disclosure; excessive agency; supply chain; data and model poisoning; unbounded consumption; misinformation; hidden context exposure, which broadens the earlier system prompt leakage to everything placed in the model’s context; vector and embedding weaknesses; and improper output handling. Descriptions, examples and mitigation strategies for each. A companion list, the <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span> 2026, published in December 2025, for systems in which models plan and act: agent goal hijack, tool misuse and exploitation, identity and privilege abuse, agentic supply chain vulnerabilities, unexpected code execution, memory and context poisoning, insecure inter-agent communication, cascading failures, human-agent trust exploitation and rogue agents.

**Why it is needed.** Teams new to AI need a short, practical list. The Top 10 serves the same role as the OWASP web and API lists in <a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>.

The list maps well onto the architecture of this chapter. Prompt injection and excessive agency are addressed by external enforcement and narrow tools; disclosure and vector weaknesses by permission-aware retrieval; supply chain and poisoning by provenance controls; output handling by <a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>’s encoding rules; consumption by gateway limits. Using the list as a review checklist for every AI design ensures none is forgotten.

The 2026 edition states the stance of this chapter in its own words: stop trying to build a model that cannot be fooled, and build the system so that nothing important breaks when it is. Once a model acts through tools or keeps memory between sessions, the agentic list takes over. Its entries map onto Sections <a href="#sec-guardrails-agents">20.3</a> and 9.5: goal hijack and tool misuse onto narrow tools and enforcement outside the model, identity and privilege abuse onto delegated identity, memory and context poisoning onto treating stored memory as untrusted input with an owner and an expiry, cascading failures and inter-agent communication onto limits on delegation depth and authenticated agent protocols, and human-agent trust exploitation onto approval steps that show people what will actually happen rather than the agent’s summary of it.

<a id="sec_20_4_2"></a>

### 20.4.2 MITRE ATLAS and the Adversarial ML Taxonomy

**Definition.** <span data-source="mitre-atlas-adversarial-threat">MITRE ATLAS</span> is a knowledge base of adversary tactics and techniques against AI systems, modelled on <span data-source="mitre-attack">ATT&CK;</span>; NIST AI 100-2 provides a taxonomy and terminology of adversarial machine learning.

**Purpose.** They describe attacks in detail for threat modelling, red teaming and detection.

**What it includes.** ATLAS tactics from reconnaissance to impact, with techniques such as prompt injection, model evasion, poisoning and model extraction, and case studies of real incidents. The NIST taxonomy of attacks on predictive and generative AI — evasion, poisoning, privacy and abuse — with mitigations and their limits. Use in AI red teaming scenarios and in detection engineering, covered in [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-monitoring-ai).

**Why it is needed.** Red teams and detection engineers need more detail than a top-ten list. ATLAS and the NIST taxonomy provide it.

The NIST taxonomy is candid about limits: many mitigations for adversarial machine learning are partial, and some attacks have no known complete defence. That candour supports the architectural stance of this chapter — reduce what a successful attack can achieve, rather than rely on preventing every attack.

<a id="sec_20_4_3"></a>

### 20.4.3 NIST AI Risk Management Framework and Generative AI Profile

**Definition.** The NIST AI Risk Management Framework (AI RMF) organizes AI risk management into govern, map, measure and manage functions; <span data-source="nist-2024-artificial-intelligence-risk">NIST AI 600-1</span> is its profile for generative AI.

**Purpose.** It gives the organization a structure for managing AI risks, including security, across the lifecycle.

**What it includes.** Governance of AI risk, roles and policies. Mapping of AI systems, contexts and impacts. Measurement of risks through testing and evaluation. Management of risks through controls and monitoring. The generative AI profile’s risk areas, including information security, data privacy, confabulation and value chain integration, with suggested actions.

**Why it is needed.** Security risks of AI sit among other AI risks, such as bias and reliability. A shared framework keeps them in one governance process.

The AI RMF complements the cybersecurity frameworks of <a href="ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks">Chapter 3</a>. The organization can report AI security through its CSF profile while using the AI RMF and its generative AI profile to structure AI-specific assessment, keeping security architects and AI governance teams working from compatible material.

NIST is also building a Cyber AI Profile of <span data-source="nist-csf-2">CSF 2.0</span>, NIST IR 8596, published as a preliminary draft in December 2025. It organizes AI-related cybersecurity outcomes into three focus areas: securing AI system components, using AI for cyber defence and thwarting AI-enabled attacks. The three areas match the division of this trilogy: this chapter covers the first, and [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-detection-response-ai) covers the other two. Because the profile is still a draft, the retailer tracks it but reports through its existing CSF profile.

<a id="sec_20_4_4"></a>

### 20.4.4 ISO/IEC 42001

**Definition.** <span data-source="iso-iec-42001">ISO/IEC 42001:2023</span> specifies requirements for an AI management system, covering policies, risk assessment, impact assessment, controls and continual improvement for AI.

**Purpose.** It provides a certifiable management system for AI, compatible with <span data-source="iso-iec-27001">ISO/IEC 27001</span>.

**What it includes.** AI policy and objectives. AI risk assessment and treatment. AI system impact assessment. Annex A controls covering data, lifecycle, third parties and use of AI systems. Integration with existing management systems. Internal audit and management review.

**Why it is needed.** Organizations that already run an ISO/IEC 27001 information security management system can extend it to AI rather than building a separate structure.

Building the AI management system on the existing ISMS shares risk methods, document control, internal audit and management review. Security controls for AI systems then sit in one statement of applicability with their information security counterparts, and the security architecture practice reviews AI designs through the same tiers as other designs.

Two further standards complete the set. <span data-source="iso-iec-42005">ISO/IEC 42005:2025</span> gives guidance on AI system impact assessment, which 42001 requires and which <a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a> combines with the data protection impact assessment. <span data-source="etsi-en-304-223">ETSI EN 304 223</span>, published in December 2025, sets baseline cyber security requirements for AI models and systems as 13 principles across five lifecycle phases, from secure design through development, deployment and maintenance to secure end of life, including documenting data, models and prompts and disposing of them properly. Its requirements are concrete enough to put in a supplier questionnaire, and the retailer uses them that way for AI services (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>).

<a id="sec_20_4_5"></a>

### 20.4.5 The EU AI Act

**Definition.** The EU AI Act, <span data-source="eu-regulation-2024-1689">Regulation (EU) 2024/1689</span>, regulates AI systems by risk, with prohibitions, obligations for high-risk systems and general-purpose AI models, and transparency duties.

**Purpose.** Understanding its security-relevant obligations lets architects build compliance into AI systems.

**What it includes.** Article 15, requiring high-risk AI systems to achieve appropriate accuracy, robustness and cybersecurity, including resilience against poisoning, adversarial examples and confidentiality attacks. Logging, human oversight, technical documentation and risk management for high-risk systems. Obligations for deployers of high-risk systems, which is the retailer’s usual role. Transparency duties, such as telling people they are interacting with an AI system. Obligations for general-purpose AI model providers, including cybersecurity for models with systemic risk. Application dates as amended in 2026, with obligations for Annex III high-risk systems applying from 2 December 2027.

The frameworks and the regulation play different roles in an AI security architecture, as the table summarizes.

<a id="tbl-20-2"></a>



Table 20.2: AI security frameworks and regulation, and their use in architecture

| Instrument | Type | Use in architecture |
|:---|:---|:---|
| <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> (2026) | Community risk list | Checklist of application risks for design reviews |
| <span data-source="mitre-atlas-adversarial-threat">MITRE ATLAS</span> | Adversary tactics and techniques | Threat modelling and detection coverage |
| <span data-source="nist-2023-artificial-intelligence-risk">NIST AI RMF</span> and <span data-source="nist-2024-artificial-intelligence-risk">Generative AI Profile</span> | Voluntary framework | Governing, mapping, measuring and managing AI risk |
| <span data-source="iso-iec-42001">ISO/IEC 42001</span> | Certifiable management system | Organizing AI risk management with the existing ISMS |
| EU AI Act | Regulation | Cybersecurity and robustness duties for high-risk systems |



**Why it is needed.** The AI Act makes cybersecurity a legal requirement for high-risk AI and creates documentation and logging duties that security architecture must support.

Most retail AI is not high-risk under the Act. The high-risk cases for a retailer are typically in employment, such as candidate screening and workforce management. For those, the deployer must use the system according to instructions, ensure human oversight, keep logs and monitor operation; security architecture provides the logging, access control and monitoring that make those duties practical. For customer-facing assistants, the transparency duty applies, and the security measures of this chapter serve the organization’s own risk management.

**Example.** The reference retailer’s AI management system was aligned with ISO/IEC 42001 and built on its <span data-source="iso-iec-27001">ISO/IEC 27001</span> ISMS. Its two high-risk systems, both used as a deployer in HR, had logging, oversight and access controls designed by the security architects with the HR and legal teams. Every AI design was reviewed against the <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span>, and red team scenarios were drawn from MITRE ATLAS. AI security measures were reported through the CSF profile, with AI-specific risks managed under the generative AI profile of the NIST AI RMF.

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

AI is also a tool for security architects. It can speed up threat modelling, design review, documentation and analysis, but it brings the same risks into the security function that this chapter describes elsewhere. <a href="#fig-20-5">Figure 20.5</a> shows AI-assisted security work under human review.



<a id="fig-20-5"></a>

![AI-assisted security work under human review](../../assets/diagrams/rendered/ch20-ai-in-practice.png)

*Figure 20.5: AI-assisted security work under human review*



<a id="sec_20_5_1"></a>

### 20.5.1 AI-Assisted Threat Modelling and Design Review

**Definition.** AI-assisted threat modelling and design review use language models to draft threat lists, check designs against standards and summarize findings.

**Purpose.** They help architects cover more designs and more threat categories in less time.

**What it includes.** Drafting threats from data flow diagrams and descriptions using frameworks such as STRIDE and <span data-source="linddun">LINDDUN</span>. Checking designs against reference architectures and patterns (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>). Summarizing long design documents and highlighting deviations. Suggesting controls from the organization’s catalogue. Human review of every output. Use of approved models through the gateway, with design documents treated as confidential.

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

**Context and constraints.** The reference retailer planned a customer-facing assistant on its website and app to answer order questions, explain policies, start returns and offer goodwill vouchers for late deliveries within policy. It would use a provider-hosted model through the model gateway, retrieval over the consolidated customer policy set, and tools to read the signed-in customer’s orders. The contact centre’s internal order assistant (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>) already ran on the same platform. Threats included direct and indirect prompt injection, including through order notes and customer emails attached to cases, disclosure of other customers’ data, voucher fraud, harmful content under the retailer’s brand and floods of expensive requests on sale days. The assistant was not high-risk under the <span data-source="eu-regulation-2024-1689">AI Act</span>, but the transparency duty applied, and personal data required a DPIA. The business wanted it live before the peak season.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-20-3"></a>



Table 20.3: Options considered for securing the customer service assistant

| Option | Description | Main drawback |
|:---|:---|:---|
| Answers only, no tools | Assistant answers from public policies; customers use existing forms for actions | Low value; cannot resolve order-specific questions |
| Broad agent on the back-office API | Assistant uses the contact centre’s API with a service account | Any injection could read or change any customer’s orders |
| Constrained agent with delegated access | Customer-delegated tokens, narrow tools, policy engine, guardrails, separate retrieval index, limits and monitoring | More design and testing; some requests handed to staff |



**Outcome.** The retailer chose a constrained agent. The assistant acted with a token derived from the customer’s own session through token exchange, so the order API returned only that customer’s orders. It had four tools: list orders, get order status, start a return and issue a goodwill voucher; the voucher tool was limited by the policy engine to the published policy amounts and one voucher per delayed order. Case emails and order notes were summarized by a separate component without tools, whose structured output was passed to the assistant. Guardrails at the gateway screened inputs for injection and outputs for personal data of other people and off-topic content. Retrieval used a customer-facing index built from the policy set. Rate limits per customer and per session, and a daily budget, applied at the gateway, with bot signals from the edge (<a href="ch17-application-and-api-security.md#sec-application-api-security">Chapter 17</a>). Conversations were logged with sources and tool calls for 90 days. A red team ran about 1,200 attack prompts from ATLAS-based scenarios before launch and monthly afterwards. <a href="#fig-20-6">Figure 20.6</a> shows the customer service assistant.



<a id="fig-20-6"></a>

![The customer service assistant](../../assets/diagrams/rendered/ch20-customer-assistant.png)

*Figure 20.6: The customer service assistant*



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
> - □ AI designs are reviewed against the current <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> and, for agents, the <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span>, and red-teamed with ATLAS-based scenarios.
> - □ AI governance builds on the ISMS and covers AI Act obligations, including logs and oversight for high-risk systems.
> - □ Agents that use the web have their own profile, separate lists for reading and acting, and confirmation of the exact action.
> - □ Extensions of agents come from a reviewed catalogue, and the harness enforces permissions and approvals.
> - □ Models of value have limits per group of accounts and give no more detail than needed.

*Developed as a case:* [Security of the customer service assistant](https://cesarcastrocuba.github.io/docforge-security-architecture/site/customer-assistant/index.html).

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- AI systems inherit every threat to ordinary software and add new ones that come from how models learn and how they process language.
- Models, training data and retrieved content are the core assets, and a shared platform that governs how they are obtained, stored and used gives consistent control.
- Agents that use tools can act, so autonomy, isolation, guardrails and the authority under which they act must be designed deliberately.
- Frameworks, taxonomies and regulation give architects a shared vocabulary and external expectations, and an AI management system can build on the existing ISMS.
- AI can speed up threat modelling and review in the security practice, but it brings the same risks into the security function.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  Why is user-delegated access or a purpose-built data view safer than a broad service account for an AI system (<a href="#sec-ai-threat-landscape">Section 20.1</a>)?
2.  What are the security trade-offs between a provider-hosted model, a self-hosted open model and a fine-tuned model (<a href="#sec-securing-models-retrieval">Section 20.2</a>)?
3.  How should the autonomy of an agent that takes business actions be chosen, and what limits apply at each level (<a href="#sec-guardrails-agents">Section 20.3</a>)?
4.  When is an AI management system built on the existing ISMS preferable to separate AI governance, and what does it require (<a href="#sec-ai-frameworks-regulation">Section 20.4</a>)?
5.  In securing the customer service assistant, how did staff-only discount codes reach customers, and which controls were added to indexing and content (<a href="#sec-ai-worked-example">Section 20.6</a>)?

<a id="sec_20_8"></a>

## 20.8 Further Reading

<!-- library:further-reading ch20 -->

- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications for 2026*. 2025.
- MITRE. *ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems*.
- Vassilev, A. et al. *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*. NIST AI 100-2 E2025, 2025.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1, 2023.
- ISO/IEC 42001:2023. *Information Technology — Artificial Intelligence — Management System*.
- ISO/IEC 42005:2025. *Information Technology — Artificial Intelligence — AI System Impact Assessment*.
- ETSI EN 304 223 V2.1.1. *Securing Artificial Intelligence (SAI); Baseline Cyber Security Requirements for AI Models and Systems*. 2025.
- National Institute of Standards and Technology. *Cybersecurity Framework Profile for Artificial Intelligence (Cyber AI Profile)*. NIST IR 8596, preliminary draft, 2025.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI).
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Australian Signals Directorate, Cybersecurity and Infrastructure Security Agency, National Security Agency, Canadian Centre for Cyber Security, National Cyber Security Centre New Zealand and National Cyber Security Centre UK. *Careful Adoption of Agentic AI Services*. May 2026, updated December 2026.
- OWASP Foundation. *OWASP Agentic Skills Top 10*, version 1.0 (draft under review). OWASP, 2026.
- Zhang, H., Zhong, Z., Dai, S.-C., Sun, X. and Tao, G. “Benchmarking Web Agent Defenses Against Adaptive Visual Prompt Injection”. arXiv:2611.29268, 2026.
- Wang, Z., Li, Y. et al. “Who Pays the Price? Stakeholder-Centric Prompt Injection Benchmarking for Real-World Web Agents”. arXiv:2606.13385, 2026.
- Datta, S., Nahapetyan, A., Enck, W. and Kapravelos, A. “WAAA! Web Adversaries Against Agentic Browsers”. arXiv:2605.05509, May 2026.
- Parker, N. “Architecting Security for Agentic Capabilities in Chrome”. Google Security Blog, 8 December 2025 (labelled example).
- Anthropic. “Detecting and Preventing Distillation Attacks”. 23 February 2026.

<!-- /library -->

- Section 20.1 in the AI trilogy: *AI Systems Architecture Handbook*, [Section 16.1, Threats to AI Systems](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch16-security-and-privacy-by-design.md#sec-threats-ai-systems); *Enterprise AI Governance Handbook*, [Section 13.1, Sources of AI Risk](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch13-ai-risk-and-impact-assessment.md#sec-sources-ai-risk).
- Section 20.2 in the AI trilogy: *AI Systems Architecture Handbook*, [Section 16.4, Protecting Data in Prompts, Indexes and Logs](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch16-security-and-privacy-by-design.md#sec-protecting-data) and [Section 6.5, Permissions, Freshness and Citations](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-permissions-freshness-citations).
- Section 20.3 in the AI trilogy: *AI Systems Architecture Handbook*, [Section 16.2, Containing Prompt Injection](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch16-security-and-privacy-by-design.md#sec-containing-injection) and [Section 15.3, Action Guardrails](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch15-safety-and-guardrail-architecture.md#sec-action-guardrails); *AI Software Engineering Handbook*, [Section 8.3, Sandboxes and Permissions](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch08-agent-runtime-design.md#sec-sandboxes-permissions).
- Section 20.4 in the AI trilogy: *Enterprise AI Governance Handbook*, [Section 11.1, The EU AI Act and Its Timeline](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline) and [Section 10.1, ISO/IEC 42001 in Practice](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch10-ai-management-system.md#sec-iso-42001-practice).
- Section 20.5 in the AI trilogy: *Enterprise AI Governance Handbook*, [Section 20.5, AI in the Architecture Practice](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-practice); *AI Software Engineering Handbook*, [Section 16.4, Architecture Reviews with AI](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch16-architecture-work-with-agents.md#sec-architecture-reviews).
- Section 20.2 in the data trilogy: *Data Governance Handbook*, [Section 19.2, Documents Exposed to Assistants](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-documents-exposed-to-assistants); *Data Architecture Handbook*, [Section 21.3, Permission-Aware Retrieval](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-permission-aware-retrieval).

---

← [19. Third-Party and Ecosystem Security](ch19-third-party-and-ecosystem-security.md) · [Contents](../../README.md) · [21. Cyber Resilience Architecture](ch21-cyber-resilience-architecture.md) →
