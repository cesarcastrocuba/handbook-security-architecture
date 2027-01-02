← [16. Privacy Engineering Architecture](ch16-privacy-engineering-architecture.md) · [Contents](../../README.md) · [18. Operational Technology, Stores and IoT](ch18-ot-stores-and-iot.md) →

<a id="sec-application-api-security"></a>

# 17. Application and API Security Architecture

Applications are where business logic meets attackers. Customers, partners, bots and fraudsters reach the organization mainly through web front ends, mobile apps and APIs, and every one of those interfaces exposes functions that can be misused: reading another customer’s orders, applying a discount twice, refunding to the wrong card, injecting a script that captures payment details. Network and identity controls narrow who can reach an application; application security architecture decides what they can do once they are there. It defines the shared components and requirements that make applications secure by default, the architecture for exposing and protecting APIs, the controls that keep browsers and mobile clients from turning against their users, the security of events and messages between systems, and the defences against abuse of legitimate business functions. The *Solutions Architecture Handbook* covers secure development and security testing for one solution in [Section 13.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_5); the *Software Architecture Handbook* covers API security design in [Section 12.6](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch12-api-design.md#sec-api-security) and front-end architecture in [Chapter 13](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch13-front-end-architecture.md#sec-front-end-architecture). [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices) covers how secure code is built, tested and released; this chapter covers the architecture into which that code fits.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Each team implements authentication, authorization and input handling in its own way.
> - Nobody knows how many APIs the organization exposes or which ones handle personal or payment data.
> - The checkout or account pages load dozens of third-party scripts that nobody reviewed.
> - Events and webhooks carry sensitive data between systems with little authentication or validation.
> - Fraud and abuse — coupon stacking, refund abuse, scalping bots — cost more than technical attacks.

> [!TIP]
>
> ### Key Takeaway
>
> Give teams shared security components and a requirement baseline so that secure applications are the default; inventory every API and enforce authorization at the level of objects and functions, not just endpoints; control what runs in customers’ browsers, especially on payment pages; authenticate and validate events and webhooks as carefully as API calls; and model abuse of business functions alongside technical attacks.

<a id="sec-appsec-reference-architecture"></a>

## 17.1 Application Security Reference Architecture

An application security reference architecture describes how secure applications are built in the organization: which requirements apply, which shared components provide security functions, and which classes of weakness each layer must prevent. <a href="#fig-17-1">Figure 17.1</a> shows the application security reference architecture.



<a id="fig-17-1"></a>

![The application security reference architecture](../../assets/diagrams/rendered/ch17-appsec-reference.png)

*Figure 17.1: The application security reference architecture*



<a id="sec_17_1_1"></a>

### 17.1.1 Layers of Application Security

**Definition.** The layers of application security are the places in an application’s architecture where security functions are applied: client, edge, gateway, service, data and supporting platform.

**Purpose.** They assign each security function to a layer, so that responsibilities are clear and defences overlap without gaps.

**What it includes.** Client controls such as content security policy and secure storage on devices. Edge controls such as web application and API protection and bot management (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Gateway controls for authentication, coarse authorization, schema validation and rate limits. Service controls for fine-grained authorization, business rules, input validation and output encoding. Data controls for queries, encryption and masking (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Platform controls for secrets, identity and runtime hardening (Chapters <a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">9</a> and <a href="ch13-platform-and-workload-security.md#sec-platform-workload-security">13</a>).

**Why it is needed.** Without a layered model, teams either assume another layer handles a control or duplicate it inconsistently. A web application firewall cannot enforce object-level authorization; a service cannot absorb a volumetric attack.

The most important rule is that the service owns its own authorization and business rules. Edges and gateways reduce noise and enforce coarse policy, but they cannot know whether a customer may see a particular order or whether a refund exceeds the original payment. Designs that rely on the gateway for such decisions leave the service exposed to any caller who reaches it by another route.

<a id="sec_17_1_2"></a>

### 17.1.2 Requirements with OWASP ASVS

**Definition.** The OWASP <span data-source="owasp-2025-application-security-verification">Application Security Verification Standard</span> (ASVS) is a catalogue of security requirements for applications, organized by area and by level of assurance.

**Purpose.** It gives the organization a common, testable baseline of application security requirements.

**What it includes.** ASVS version 5.0 chapters covering areas such as authentication, session management, authorization, validation, cryptography, APIs, configuration and logging. Three levels of increasing rigour. Selection of a level per application tier, for example level 2 for most applications and level 3 for payment and privileged applications. Mapping of requirements to shared components and paved roads. Inclusion in the requirement baselines of <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>. Verification through testing and review.

**Why it is needed.** “Make it secure” is not a requirement. A standard catalogue makes expectations explicit, comparable across teams and verifiable by testers.

Most ASVS requirements should be met once, by shared components, rather than by every team. When the authentication library, session service and API gateway satisfy the relevant requirements, a team adopting them inherits compliance and needs to verify only its own business-specific controls. The baseline then becomes a checklist of what the paved road does not cover.

<a id="sec_17_1_3"></a>

### 17.1.3 Shared Security Components

**Definition.** Shared security components are libraries, services and templates that implement common security functions for all applications.

**Purpose.** They let teams build secure applications without reimplementing difficult controls.

**What it includes.** Authentication and token validation libraries integrated with the identity provider (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Authorization clients for the policy decision points of <a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>. Input validation and output encoding libraries per framework. Secure HTTP header middleware. Logging libraries that redact sensitive data. Cryptographic wrappers (<a href="ch15-cryptography-and-key-management.md#sec-cryptography-key-management">Chapter 15</a>). Secret access clients (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Service templates that wire them together by default.

**Why it is needed.** Weaknesses such as broken authentication, injection and missing headers recur because each team solves the same problems from scratch, often under time pressure.

Shared components succeed when they are easier than the alternative. A template that produces a new service with authentication, authorization hooks, headers and logging already configured is adopted; a library that requires reading a long guide is bypassed. Ownership matters too: components need a team that maintains them, patches them and supports their users, or they become another source of vulnerable dependencies.

<a id="sec_17_1_4"></a>

### 17.1.4 Application Weakness Classes

**Definition.** Application weakness classes are categories of vulnerabilities, such as those in the <span data-source="owasp-top-10-2025">OWASP Top 10:2025</span>, that recur across applications and should be prevented by design.

**Purpose.** They focus the reference architecture on the weaknesses most likely to be exploited.

**What it includes.** Broken access control, which remains the most common serious weakness. Security misconfiguration. Software supply chain failures, added as a category in the 2025 edition. Cryptographic failures. Injection. Insecure design. Authentication failures. Software and data integrity failures. Logging and alerting failures. Mishandling of exceptional conditions, also new in 2025. For each class, the layer and component that prevents it, and the tests that detect it.

**Why it is needed.** Prevention by design is cheaper than finding and fixing the same weakness in every application.

Some classes are best prevented by architecture, others by components. Injection is largely prevented by parameterized query libraries and safe templating. Broken access control needs architectural patterns: deny by default, authorization checks on every object access, and externalized policies where rules are complex. Mishandling of exceptional conditions requires failing closed — a service that cannot reach the authorization service must deny, not allow.

<a id="sec_17_1_5"></a>

### 17.1.5 Security Testing in the Architecture

**Definition.** Security testing in the architecture defines which testing techniques apply to which layers and application tiers, and where their results feed decisions.

**Purpose.** It ensures that the controls designed in the reference architecture are verified, not assumed.

**What it includes.** Static analysis for code-level weaknesses. Software composition analysis for vulnerable dependencies. Dynamic and API testing against running applications, authenticated where possible. Tests of authorization rules with multiple users and roles. Penetration testing for tier 1 applications and significant changes. Abuse-case tests for business logic (<a href="#sec-business-logic-abuse">17.5</a>). Results linked to the risk register and to release decisions.

Each testing technique finds a different class of weakness at a different point in delivery, as the table compares.

<a id="tbl-17-1"></a>



Table 17.1: Application security testing techniques compared

| Technique | Finds | When |
|:---|:---|:---|
| Static analysis | Code-level weaknesses | On every change |
| Software composition analysis | Vulnerable dependencies | On every build and continuously |
| Dynamic and API testing | Weaknesses visible in a running application | Before release, authenticated where possible |
| Multi-user authorization tests | Broken access control | In pipelines and before release |
| Penetration testing | Chained and design weaknesses | Tier 1 applications and significant changes |
| Abuse-case tests | Business logic abuse | With the features they protect |



**Why it is needed.** Each technique finds different weaknesses. Static analysis misses authorization flaws; penetration tests are too infrequent for weekly releases.

Authorization testing deserves particular investment because broken access control dominates real breaches. Automated tests that call every API endpoint as several users, checking that each sees only its own objects, catch the flaws that scanners miss. [*Secure Software Delivery*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch08-dynamic-interactive-and-api-testing.md#sec-testing-authn-authz) covers testing pipelines in depth; the architecture’s role is to define which assurance each tier requires.

<a id="sec_17_1_6"></a>

### 17.1.6 Flaws Below the Application

**Definition.** A flaw below the application is a vulnerability in the language runtime or web framework that handles a request before the application’s own code runs.

**Purpose.** The architecture prepares for it, because the application cannot defend itself against it.

**What it includes.** A register of the runtime and framework version that each service really runs. Supported versions only. A prepared way to block a request pattern at the edge, or to take a service off the internet. Processes with few rights, few secrets and restricted outbound connections. A rebuild that does not depend on the team that wrote the service.

Two labelled examples show how little time there is.

<a id="tbl-17-2"></a>



Table 17.2: Labelled examples of flaws below the application

| Example | What happened | Lesson |
|:---|:---|:---|
| React Server Components, December 2025 | One request could run code on the server without sign-in. Applications could be affected even if they had no server functions of their own | Teams must know what the framework adds |
| PHP, October 2026 | Two critical flaws that could let an attacker run code without sign-in. Limited details leaked a day before the release, which was brought forward, and attacks were seen on the day of the release | The first patch window is measured in hours |



**Why it is needed.** Input validation, authorization and careful code do not help if the flaw is triggered before they run. What helps is the design around the process. If the process can read one database and reach two addresses, the attacker cannot easily go further. They still hold everything that passes through the process: its secrets, its users’ sessions and the pages it sends. Few rights limit the damage; they do not remove it.

Temporary rules at the edge buy time, but they are not a fix. In the first example, the maintainers told users not to rely on the providers’ filters. In the second, they stated that there was no complete mitigation, only the update. A service that was reachable before the update is treated as possibly compromised: preserve logs, look for new files, accounts and jobs, rebuild it from a clean image and replace the secrets that the process could read. The [*Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch20-vulnerability-management-for-software.md#sec-patching-at-scale) describes the emergency update itself.

**Example.** The reference retailer adopted <span data-source="owasp-2025-application-security-verification">ASVS</span> 5.0 at level 2 for all customer-facing and internal applications and level 3 for payment, refund and privileged administration applications. The platform team published service templates for its two main languages with authentication, authorization clients, headers, redacting logs and secret access built in. After a year, 71% of services had been created from or migrated to the templates. An automated authorization test suite, run against every API in pre-production with three test customers, found 14 object-level authorization flaws in its first run.

> [!WARNING]
>
> ### Common Pitfall
>
> Relying on the web application firewall. The firewall blocks common injection patterns, and the team assumes the application is protected, while any customer can read another customer’s orders by changing an identifier. Edge controls reduce noise; object-level authorization must be enforced in the service.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how application security requirements are met.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each team implements the baseline | Few teams with strong security skills | Flexible; inconsistent quality and repeated effort |
> | Shared components and service templates | Many teams building similar services | Consistent and efficient; components need owners and support |
> | Platform enforcement at gateways and meshes | Controls that do not depend on business context | Uniform coverage; cannot replace service-level authorization |

<a id="sec-api-security-architecture"></a>

## 17.2 API Security Architecture

APIs expose business functions directly, without the constraints a user interface imposes. They are the main interface for mobile apps, partners and services, and the main target of automated attacks. <a href="#fig-17-2">Figure 17.2</a> shows API security from inventory to object-level authorization.



<a id="fig-17-2"></a>

![API security from inventory to object-level authorization](../../assets/diagrams/rendered/ch17-api-security.png)

*Figure 17.2: API security from inventory to object-level authorization*



<a id="sec_17_2_1"></a>

### 17.2.1 API Inventory and Exposure Classes

**Definition.** An API inventory records every API the organization exposes or consumes, with its owner, exposure, data sensitivity and controls; exposure classes group APIs by who can reach them.

**Purpose.** It makes the attack surface visible and assigns proportionate controls to each API.

**What it includes.** Public APIs for customers and mobile apps, partner APIs, internal APIs and administrative APIs. Specifications, such as OpenAPI documents, versioned with code. Data classification of request and response fields. Authentication and authorization models. Discovery from gateways, traffic analysis and code to find undocumented, deprecated and shadow APIs (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>). Retirement of unused versions.

The exposure classes differ in who calls the API and in the controls each needs, as the table summarizes.

<a id="tbl-17-3"></a>



Table 17.3: API exposure classes and the controls each needs

| Class | Callers | Authentication | Main concerns |
|:---|:---|:---|:---|
| Public | Customers, web and mobile apps | User tokens through the authorization code flow with PKCE | Object-level authorization, bots, abuse |
| Partner | Suppliers, marketplaces, carriers | Mutual TLS or private-key JWT, scoped tokens | Over-broad scopes, contractual limits |
| Internal | Other services of the organization | Workload identity, mutual TLS | Lateral movement, implicit trust |
| Administrative | Operators and support tools | Phishing-resistant authentication, privileged paths | Privilege abuse, exposure to the internet |



**Why it is needed.** Unknown APIs are unprotected APIs. Improper inventory management is one of the <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span> risks, and old versions left running are a common route for attackers.

Exposure class drives the control set. A public API used by the mobile app needs bot management, strict rate limits and token binding; a partner API needs strong client authentication and contractual limits; an internal API needs workload identity and service-level authorization. Classifying each API at creation, in its specification, lets the gateway and review processes apply the right defaults.

<a id="sec_17_2_2"></a>

### 17.2.2 Gateways and Policy Enforcement

**Definition.** API gateways are enforcement points that authenticate callers, apply coarse authorization, validate requests and limit usage before traffic reaches services.

**Purpose.** They provide consistent protection for all APIs of an exposure class and a single place to observe API traffic.

**What it includes.** Token validation for user and client credentials (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Mutual TLS for partners and services. Schema validation against specifications, rejecting unexpected fields and types. Rate limits and quotas per client and per user. Request size limits. Header normalization and removal of internal headers. Logging of API calls with client and user identity. Policies managed as code. Separate gateways or configurations per exposure class.

**Why it is needed.** Without a gateway, each service implements authentication, validation and limits differently, and some do not implement them at all.

Schema validation is underused. Rejecting requests that do not match the specification blocks mass assignment, where an attacker adds fields such as “role” or “price” that the service then binds to internal objects, and reduces the input space for injection. It depends on accurate specifications, which is another reason to generate them from code or keep them under version control.

<a id="sec_17_2_3"></a>

### 17.2.3 Object and Function-Level Authorization

**Definition.** Object-level authorization checks that a caller may access the specific object requested; function-level authorization checks that the caller may invoke the function at all.

**Purpose.** They prevent the most common and damaging API weaknesses: broken object-level and function-level authorization.

**What it includes.** Checks on every access to an object identified by the caller, such as an order, address or payment method, against the caller’s relationship to it. Function-level checks for administrative and privileged operations, enforced in the service. Unpredictable identifiers as a supplementary measure, not a control. Property-level filtering so that responses include only fields the caller may see. Policies externalized for complex rules (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Automated tests with multiple identities (<a href="#sec_17_1_5">17.1.5</a>).

**Why it is needed.** Broken object-level authorization has been the top risk in every edition of the <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span>, because APIs expose identifiers directly and each endpoint must check them.

The pattern that prevents it is simple to state and easy to forget: never trust an identifier from the caller without checking ownership. Data access layers that require the caller’s identity for every query, so that “get order by identifier” becomes “get order by identifier for this customer”, make the check structural rather than relying on each developer to remember it.

<a id="sec_17_2_4"></a>

### 17.2.4 Resource Consumption and Abuse Controls

**Definition.** Resource consumption controls limit how much load, data and cost a caller can generate through an API.

**Purpose.** They protect availability, cost and data against both attacks and faulty clients.

**What it includes.** Rate limits per client, user, address and endpoint. Quotas over longer periods. Limits on page sizes, batch sizes, query complexity and upload sizes. Timeouts and circuit breakers. Protection of expensive operations such as search, password reset and SMS sending, which cost money per call. Bot management at the edge for public APIs (<a href="#sec_17_5_3">17.5.3</a>). Monitoring of consumption per client.

**Why it is needed.** Unrestricted resource consumption lets attackers exhaust capacity, run up provider bills or extract entire datasets through paging.

Expensive operations need specific limits. An endpoint that sends a verification code by SMS can be abused to send thousands of messages to premium-rate numbers, costing the organization money directly. Limits per phone number, per account and per address, and monitoring of spend, contain such abuse. Data extraction through legitimate endpoints, such as paging through a product or store catalogue, needs limits sized to genuine use.

Endpoints backed by large language models change the cost equation. Each request can consume thousands of tokens of paid inference, one prompt can trigger a chain of tool calls, and an attacker can use a public assistant as free compute or drive its bill up on purpose; the <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> 2026 ranks this unbounded consumption sixth. Limits should therefore count tokens and tool calls as well as requests, per user, per session and in total, with daily budgets that degrade the service gracefully when reached, as the retailer’s customer assistant does (<a href="ch20-security-architecture-for-ai-systems.md#sec-ai-worked-example">Section 20.6</a>). Tool servers exposed to agents, such as Model Context Protocol servers, are APIs in their own right: they belong in the API inventory, behind the gateway, with the same authentication, object-level authorization and limits as any other API.

<a id="sec_17_2_5"></a>

### 17.2.5 Partner and Third-Party APIs

**Definition.** Partner and third-party API security covers APIs exposed to partners and APIs the organization consumes from others.

**Purpose.** It protects both directions of integration with suppliers, marketplaces, carriers and payment providers.

**What it includes.** Strong client authentication for partners, such as mutual TLS and private-key JWT, and high-security profiles such as FAPI 2.0 for sensitive APIs (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Scoped, short-lived tokens per partner. Contractual and technical limits on use. For consumed APIs, validation of responses as untrusted input, timeouts, and protection against redirects and server-side request forgery. Monitoring of partner behaviour. Offboarding when partnerships end (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>).

**Why it is needed.** Partners are a route into the organization, and data received from partner APIs can carry attacks. Unsafe consumption of APIs is one of the <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span> risks.

Data from partners deserves the same suspicion as data from customers. A carrier’s tracking API that returns a field rendered in the customer’s order page can carry a script if the carrier is compromised. Validating and encoding partner data, and treating partner URLs as untrusted, prevent a compromise at the partner from becoming a compromise of the organization’s customers.

**Example.** The reference retailer’s API inventory, combining gateway configurations, traffic discovery (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>) and code repositories, listed about 1,100 APIs: 96 public, 140 partner, the rest internal and administrative. Public and partner APIs were required to pass schema validation at the gateway, which first ran in reporting mode and found 31 APIs whose specifications did not match their behaviour. Data access libraries in the service templates required the caller’s identity for every customer-owned object. The SMS verification endpoint gained limits per number and per account after a weekend in which bots triggered about 60,000 messages.

> [!WARNING]
>
> ### Common Pitfall
>
> Authorizing the endpoint but not the object. The gateway checks that the caller has a valid customer token for the “get order” endpoint, and the service returns whichever order identifier is requested. Every customer can read every order. Check ownership of each object in the service, and test it with several identities.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where API request validation is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In each service | Few APIs; complex validation tied to business rules | Precise; inconsistent coverage across services |
> | At the gateway against specifications | Many APIs with maintained specifications | Uniform protection and early rejection; depends on accurate specifications |
> | Both, with business rules in services | Public and partner APIs handling sensitive data | Defence in depth; validation logic in two places to keep aligned |

<a id="sec-browser-front-end-security"></a>

## 17.3 Browser and Front-End Security

Web front ends run in the customer’s browser, outside the organization’s control, alongside scripts from many sources. Mobile apps run on devices the organization does not manage. Front-end security architecture uses the browser’s and platform’s security features to keep clients from being turned against their users. <a href="#fig-17-3">Figure 17.3</a> shows front-end controls in the customer’s browser.



<a id="fig-17-3"></a>

![Front-end controls in the customer’s browser](../../assets/diagrams/rendered/ch17-front-end.png)

*Figure 17.3: Front-end controls in the customer’s browser*



<a id="sec_17_3_1"></a>

### 17.3.1 The Browser Security Model

**Definition.** The browser security model is the set of rules browsers enforce to isolate content from different origins, chiefly the same-origin policy and its controlled relaxations.

**Purpose.** Understanding it lets architects design front ends that rely on browser isolation instead of undermining it.

**What it includes.** The same-origin policy, which isolates scripts and data by scheme, host and port. Cross-origin resource sharing (CORS), which allows selected cross-origin requests. Site isolation and process separation in modern browsers. Frame controls through frame-ancestors directives. Cross-origin isolation headers. Domain and subdomain design, since cookies and some policies apply to sites rather than origins.

**Why it is needed.** Many front-end vulnerabilities come from weakening the model: permissive CORS that lets any site read API responses, or content from untrusted sources hosted on the same origin as the application.

Domain design is an architecture decision with security consequences. Hosting user-uploaded content, marketing pages and campaign microsites on separate domains from the shop and account pages keeps a compromise of one from reaching the others. The subdomain takeover risks of <a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a> show why abandoned subdomains of the main domain are dangerous.

<a id="sec_17_3_2"></a>

### 17.3.2 Content Security Policy and Script Controls

**Definition.** Content Security Policy (CSP) is a browser mechanism that restricts which scripts, styles, frames and connections a page may load or make.

**Purpose.** It limits the damage of cross-site scripting and unauthorized scripts by allowing only approved sources and code.

**What it includes.** Strict policies based on nonces or hashes rather than long lists of allowed domains. Directives for scripts, frames, connections and form targets. Report-only mode for introduction and monitoring. Reporting endpoints that collect violations. Trusted Types to prevent unsafe use of dangerous DOM functions. Subresource Integrity for static scripts loaded from other origins. Policies managed per page type, with the strictest on payment and account pages.

**Why it is needed.** Cross-site scripting and injected scripts remain among the most damaging front-end attacks, capable of stealing sessions and payment data. CSP is the strongest browser-side defence.

Allow-lists of domains are weaker than they look. A policy that allows a large content delivery network or analytics domain allows any script hosted there, including an attacker’s. Nonce-based policies with strict-dynamic, combined with a minimal set of trusted third parties, provide real protection. Introducing CSP in report-only mode first reveals what the page actually loads, which is often a surprise.

<a id="sec_17_3_3"></a>

### 17.3.3 Third-Party Scripts

**Definition.** Third-party scripts are code loaded into the organization’s pages from external providers, such as analytics, tag managers, advertising, chat, consent and personalization services.

**Purpose.** Controlling them keeps external code from capturing customer data or altering pages.

**What it includes.** An inventory of scripts per page with owner, purpose and justification. Approval before a script is added. Tag managers restricted in who can publish and which pages they can affect. Removal of non-essential scripts from sensitive pages such as checkout and account settings. Sandboxed iframes for third-party widgets where possible. Monitoring of script changes and new destinations. <span data-source="pci-dss-4-0-1">PCI DSS</span> requirements 6.4.3 and 11.6.1 for payment pages.

**Why it is needed.** Every third-party script runs with the full privileges of the page. Skimming attacks, which inject code into checkout pages to steal card data, typically arrive through compromised third-party scripts or tag managers.

Tag managers deserve special attention because they let marketing teams add scripts without a release. That flexibility is valuable on marketing pages and dangerous on payment pages. Removing the tag manager from payment pages, or restricting it to a reviewed container, closes a route that bypasses every change control the engineering teams apply. The worked example in this chapter shows the approach in detail.

<a id="sec_17_3_4"></a>

### 17.3.4 Sessions, Cookies and Token Storage

**Definition.** Session and token storage in the front end determines where browsers and apps keep the credentials that represent a signed-in user.

**Purpose.** It protects sessions against theft through scripts, cross-site requests and compromised devices.

**What it includes.** Cookies with Secure, HttpOnly and SameSite attributes, and the \_\_Host- prefix for host-bound cookies. Backend-for-frontend patterns that keep tokens on the server and give the browser only a session cookie (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Protection against cross-site request forgery through SameSite and tokens. Avoidance of tokens in browser local storage, where any script can read them. Session timeouts and re-authentication for sensitive actions. Device-bound sessions where supported.

**Why it is needed.** A stolen session gives an attacker the user’s access without needing a password or passkey. Script-accessible token storage turns any cross-site scripting flaw into account takeover.

The backend-for-frontend pattern is now the recommended architecture for browser applications handling sensitive data. It keeps access and refresh tokens out of the browser entirely, lets the server apply token binding and refresh logic, and reduces the front end’s attack surface to an HttpOnly cookie. Its cost is a server component per front end, which most commerce sites already have.

<a id="sec_17_3_5"></a>

### 17.3.5 Mobile App Security

**Definition.** Mobile app security architecture protects apps, their data and their communication on devices the organization does not control.

**Purpose.** It keeps mobile channels, which often carry most customer traffic, as secure as the web.

**What it includes.** Requirements from the OWASP <span data-source="owasp-masvs">Mobile Application Security Verification Standard</span> (MASVS). Secure storage using platform key stores. Use of system browsers for sign-in, with PKCE (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). Proof-of-possession tokens such as <span data-source="rfc-9449">DPoP</span>. App attestation services to distinguish genuine apps from scripts and modified clients. Certificate validation, with pinning only where its operational risk is accepted. No secrets embedded in app code. Protection of deep links.

**Why it is needed.** Mobile apps can be decompiled, modified and emulated. APIs designed on the assumption that only the genuine app calls them are exposed to anyone who extracts their details.

App attestation is a signal, not a guarantee. It raises the cost of automated abuse and modified clients, but attackers can bypass it on rooted devices. Treating it as one input to risk decisions at the API, alongside bot signals and account behaviour, uses it well; treating it as authentication does not.

<a id="sec_17_3_6"></a>

### 17.3.6 Reverse Engineering and Cloned Applications

**Definition.** Reverse engineering recovers the workings of a program from what is delivered to users; cloning copies its appearance or function under another name.

**Purpose.** The architect decides what is allowed to leave the server, because everything that leaves it can be read.

**What it includes.** A decision for each element, taken before the first release.

<a id="tbl-17-4"></a>



Table 17.4: What a mobile application can and cannot protect, and the decision for each

| Element | Can it be protected? | Decision |
|:---|:---|:---|
| Keys and passwords shared by all copies, internal addresses | No | Keep them on the server; a key created on each device belongs in its key store (<a href="#sec_17_3_5">Section 17.3.5</a>) |
| Price rules, fraud rules and models | Only on the server | Send the result, not the rule |
| Code in the app or browser | Only made harder to read | Assume that it is public |
| Requests to the API | No | Authorize each one on the server |
| Name, logo, texts and layout | Legally, not technically | Register the brand and monitor for copies |



The <span data-source="owasp-masvs">Mobile Application Security Verification Standard</span> groups the measures that raise the effort under resilience: checking the platform, detecting changes, and making static and dynamic analysis harder. They are an addition for applications with a real reason, such as payment or paid content. They do not replace the other controls.

**Why it is needed.** Teams hide a key in the app and call it obfuscation. Tools now explain decompiled code in plain language, so hiding buys less time each year. Whoever finds the key has the same rights as the app, on every device.

The layout and texts of a shop can be copied without any reverse engineering. No technical control prevents this. What limits the harm is that customers can recognize the genuine shop, and that copies disappear quickly. This means few official addresses, one publisher name in the app stores, sign-in that works only on the genuine address (<a href="ch08-customer-and-partner-identity.md#sec_8_5_3">Section 8.5.3</a>) and a prepared takedown process. The sign-in protects the account, not a customer who pays on the copy. The [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch16-incident-playbooks.md#sec-playbook-bec) describes that process.

**Example.** The reference retailer moved user-uploaded review images and campaign microsites to separate domains, introduced nonce-based CSP in report-only mode across the shop and then enforced it on checkout, account and payment pages. The backend-for-frontend for web checkout (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>) kept tokens off the browser. The mobile app adopted DPoP-bound tokens and app attestation, used as a risk signal by the API gateway. Third-party scripts were inventoried across 14 page types, and the tag manager was restricted to marketing pages.

> [!WARNING]
>
> ### Common Pitfall
>
> A content security policy with wildcards. A policy is deployed to satisfy an audit, but it allows inline scripts and broad domains such as an entire content delivery network, so it blocks almost nothing. Use nonces or hashes, keep third-party sources minimal, and start in report-only mode to learn what the page really needs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where browser applications keep tokens.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Tokens in browser storage | Low-sensitivity applications with no server component | Simple; any script can steal tokens |
> | Tokens in memory with refresh via secure cookie | Single-page applications without a dedicated backend | Reduced exposure; still reachable by injected scripts during the session |
> | Backend-for-frontend with HttpOnly session cookie | Applications handling personal, payment or account data | Tokens never reach the browser; requires a server component |

<a id="sec-event-messaging-security"></a>

## 17.4 Event and Messaging Security

Event-driven systems pass messages through brokers and webhooks rather than direct calls. The security questions are the same as for APIs — who sent this, may they send it, has it been altered, who can read it — but the answers are often neglected because no user is directly involved. <a href="#fig-17-4">Figure 17.4</a> shows securing events, topics and webhooks.



<a id="fig-17-4"></a>

![Securing events, topics and webhooks](../../assets/diagrams/rendered/ch17-event-security.png)

*Figure 17.4: Securing events, topics and webhooks*



<a id="sec_17_4_1"></a>

### 17.4.1 Broker Security Architecture

**Definition.** Broker security architecture protects message brokers and streaming platforms through authentication, authorization, encryption and isolation.

**Purpose.** It ensures that only authorized producers publish and only authorized consumers read each topic or queue.

**What it includes.** Workload identity or mutual TLS for every client (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Access control lists or policies per topic for publish and subscribe. Encryption in transit and at rest. Separate clusters or tenancy for sensitive domains such as payments. Administrative access through the privileged access path. Audit of configuration changes and access. Quotas per client.

**Why it is needed.** Brokers often start with open access inside the network, where any service can publish or read any topic. A compromise of one service then exposes every event stream.

Topic-level authorization should follow data ownership. The domain that owns order events decides who may publish them — usually only the order service — and who may consume them. Managing these grants as code, reviewed by the owning team, keeps the broker from becoming a shared database that anyone can read.

<a id="sec_17_4_2"></a>

### 17.4.2 Message Integrity and Authenticity

**Definition.** Message integrity and authenticity controls let consumers verify who produced a message and that it has not been altered.

**Purpose.** They prevent forged or tampered events from triggering business actions.

**What it includes.** Broker-level authentication of producers as a baseline. Message signing for events that cross trust boundaries or trigger high-value actions, such as payments, refunds and price changes. Standard envelopes, such as CloudEvents, carrying producer identity and metadata. Schema validation against a registry. Sequence numbers or timestamps for ordering and replay detection.

**Why it is needed.** A consumer that acts on any well-formed message can be manipulated by anyone who can publish to its topic, including a compromised neighbour service.

Signing every message is often unnecessary. Inside a well-controlled broker with strict publish permissions, broker authentication is adequate for most events. Signing earns its cost for events that leave the broker’s trust boundary, pass through intermediaries, or authorize money movement, where a consumer should be able to prove who requested an action.

<a id="sec_17_4_3"></a>

### 17.4.3 Payload Confidentiality and Minimization

**Definition.** Payload confidentiality and minimization limit the sensitive data carried in events and protect what must be carried.

**Purpose.** They keep event streams, which are copied and retained widely, from spreading sensitive data.

**What it includes.** Event designs that carry identifiers and references rather than full personal data. Field-level encryption for sensitive fields that must travel. Classification of event schemas (<a href="ch14-data-security-architecture.md#sec-data-security-architecture">Chapter 14</a>). Retention policies per topic aligned with the data. Crypto-shredding for streams that must honour deletion (<a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">Chapter 16</a>). Control of replay and export tools.

**Why it is needed.** Events are consumed by many services, replicated to analytics platforms and retained for replay. Personal data in events spreads to every consumer and every copy.

The “thin event” pattern is the simplest protection: an event says that order 12345 changed, and consumers that need details call the order API, where authorization applies. Fat events that carry full customer details are convenient but turn every consumer into a holder of personal data. The choice should be made per event type with the data owner.

<a id="sec_17_4_4"></a>

### 17.4.4 Webhooks

**Definition.** Webhooks are HTTP callbacks by which one system notifies another of events, commonly used between the organization and its payment providers, carriers, marketplaces and SaaS services.

**Purpose.** Securing them ensures that incoming notifications are genuine and that outgoing ones cannot be abused.

**What it includes.** For incoming webhooks: signature verification with shared secrets or keys, timestamp checks against replay, source verification where providers publish addresses, idempotent processing and confirmation through the provider’s API for high-value events. For outgoing webhooks: validation of destination URLs to prevent server-side request forgery, egress through controlled paths (<a href="ch11-network-security-architecture.md#sec-network-security-architecture">Chapter 11</a>), signing of payloads and retry limits.

**Why it is needed.** An unauthenticated webhook endpoint lets anyone forge a “payment succeeded” notification. An outgoing webhook feature that accepts any URL can be used to probe internal networks.

High-value webhooks should be confirmed, not trusted. When a payment provider notifies that a payment succeeded, the order service can verify the signature and also query the provider’s API for the payment’s status before releasing goods. That extra call defeats forged notifications even if a webhook secret leaks.

<a id="sec_17_4_5"></a>

### 17.4.5 Consumer Robustness

**Definition.** Consumer robustness is the ability of event consumers to handle malformed, malicious, duplicated or out-of-order messages safely.

**Purpose.** It prevents bad messages from crashing consumers, corrupting data or triggering duplicate actions.

**What it includes.** Schema validation on consumption. Size limits. Dead-letter queues for messages that cannot be processed, with monitoring. Idempotency keys so that duplicates do not repeat actions. Handling of out-of-order delivery. Safe deserialization that does not instantiate arbitrary types. Alerting on unusual volumes or sources.

**Why it is needed.** A single malformed message can block a partition, and a replayed refund event can pay twice. Robust consumers turn these from incidents into logged anomalies.

Idempotency is a security property as well as a reliability property. Replay of legitimate messages, whether by an attacker or by a misconfigured tool, is harmless when every action is keyed and processed once. Payment, refund and stock adjustment consumers should treat idempotency as mandatory.

**Example.** The reference retailer’s event platform enforced workload identity for all clients and topic-level grants owned by domains; a review removed 230 broad consumer grants. Order and customer events moved to a thin-event design, with personal data fetched through APIs. Payment provider webhooks were verified by signature and timestamp, and the order service confirmed each payment status through the provider’s API before releasing orders. Refund and stock consumers used idempotency keys.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting webhooks because they arrive at a secret URL. The endpoint is not advertised, so nobody verifies signatures, until the URL appears in a log, a browser history or a repository and anyone can post a forged notification. Verify signatures and timestamps, and confirm high-value events through the sender’s API.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much data an event carries.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Thin events with references | Personal or sensitive data; many consumers | Data stays behind authorized APIs; more calls and coupling to the source |
> | Fat events with full state | Non-sensitive data; consumers need full state for performance | Simple consumption; data copied to every consumer |
> | Fat events with encrypted sensitive fields | Sensitive fields needed by a few consumers | Selective access; key management for consumers and rotation |

<a id="sec-business-logic-abuse"></a>

## 17.5 Business Logic Abuse

The most costly attacks on a retailer often exploit no technical vulnerability. They use legitimate functions — promotions, refunds, gift cards, stock reservations, account sign-up — in ways the business did not intend, at a scale only automation allows. <a href="#fig-17-5">Figure 17.5</a> shows defences against business logic abuse.



<a id="fig-17-5"></a>

![Defences against business logic abuse](../../assets/diagrams/rendered/ch17-logic-abuse.png)

*Figure 17.5: Defences against business logic abuse*



<a id="sec_17_5_1"></a>

### 17.5.1 Business Logic Threats

**Definition.** Business logic threats are misuses of an application’s intended functions to gain value or cause harm, without exploiting a technical flaw.

**Purpose.** Recognizing them brings fraud and abuse into security architecture rather than leaving them to finance after losses occur.

**What it includes.** Promotion and coupon abuse, such as stacking discounts or generating codes. Refund abuse, such as refunding to different payment methods or returning goods never bought. Gift card fraud, including balance checking by brute force. Scalping of limited stock by bots. Fake account creation for sign-up incentives. Loyalty point theft and transfer. Price manipulation through client-side values. Reservation of stock without purchase. Abuse of click-and-collect and delivery processes.

**Why it is needed.** Scanners and firewalls do not detect business logic abuse because every request is valid. Losses appear in margins, stock and customer complaints.

The <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span> recognizes this as unrestricted access to sensitive business flows. Its defence is architectural: identifying which flows are sensitive, what normal use looks like, and which limits and signals separate customers from abusers.

<a id="sec_17_5_2"></a>

### 17.5.2 Abuse Case Modelling

**Definition.** Abuse case modelling identifies how actors could misuse business functions, alongside the use cases that describe intended behaviour.

**Purpose.** It surfaces business logic threats during design, when limits and checks are cheap to add.

**What it includes.** Abuse cases written for sensitive flows, such as “a bot buys all units of a limited product” or “a customer applies a single-use code many times through parallel requests”. Participation of business, fraud and product teams, who know how abuse happens. Inclusion in threat modelling (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>). Controls and tests derived from each abuse case. Review of abuse cases after incidents.

**Why it is needed.** Developers build what use cases describe. Without abuse cases, nobody asks what happens when a function is used a thousand times or in parallel.

Race conditions are a recurring abuse case. A single-use voucher checked and then marked as used in two steps can be redeemed many times by parallel requests. Atomic operations, database constraints and idempotency keys prevent this, but only if someone has thought to ask the question.

<a id="sec_17_5_3"></a>

### 17.5.3 Bot Management

**Definition.** Bot management distinguishes automated traffic from human traffic and applies policies to each, allowing good bots, challenging suspicious ones and blocking abusive ones.

**Purpose.** It protects sensitive flows such as sign-in, sign-up, checkout and limited releases from automation at scale.

**What it includes.** Signals from the edge: client fingerprints, behaviour, reputation and challenge results. Policies per flow, such as stricter controls for limited product releases. Allowed lists for legitimate automation, such as search engines and partner integrations. Integration with account protection (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>). Queueing and lottery mechanisms for high-demand releases. Monitoring of bot share by flow.

**Why it is needed.** Bots dominate traffic on high-value flows during sales events. Without management, they take stock, accounts and capacity from genuine customers.

Bot management is an arms race, so architecture should avoid relying on one signal. Combining edge signals, app attestation (<a href="#sec_17_3_5">17.3.5</a>), account history and purchase limits makes abuse more expensive. For limited releases, changing the business mechanism — a queue or a draw instead of first come, first served — often reduces the bot advantage more than any detection.

<a id="sec_17_5_4"></a>

### 17.5.4 Limits and Invariants

**Definition.** Business limits and invariants are rules enforced by the application that bound what any actor can do and what must always remain true.

**Purpose.** They cap the impact of abuse, compromised accounts and errors, whatever their source.

**What it includes.** Limits per customer, card, address and device, such as units per order for limited products or refunds per period. Invariants such as “refund total never exceeds payment total” and “price is always taken from the pricing service, never from the client”. Server-side recalculation of totals. Atomic redemption of single-use codes. Velocity checks. Human approval above thresholds, such as refunds over a value (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Alerts when invariants are violated.

**Why it is needed.** Limits turn unbounded abuse into bounded loss. Invariants catch both attacks and bugs.

Invariants should be enforced where the data lives. A refund service that checks the original payment before every refund, in the same transaction, cannot be tricked by a client or a compromised caller into refunding more than was paid. Writing such invariants down during design, and testing them, is one of the most effective security activities for commerce systems.

<a id="sec_17_5_5"></a>

### 17.5.5 Fraud Signals and Feedback Loops

**Definition.** Fraud signals are observations that indicate abuse, and feedback loops route confirmed cases back into controls, models and designs.

**Purpose.** They let the organization learn from abuse and adjust controls continuously.

**What it includes.** Signals from orders, payments, returns, accounts and devices. Fraud scoring at checkout and refund. Chargebacks and confirmed fraud cases fed back to scoring models and rules. Shared signals between security, fraud and customer service teams. Metrics such as fraud loss rate, false positive rate and customer friction. Review of business designs when abuse patterns persist.

**Why it is needed.** Abuse evolves. Controls that are not adjusted with confirmed cases fall behind within months.

Security, fraud and customer service teams often hold different pieces of the picture. Security sees credential stuffing; fraud sees chargebacks; customer service sees complaints about missing points. A shared view of signals and cases, and joint ownership of sensitive flows, catches campaigns that each team would miss alone.

**Example.** The reference retailer added abuse cases to threat models for checkout, refunds, promotions, gift cards and loyalty. A review of promotions found that single-use codes could be redeemed in parallel; redemption was made atomic. Gift card balance checks were limited per device and account after a brute-force campaign. Limited product releases moved to a queue with purchase limits per customer and card. Refunds above 250 euros required a second approval, and the refund service enforced the invariant that refunds never exceed the original payment.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting values from the client. The basket total, discount or price is sent from the browser or app and accepted by the server, and attackers change it. Recalculate every price, discount and total on the server from authoritative services, and treat client values as display only.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to protect a high-demand product release.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | First come, first served with bot detection | Moderate demand; strong bot management | Familiar experience; bots still gain an advantage |
> | Virtual queue with purchase limits | High demand and known release time | Fairer access and capacity control; customers wait |
> | Lottery or draw with verified accounts | Very high demand, limited stock and strong bot pressure | Removes speed advantage; slower and less spontaneous for customers |

<a id="sec-appsec-worked-example"></a>

## 17.6 Worked Example — Controlling Payment-Page Scripts

**Context and constraints.** The card-skimming script found on a marketing page in the trigger year (<a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>) made the payment page a priority. <span data-source="pci-dss-4-0-1">PCI DSS</span> v4.0.1 requirement 6.4.3 required the retailer to inventory, authorize and assure the integrity of every script on its payment pages, and requirement 11.6.1 required a mechanism to detect unauthorized changes to those pages and their security headers at least weekly. Card details were entered in the payment provider’s hosted fields, embedded as iframes, but scripts on the surrounding page could still overlay or replace them. The checkout and payment pages loaded 47 scripts, including analytics, A/B testing, chat, consent management, the tag manager, device fingerprinting for fraud and the provider’s own scripts. Marketing could add scripts through the tag manager without a release. The change had to keep conversion stable during the peak season.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-17-5"></a>



Table 17.5: Options considered for controlling payment-page scripts

| Option | Description | Main drawback |
|:---|:---|:---|
| Redirect to the provider’s hosted payment page | Move card entry to a page fully operated by the payment provider | Loss of checkout experience and control; conversion risk |
| Monitoring only | Keep all scripts and add a commercial script-monitoring service | Detects changes but does not reduce the attack surface |
| Isolate and control the payment page | Separate payment page with minimal scripts, strict CSP, inventory, integrity checks and change detection | Requires checkout redesign and ongoing governance of scripts |



**Outcome.** The retailer chose to isolate and control the payment page. The payment step became a separate page type, served by the checkout backend-for-frontend, with no tag manager and only scripts needed for payment: the retailer’s checkout bundle, the provider’s hosted-fields and 3-D Secure scripts, fraud device fingerprinting and consent management, nine in total. A nonce-based CSP restricted scripts, frames and connections, ran in report-only mode for four weeks and was then enforced. First-party bundles used Subresource Integrity, and third-party scripts were pinned to reviewed versions where providers allowed it. A script inventory recorded each script’s owner, purpose and approval, and adding one required a change through the design authority. Change detection combined CSP violation reports with a synthetic browser that loaded the payment page every 15 minutes, compared scripts and headers with the approved baseline and alerted the security operations centre. <a href="#fig-17-6">Figure 17.6</a> shows the scripts allowed on the payment page.



<a id="fig-17-6"></a>

![The scripts allowed on the payment page](../../assets/diagrams/rendered/ch17-payment-page.png)

*Figure 17.6: The scripts allowed on the payment page*



**Costs and measures.** The work took about three months and cost about 180,000 euros, mostly in checkout changes and testing. Scripts on the payment page fell from 47 to 9. Conversion on the payment step did not change measurably. In its first six months, the same pattern applied to the other checkout pages detected two unauthorized script changes made through the marketing tag manager, both blocked before reaching production (<a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a>), and the next PCI DSS assessment found requirements 6.4.3 and 11.6.1 in place with automated evidence.

**Failure scenario.** Two weeks after enforcement, customers of one card issuer could not complete 3-D Secure challenges, because the issuer’s challenge page was loaded in a frame from a domain that the CSP’s frame directive did not allow. About 1.5% of card payments failed for two hours on a weekday evening before CSP reports were correlated with payment failures and the policy was adjusted. The team switched frame sources to the provider’s documented 3-D Secure configuration, added synthetic tests for challenge flows with test cards from several issuers, and required report-only periods for any new or tightened directive.

> [!NOTE]
>
> ### Review Checklist — Application and API Security Architecture
>
> - □ Applications meet an <span data-source="owasp-2025-application-security-verification">ASVS</span> level chosen by tier, mostly through shared components and service templates.
> - □ Every API is inventoried with owner, exposure class and data sensitivity, and old versions are retired.
> - □ Object- and function-level authorization is enforced in services and tested with several identities.
> - □ Payment and account pages run a minimal, inventoried set of scripts under a strict, nonce-based CSP with change detection.
> - □ Browser applications handling sensitive data keep tokens on the server through a backend-for-frontend.
> - □ Brokers enforce topic-level grants, webhooks are verified and confirmed, and consumers are idempotent.
> - □ Sensitive business flows have abuse cases, server-side limits and invariants, and shared fraud signals.
> - □ Each service has a known, supported runtime and framework, and can be shielded or taken offline within hours.
> - □ No secret shared by all copies is shipped in an app or front end, and copies of the brand are monitored.

*Developed as a case:* [Card data environment and payment page scripts](https://cesarcastrocuba.github.io/docforge-security-architecture/site/payment-page-cde/index.html).

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- An application security reference architecture says which requirements apply and which shared components provide security functions, so teams do not rebuild them.
- APIs expose business functions directly and are the main target of automated attacks, so each API is inventoried, authenticated, authorized and validated.
- Browser and mobile front ends run outside the organization’s control, beside third-party scripts, so token storage and script control are architectural decisions.
- Event-driven systems raise the same questions as APIs about sender, permission, integrity and readers, through brokers and webhooks.
- The most costly attacks on a retailer often exploit legitimate functions such as promotions, refunds and stock reservations rather than technical flaws.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  When should application security requirements be met by shared components and templates rather than by each team (<a href="#sec-appsec-reference-architecture">Section 17.1</a>)?
2.  Where should API request validation be enforced, and when is it worth doing both at the gateway and in services (<a href="#sec-api-security-architecture">Section 17.2</a>)?
3.  Why is a backend-for-frontend with an HttpOnly session cookie safer than tokens in browser storage (<a href="#sec-browser-front-end-security">Section 17.3</a>)?
4.  How much data should an event carry, and when are encrypted sensitive fields needed (<a href="#sec-event-messaging-security">Section 17.4</a>)?
5.  In controlling payment-page scripts, why did some 3-D Secure challenges fail after enforcement, and what changes made later policy changes safer (<a href="#sec-appsec-worked-example">Section 17.6</a>)?

<a id="sec_17_8"></a>

## 17.8 Further Reading

<!-- library:further-reading ch17 -->

- Madden, N. *API Security in Action*. Manning, 2020.
- Ball, C. *Hacking APIs: Breaking Web Application Programming Interfaces*. No Starch Press, 2022.
- Zalewski, M. *The Tangled Web: A Guide to Securing Modern Web Applications*. No Starch Press,
  2011. 
- OWASP Foundation. *OWASP Top 10:2025*. OWASP, 2025.
- OWASP Foundation. *OWASP API Security Top 10 2023*. OWASP, 2023.
- OWASP. *Application Security Verification Standard*, version 5.0. 2025.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- React Team. “Critical Security Vulnerability in React Server Components”. React Blog, 3 December
  2025. 
- PHP Group. “Security Advisory: Critical Remote Code Execution Vulnerabilities, Update Now”. php.net, 21 October 2026.
- Walker, James. “PHP2Shell disclosure unravels after leaks forced early patch drop”. TechTarget, 22 October 2026.
- OWASP Foundation. *Mobile Application Security Verification Standard (MASVS)*, MASVS-RESILIENCE. OWASP, current version.

<!-- /library -->

---

← [16. Privacy Engineering Architecture](ch16-privacy-engineering-architecture.md) · [Contents](../../README.md) · [18. Operational Technology, Stores and IoT](ch18-ot-stores-and-iot.md) →
