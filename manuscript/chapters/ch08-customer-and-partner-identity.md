← [7. Authorization and Access Governance](ch07-authorization-and-access-governance.md) · [Contents](../../README.md) · [9. Workload and Machine Identity](ch09-workload-and-machine-identity.md) →

<a id="sec-customer-partner-identity"></a>

# 8. Customer and Partner Identity

Customers and partners are the largest and least controllable identity populations an organization serves. Customers register themselves, use their own devices, reuse passwords from other sites and leave when sign-in is annoying. Partners bring their own users, systems and security practices. Both populations are prime targets: attackers take over customer accounts to steal loyalty points, stored payment methods and personal data, and they abuse partner access to reach the systems behind it. Customer and partner identity architecture must therefore balance security with conversion and convenience, and privacy with personalization, at a scale and variety that workforce identity never meets. This chapter covers customer identity architecture, defences against account takeover and bots, consent and preference management, partner and marketplace access, and proofing, recovery and passkeys for customers. The *Enterprise Architecture Handbook* introduces customer identity as an enterprise capability in [Section 15.4.4](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec_15_4_4); this chapter applies the identity architecture of <a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a> and the authorization models of <a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a> to these external populations.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Customers have separate accounts for the web shop, the app and the loyalty programme.
> - Credential stuffing or fake account creation is a recurring problem.
> - Marketing, legal and security disagree about consent, and the records do not match.
> - Partners and suppliers access portals with shared or unmanaged accounts.
> - Account recovery is the most common way customer accounts are taken over.

> [!TIP]
>
> ### Key Takeaway
>
> Give each customer one identity across channels with a dedicated customer identity platform, defend sign-in and registration against automation with layered, risk-based controls, treat consent as versioned data with its own service, govern partners as organizations with delegated administration, and move customers to passkeys while designing recovery as carefully as sign-in.

<a id="sec-customer-identity-architecture"></a>

## 8.1 Customer Identity Architecture

Customer identity and access management (CIAM) provides registration, authentication, profile, consent and session management for customers across every channel. It shares protocols with workforce identity but differs in scale, user experience, privacy obligations and threat profile, and it usually deserves its own platform. <a href="#fig-8-1">Figure 8.1</a> shows customer identity architecture.



<a id="fig-8-1"></a>

![Customer identity architecture](../../assets/diagrams/rendered/ch08-ciam-architecture.png)

*Figure 8.1: Customer identity architecture*



<a id="sec_8_1_1"></a>

### 8.1.1 How Customer Identity Differs from Workforce Identity

**Definition.** Customer identity serves self-registered, anonymous-until-known individuals who own their devices and choose whether to engage, while workforce identity serves known people under contract on managed devices.

**Purpose.** Recognizing the differences prevents workforce designs from being forced onto customers.

**What it includes.** Scale: millions of accounts and sharp peaks during sales events. Self-service: registration, profile changes and recovery without staff. Unmanaged devices and networks. Privacy: customers are data subjects with rights, and consent governs much of what can be done with their data. User experience as a business metric: every extra step reduces conversion. Threats: automated credential stuffing, fake accounts, fraud and abuse of promotions. No human resources system: the customer is the source of truth for most attributes.

**Why it is needed.** Organizations that extend their workforce provider to customers often meet licensing, scalability and user experience problems; those that let each channel build its own customer login end up with fragmented identities and inconsistent protection.

Separation of the platforms does not mean separation of the architecture. Customer and workforce identity should share standards — OpenID Connect, token profiles, validation libraries, signals for the policy decision service — while running on platforms tuned for their populations. Shared standards let applications that serve both populations, such as a store application used by staff on behalf of customers, handle each correctly.

<a id="sec_8_1_2"></a>

### 8.1.2 One Identity Across Channels

**Definition.** A single customer identity is one account, with one stable identifier, recognized in every channel where the customer interacts: web, mobile application, store, contact centre and partner services.

**Purpose.** It supports the omnichannel experience and gives security one place to protect each customer.

**What it includes.** A customer identity platform that issues tokens to all customer-facing applications. A stable customer identifier linked to the customer master data registry. Channel-specific authentication, such as passkeys in the app, a loyalty card and one-time code at the till, or knowledge-based verification in the contact centre, all mapping to the same identity. Single sign-on between the organization’s own customer applications. Linking of guest checkouts to accounts on request.

**Why it is needed.** Separate accounts per channel frustrate customers, fragment data and multiply attack surface: every separate login is a separate target for credential stuffing and a separate recovery process to abuse.

Channels differ in assurance. A store till that identifies a customer by loyalty card number is fine for awarding points but not for redeeming a large balance; a contact centre agent who verifies a customer by date of birth is fine for an order status question but not for changing the delivery address. The identity is single; the assurance per action must be set channel by channel.

<a id="sec_8_1_3"></a>

### 8.1.3 Registration and Progressive Profiling

**Definition.** Registration creates a customer account; progressive profiling collects further attributes gradually as the relationship develops, rather than all at once.

**Purpose.** It reduces friction at sign-up and limits data collection to what is needed when it is needed.

**What it includes.** Minimal registration, often only an email address or phone number and an authenticator. Verification of contact details before they are used for recovery or sensitive notifications. Collection of further data, such as address or date of birth, at the moment a feature needs it, with a stated purpose. Social and federated sign-in options with clear account linking rules. Protections against fake account creation, discussed in <a href="#sec-account-takeover">Section 8.2</a>.

**Why it is needed.** Long registration forms lose customers and collect data the organization then has to protect. Data minimization under data protection law and conversion goals point the same way: collect less, later and for a purpose.

Verification status must travel with each attribute. An email address entered at registration and never confirmed is not a recovery channel; using it as one invites account takeover by anyone who registers with someone else’s address. The customer profile should record whether, when and how each contact attribute was verified.

<a id="sec_8_1_4"></a>

### 8.1.4 Customer Sessions and Tokens

**Definition.** Customer sessions and tokens maintain a customer’s authenticated state across visits, devices and applications.

**Purpose.** They balance convenience, through long sessions, with protection of sensitive actions.

**What it includes.** Long-lived sessions on trusted devices for low-risk browsing and basket management. Step-up authentication for sensitive actions such as changing the delivery address, adding a payment method, redeeming loyalty points or viewing saved personal data. Refresh token rotation and sender-constrained tokens for mobile applications (<a href="ch06-identity-architecture.md#sec-identity-architecture">Chapter 6</a>). The back end for front end pattern for web checkout. Session listing and remote sign-out for customers. Revocation on password change, recovery or detected compromise.

**Why it is needed.** Customers expect to stay signed in, and forcing frequent sign-in costs sales. Long sessions are acceptable only if sensitive actions require fresh, stronger authentication.

Letting customers see and end their sessions is a cheap control with real value. A customer who notices an unknown device in the session list can end it and report the compromise; a customer who cannot see it learns of the takeover when their points disappear.

<a id="sec_8_1_5"></a>

### 8.1.5 Scale, Availability and Platform Choice

**Definition.** Scale and availability design ensures that the customer identity platform performs under peak load and remains available when the business needs it most.

**Purpose.** It prevents identity from becoming the bottleneck of sales events.

**What it includes.** Capacity planning for peaks, such as seasonal sales, product launches and marketing campaigns, including the extra load from bots. Regional deployment and failover. Graceful degradation, such as allowing browsing and guest checkout when sign-in is impaired. Platform options: building on open-source identity servers, using a commercial CIAM service, or extending a workforce provider, each with trade-offs in control, cost and features. Exit planning, since customer credentials and identifiers are hard to migrate.

**Why it is needed.** Customer identity outages translate directly into lost revenue, and the peaks that matter most are also when attackers are most active. Platforms chosen without load testing at peak plus attack traffic often fail on the busiest day.

Exit planning deserves early attention. Passwords stored as hashes in a provider’s format, passkeys bound to a provider’s domain and identifiers embedded in applications can lock an organization in for years. Owning the customer identifier, using a domain the organization controls for passkeys and confirming that hashes can be exported in a usable format keep options open.

**Example.** The reference retailer moved customers from separate web, app and loyalty accounts to one customer identity on a dedicated CIAM platform, linked to the customer registry. Registration required only an email address and a passkey or password; address and date of birth were collected when a customer first ordered for delivery or joined age-restricted promotions. The platform was load-tested at three times the previous peak, including simulated credential stuffing, before the first seasonal sale.

> [!WARNING]
>
> ### Common Pitfall
>
> Unverified contact details used for recovery. An email address typed at registration and never confirmed becomes the recovery channel, so anyone who registers with a victim’s address can later take the account. Record verification status per attribute and use only verified channels for recovery and alerts.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the platform for customer identity.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Commercial CIAM service | Fast time to market; standard journeys | Features and scale included; lock-in and cost per user |
> | Open-source identity server operated in-house | Strong engineering team; unusual requirements | Full control; the organization owns scaling, security and upgrades |
> | Extend the workforce provider | Small customer base; few journeys | One platform; licensing, scale and user experience limits |

<a id="sec-account-takeover"></a>

## 8.2 Account Takeover and Bot Defence

Account takeover is the dominant threat to customer identity. It is driven by automation: billions of leaked credentials, bot frameworks that mimic browsers and services that solve challenges for a fee. Defence requires layers that raise the cost of automation at every stage while keeping legitimate customers moving. <a href="#fig-8-2">Figure 8.2</a> shows layered defence against account takeover.



<a id="fig-8-2"></a>

![Layered defence against account takeover](../../assets/diagrams/rendered/ch08-ato-defence.png)

*Figure 8.2: Layered defence against account takeover*



<a id="sec_8_2_1"></a>

### 8.2.1 The Account Takeover Kill Chain

**Definition.** The account takeover kill chain describes the stages through which attackers obtain, test, use and monetize customer credentials.

**Purpose.** It shows where controls can interrupt the attack.

**What it includes.** Acquisition of credentials from breaches of other sites, phishing and malware. Testing through credential stuffing, often distributed across residential proxies to evade rate limits. Access and persistence, such as adding the attacker’s email, phone or passkey to the account. Monetization: redeeming loyalty points, ordering with stored payment methods to new addresses, reselling accounts or harvesting personal data. The <span data-source="owasp-automated-threats">OWASP Automated Threats to Web Applications</span> handbook, which catalogues 21 automated threats, including credential stuffing, credential cracking, fake account creation, scraping, scalping and cashing out.

**Why it is needed.** Controls focused only on sign-in miss persistence and monetization, where detection is often easier because the attacker must change something. A kill-chain view places controls at each stage.

Monetization is where business context helps most. A new delivery address, a large points redemption and a change of email within minutes of a sign-in from a new device form a pattern that no single control sees, but that the fraud and identity teams together can recognize and interrupt.

<a id="sec_8_2_2"></a>

### 8.2.2 Credential Stuffing Defences

**Definition.** Credential stuffing defences detect and block automated attempts to sign in with credentials leaked from other services.

**Purpose.** They prevent large-scale account takeover from password reuse.

**What it includes.** Bot detection using device and browser signals, behavioural analysis and network reputation. Rate limiting by account, device and network, aware of distributed attacks. Breached password screening at registration, password change and sign-in, against known leaked passwords. Challenges for suspicious attempts, proportionate to risk. Responses that do not reveal whether an account exists. Monitoring of sign-in success ratios, which fall sharply during stuffing attacks.

**Why it is needed.** Customers reuse passwords, and attackers have the lists. Without layered defences, any organization with a password sign-in will see account takeover at a rate proportional to its attractiveness.

The most durable defence is to remove the password. Customers who use passkeys cannot be stuffed. Until most customers have moved, the stuffing defences remain necessary, and their cost — bot detection services, challenge friction, support calls — is part of the business case for passwordless customer authentication in <a href="#sec-customer-proofing-recovery">Section 8.5</a>.

<a id="sec_8_2_3"></a>

### 8.2.3 Bot Management Beyond Sign-In

**Definition.** Bot management distinguishes automated traffic from human traffic across the whole customer journey and applies policies to each kind.

**Purpose.** It protects registration, checkout, inventory, promotions and content from abuse.

**What it includes.** Classification of traffic as human, known good bot, such as search engine crawlers, or malicious bot. Protection of fake account creation, promotion abuse, gift card cracking, scalping of limited products, inventory denial through basket hoarding and price scraping. Signals from the client, the network and behaviour. Responses: allow, monitor, challenge, slow down, serve alternative content or block. Placement at the edge, at the gateway and in the application.

Automated abuse in retail goes well beyond sign-in, and each form targets something different, as the table shows.

<a id="tbl-8-1"></a>



Table 8.1: Automated abuse in retail beyond sign-in, with typical responses

| Abuse | Target | Typical responses |
|:---|:---|:---|
| Fake account creation | Sign-up incentives and promotions | Challenge, slow down, block |
| Promotion abuse | Discount and loyalty budgets | Monitor and limit per device or account |
| Gift card cracking | Stored balances | Rate limits, challenge, block |
| AI crawlers and assistants fetching pages | Content, catalogue and capacity | Decide what is licensed; robots rules, signed agent requests where offered, rate limits |
| Scalping of limited products | Fair access to scarce items | Challenge at checkout, purchase limits |
| Inventory denial by basket hoarding | Stock available to genuine customers | Basket expiry, limits per session |
| Price scraping | Pricing data | Monitor, slow down or serve alternative content |



**Why it is needed.** In retail, a large share of traffic on sale days can be automated. Bots buy limited stock for resale, drain gift card balances and inflate infrastructure costs. Identity defences that stop at sign-in leave these abuses untouched.

Bot management decisions are business decisions. Whether to block price scrapers, how hard to challenge during a product launch and how much friction to accept at checkout involve marketing, commerce and legal as well as security. The architecture should make policies configurable and measurable so these owners can decide with data.

Customers’ own AI agents are a new kind of automated traffic. Browsers driven by assistants, and agents that compare prices, fill baskets or track orders on a customer’s behalf, look like bots to traditional defences, yet some act with the customer’s consent and are likely to grow as a channel. Blocking them all turns away customers; admitting them all invites the abuse that bot management exists to stop. The architecture should give such agents a sanctioned route, such as delegated access through the customer’s identity with narrow scopes and the consent recorded in the preference service, while keeping payment, changes of address and account recovery behind steps that the customer completes in person. Schemes that let agents identify themselves cryptographically to websites are emerging; until they mature, the decision rests on behaviour and on what the agent is allowed to do (<a href="#sec_8_2_6">Section 8.2.6</a>).

<a id="sec_8_2_4"></a>

### 8.2.4 Risk-Based Authentication for Customers

**Definition.** Risk-based authentication for customers evaluates signals about each sign-in and sensitive action and adjusts the required authentication accordingly.

**Purpose.** It concentrates friction on risky events and spares ordinary customers.

**What it includes.** Signals: device recognition, location and network, behavioural biometrics where lawful, time since last strong authentication, recent account changes and threat intelligence. Risk scores feeding policies: allow, step up, hold for review, or deny. Step-up methods ordered by assurance, preferring passkeys and app-based confirmation over SMS. Cooling periods for high-risk changes, such as delaying use of a new delivery address for high-value orders, as <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a> described. Feedback loops from fraud outcomes to tune models.

**Why it is needed.** A uniform policy is either too lax for risky events or too strict for normal ones. Risk-based policies let most customers sign in smoothly while challenging the few events that look like takeover.

Signals and models need privacy review. Device fingerprints and behavioural data are personal data under many laws and may require transparency and a lawful basis. Designing with data protection officers from the start avoids having to switch off controls after a complaint or investigation.

<a id="sec_8_2_5"></a>

### 8.2.5 Detection, Response and Customer Communication

**Definition.** Detection and response for customer identity identifies compromised accounts, contains the damage and restores control to the rightful customer.

**Purpose.** It limits losses when prevention fails and preserves customer trust.

**What it includes.** Detection rules for takeover patterns, such as sign-in from a new device followed by contact detail changes. Automated containment: session revocation, temporary locks on sensitive actions, reversal of recent changes. Notifications to customers of security-relevant events through verified channels. Recovery journeys for affected customers. Restitution policies for lost points or fraudulent orders. Reporting obligations where personal data has been exposed. Shared signals with partners where accounts are linked.

**Why it is needed.** Some takeovers will succeed. How quickly they are detected, how cleanly they are contained and how well customers are treated determine the business impact and the regulatory exposure.

Notifications are both a control and a risk. Alerts about new sign-ins and contact changes let customers spot takeover early, but attackers imitate them in phishing campaigns. Notifications should never contain links that ask customers to sign in, and they should point to the app or a typed address instead.

<a id="sec_8_2_6"></a>

### 8.2.6 Purchases by Customers’ Agents

**Definition.** A purchase by a customer’s agent is an order that software places with the customer’s authority, whether the customer is watching or not.

**Purpose.** It lets the shop accept genuine orders from agents and prove afterwards what the customer had allowed.

**What it includes.** Three questions kept apart, each with its own evidence. Narrow scopes for browsing, baskets and orders. Limits on value and frequency for each customer. Goods that agents may not buy, such as gift cards and scarce items. The same price, stock and return rules as for every other order, checked on the server. A record of the evidence with the order.

<a id="tbl-8-2"></a>



Table 8.2: What the evidence of a customer’s agent proves and does not prove

| Question | Evidence | What it does not prove |
|:---|:---|:---|
| Which agent sent the request? | A signature that matches a key published at the agent’s stated web address, with a short expiry | Who really operates the agent, that it is honest, that the request is authorized, or that it is not a replay |
| For which customer does it act? | A delegated token, issued after the customer has signed in | That the customer wants this order |
| What did the customer allow? | Confirmation of the exact basket, or a signed mandate with limits and an expiry date | That the agent chose well |



**Why it is needed.** The customer says that the order was a mistake, the operator says that the agent followed its instructions, and the shop has shipped the goods. Without evidence for the third question, the shop has little to show in a dispute, and usually bears the loss.

The standards are still young. An IETF working group is defining signatures for automated traffic, still a draft in October 2026. The draft says plainly that a valid signature does not show that a request is authorized. Open payment protocols for agents separate two cases: the customer confirms a finished basket, or signs in advance what the agent may buy while the customer is away. The second case needs tighter limits, because nobody looks at the basket.

The default remains that of <a href="#sec_8_2_3">Section 8.2.3</a>: the customer completes the payment in person. A mandate signed in advance is an exception for small amounts, known delivery addresses and named goods. A new address or account recovery is never covered by it. The confirmation must come from the customer through a page or device that the agent does not control. The shop checks the signature, limits, expiry and revocation, and accepts each mandate only as often as it allows. The rules for authenticating the payment, such as strong customer authentication in the European Union, still apply.

The [*Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-agent-interoperability) covers which orders the enterprise accepts and its remaining duties as seller.

**Example.** After the credential stuffing attack described in <a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a>, the reference retailer deployed bot detection at the edge, breached password screening, rate limiting aware of residential proxies and risk-based step-up for sensitive actions. Successful account takeovers fell by 87% in the following year, measured by confirmed fraud cases. Bot traffic on the main sale day was measured at 41% of sign-in attempts, nearly all blocked or challenged before reaching the identity platform.

> [!WARNING]
>
> ### Common Pitfall
>
> Defending sign-in only. Controls concentrate on the login page while attackers who get through add their own email and passkey and redeem points unnoticed. Place controls on persistence and monetization steps, with step-up, cooling periods and alerts to verified channels.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the response to a suspicious customer sign-in.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Block | High confidence of automation or fraud | Stops the attack; false positives lose customers |
> | Step up with a strong method | Moderate risk; customer has a strong method enrolled | Low friction for real customers; attackers stopped if the method is phishing-resistant |
> | Allow but restrict sensitive actions | Low to moderate risk; conversion matters | Smooth experience; relies on step-up at sensitive actions |

<a id="sec-consent-preferences"></a>

## 8.3 Consent and Preferences

Customer identity carries obligations about how personal data may be used. Consent, preferences and other lawful bases determine whether the organization may send a marketing email, personalize offers or share data with a partner. Treating consent as data with its own architecture is essential for both compliance and trust.

<a id="sec_8_3_1"></a>

### 8.3.1 Lawful Bases and Consent

**Definition.** Under the EU General Data Protection Regulation (<span data-source="eu-regulation-2016-679">GDPR</span>), processing of personal data requires a lawful basis, of which consent is one; valid consent is freely given, specific, informed and unambiguous, and must be as easy to withdraw as to give.

**Purpose.** Understanding lawful bases tells the architecture which processing depends on consent and which on other grounds.

**What it includes.** The six lawful bases of GDPR Article 6: consent, contract, legal obligation, vital interests, public task and legitimate interests. Conditions for consent in Article 7, including the ability to demonstrate it and the right to withdraw. Rules for children’s consent to information society services in Article 8. Consent requirements for cookies and similar technologies under the ePrivacy rules. Equivalent concepts in other jurisdictions’ privacy laws.

**Why it is needed.** Processing an order relies on contract; marketing emails often rely on consent; fraud prevention may rely on legitimate interests. An architecture that treats everything as consent, or nothing as consent, will either block legitimate processing or perform unlawful processing.

The architect does not decide lawful bases; legal and privacy functions do. The architect’s responsibility is to make those decisions enforceable: every processing purpose recorded with its basis, every consent-dependent flow checking consent before it runs, and every change in basis or consent propagated to the systems that act on it.

<a id="sec_8_3_2"></a>

### 8.3.2 Consent as Versioned Data

**Definition.** Consent as versioned data records each consent or preference decision as an immutable event with the customer, purpose, choice, time, channel and the version of the notice shown.

**Purpose.** It lets the organization demonstrate consent and reconstruct what each customer agreed to and when.

**What it includes.** Purposes defined centrally, such as email marketing, personalized offers or sharing with loyalty partners. Notice and terms versions, with the text stored. Events for grant, withdrawal and expiry. Current state derived from events. Evidence suitable for regulators and complaints. Links to the customer identity so that consent follows the customer across channels.

**Why it is needed.** Regulators and courts ask organizations to prove consent. A flag that says “marketing: yes” in a database cannot show when, how or to which text the customer agreed. Versioned events can.

Consent versions matter when notices change. If a new purpose is added to the privacy notice, earlier consents do not cover it; the system must know which customers agreed to which version and ask again where needed. Without versioning, organizations either over-ask, annoying customers, or under-ask, processing without valid consent.

<a id="sec_8_3_3"></a>

### 8.3.3 A Consent and Preference Service

**Definition.** A consent and preference service is a shared capability that captures, stores and serves consent and preference decisions to every system that needs them.

**Purpose.** It ensures that all channels and systems apply the same, current decisions.

**What it includes.** Capture through every channel: web, app, store, contact centre. An API for systems to query consent before processing, and events to notify them of changes. Preference management beyond consent, such as channel and frequency choices. Integration with marketing platforms, analytics, data products and partners. Self-service for customers to view and change their choices. Audit logs of queries and changes.

**Why it is needed.** When each channel stores its own consent, a customer who withdraws consent in the app still receives emails from the marketing platform. A shared service is the only reliable way to honour choices everywhere.

The service becomes a dependency of many processes and must be designed accordingly. Marketing sends, data pipelines and partner feeds should fail closed when they cannot confirm consent, rather than assume it. That makes the service’s availability a business concern and its design a resilience question.

<a id="sec_8_3_4"></a>

### 8.3.4 Data Subject Rights

**Definition.** Data subject rights are individuals’ rights over their personal data, such as access, rectification, erasure, restriction, portability and objection.

**Purpose.** Architecture determines whether these rights can be fulfilled completely and on time.

**What it includes.** Identity verification of requesters at an appropriate level, so that rights cannot be abused to obtain someone else’s data. Discovery of the customer’s data across systems, using the customer identifier and the data catalogue (Chapters <a href="ch14-data-security-architecture.md#sec-data-security-architecture">14</a> and <a href="ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture">16</a>). Workflows for each right, with deadlines; <span data-source="eu-regulation-2016-679">GDPR</span> requires a response within one month, extendable in some cases. Propagation of erasure and restriction to downstream systems, backups and partners as far as required. Evidence of fulfilment.

**Why it is needed.** Without a single identity and a data map, fulfilling a request means searching systems by hand, and some copies are always missed. Rights requests also become an attack vector when verification is weak.

Erasure interacts with security and legal retention. Fraud records, transaction logs and security events may need to be kept for legal or legitimate reasons even after an erasure request. The architecture should separate data that can be erased from data that must be retained, with the basis for retention recorded, so that requests are answered correctly rather than by deleting everything or nothing.

<a id="sec_8_3_5"></a>

### 8.3.5 Privacy by Design in Customer Journeys

**Definition.** Privacy by design builds data protection into customer journeys and systems from the start, as required by <span data-source="eu-regulation-2016-679">GDPR</span> Article 25.

**Purpose.** It reduces privacy risk and compliance cost by design rather than by remediation.

**What it includes.** Data minimization in registration and profiling. Purpose limitation enforced by the consent service and access policies. Pseudonymization for analytics and personalization where identity is not needed. Default settings that favour privacy, such as marketing off until the customer opts in. Privacy impact assessments for new journeys and data uses. Transparency through clear notices and dashboards.

**Why it is needed.** Retrofitting privacy into journeys and data pipelines is expensive and often incomplete. Designing it in costs less and builds trust that customers increasingly value.

Privacy and security reinforce each other. Data not collected cannot be breached; pseudonymized analytics data is less valuable to attackers; a single identity with clear consent makes it easier to detect misuse. Architects can often justify privacy measures on security grounds and the reverse.

**Example.** The reference retailer built a consent and preference service that recorded every decision as a versioned event and served 14 downstream systems through an API and change events. When the privacy notice added personalized offers based on store purchases, 2.3 million customers were asked again; about 58% agreed. Marketing sends checked consent at send time and failed closed during one service outage, delaying a campaign by three hours instead of emailing customers who had withdrawn.

> [!WARNING]
>
> ### Common Pitfall
>
> Consent stored per channel. The app, the website and the marketing platform each keep their own consent flags, so a withdrawal in one channel is ignored in others. Capture all consent in one versioned service and make every consent-dependent process query it or subscribe to its events.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how downstream systems learn about consent changes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Query the consent service at processing time | Low volumes; real-time processing | Always current; runtime dependency on the service |
> | Subscribe to consent change events | High volumes; batch or streaming pipelines | Scales; systems must handle events reliably |
> | Nightly synchronization | Legacy systems only | Simple; up to a day of processing against withdrawn consent |

<a id="sec-partner-access"></a>

## 8.4 Partner and Marketplace Access

Partners interact with the organization through portals, APIs and shared processes: suppliers manage product data and invoices, carriers update deliveries, loyalty partners award and redeem points and, in marketplace models, third-party sellers list and fulfil orders. Their access combines the scale of customer identity with the authority of workforce identity. <a href="#fig-8-3">Figure 8.3</a> shows partner and marketplace access through a gateway.



<a id="fig-8-3"></a>

![Partner and marketplace access through a gateway](../../assets/diagrams/rendered/ch08-partner-access.png)

*Figure 8.3: Partner and marketplace access through a gateway*



<a id="sec_8_4_1"></a>

### 8.4.1 Partners as Organizations

**Definition.** Partner identity treats each partner as an organization with its own users, entitlements and lifecycle, rather than as a collection of individual accounts.

**Purpose.** It lets the organization govern partner access at the level of the business relationship.

**What it includes.** An organization record linked to the contract and the third-party risk record (<a href="ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem">Chapter 19</a>). Organization-level entitlements reflecting what the contract allows. Users belonging to the organization, each with a named account. Organization status driving user access, so that suspending or ending a partner ends its users’ access. Organization attributes carried in tokens and enforced in policy.

**Why it is needed.** Treating partner users as independent accounts loses the link to the business relationship. When a contract ends, nobody knows which accounts belonged to that partner; when a partner is compromised, nobody can suspend all its users at once.

The organization record also simplifies risk decisions. A partner that has not completed its security assessment can be limited to low-risk functions; a partner with a recent breach can be put into a restricted state while it remediates. These decisions are made once, for the organization, and apply to all its users immediately.

<a id="sec_8_4_2"></a>

### 8.4.2 Partner Authentication Options

**Definition.** Partner authentication options are the ways partner users prove their identity: federation from the partner’s provider, accounts in the organization’s partner identity platform, or API credentials for system integration.

**Purpose.** They match authentication to the partner’s maturity and the access’s risk.

**What it includes.** Federation using OpenID Connect or SAML from partners with mature identity management, with assurance requirements written into the contract. Accounts in a partner identity platform for smaller partners, with phishing-resistant authentication required for sensitive functions. API clients for system-to-system integration, authenticated with private-key JWTs or mutual TLS and scoped tokens (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). Device-based authentication for partner staff using the organization’s devices, such as carrier handhelds.

**Why it is needed.** No single option fits all partners. Large suppliers expect federation; small suppliers cannot provide it; carriers may use devices issued by the organization. Offering a small set of supported options, with clear criteria, avoids improvisation.

Federation shifts lifecycle responsibility but not accountability. When a partner’s employee leaves and the partner fails to disable the account, the organization’s data is still exposed. Contracts should require timely deprovisioning, and monitoring should detect dormant or anomalous federated users.

<a id="sec_8_4_3"></a>

### 8.4.3 Delegated Partner Administration

**Definition.** Delegated partner administration lets designated administrators at each partner manage their own users and assign entitlements within limits the organization sets.

**Purpose.** It scales partner management without central administration of every user.

**What it includes.** Partner administrator roles with limited authority. Entitlement ceilings: partner administrators can assign only what the organization granted to the partner. Mandatory phishing-resistant authentication for partner administrators. Audit logs of administrator actions visible to the organization. Periodic attestation by partner administrators of their users. Escalation paths when partner administrators are unavailable.

**Why it is needed.** An organization with thousands of suppliers cannot create and remove every supplier user centrally. Delegation within ceilings gives partners control over their own staff while keeping the organization in control of what partners can do.

Partner administrators are high-value targets: compromising one gives an attacker the ability to create users with all the partner’s entitlements. Their accounts deserve the same protection as the organization’s own administrators, and their actions should be monitored for unusual patterns such as mass user creation.

<a id="sec_8_4_4"></a>

### 8.4.4 Tenant Isolation in Partner Portals

**Definition.** Tenant isolation ensures that each partner organization can see and act on only its own data in shared portals and APIs.

**Purpose.** It prevents one partner from accessing another’s commercially sensitive data.

**What it includes.** Organization identifiers in tokens and on every data record. Policies that check the organization attribute on every request, not only at sign-in. Object-level authorization in services (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>). Separate data partitions where the sensitivity justifies it. Tests that attempt cross-tenant access, including through search, export and reporting functions. Monitoring for anomalous access across organization boundaries.

**Why it is needed.** Suppliers’ sales data, prices and terms are commercially sensitive; exposing one supplier’s data to a competitor can breach contracts and competition rules. Cross-tenant flaws are common in portals because they often appear in secondary functions such as exports.

Search and reporting are the usual leaks. A portal that enforces isolation on its main pages may expose other tenants’ data through a search index built without organization filters or a report generated from a shared data warehouse. Isolation tests must cover every path to data, not just the primary user interface.

<a id="sec_8_4_5"></a>

### 8.4.5 Marketplace and Ecosystem Considerations

**Definition.** Marketplace and ecosystem identity covers platforms where many third parties sell, deliver or provide services to the organization’s customers through its channels.

**Purpose.** It extends partner identity to large, dynamic ecosystems with customer-facing impact.

**What it includes.** Seller or provider onboarding with identity and business verification, as required by platform regulations in some jurisdictions. Customer data sharing limited to what each party needs for fulfilment, with purpose controls. Separate trust levels for partners who see customer data and those who do not. Fraud controls against fake sellers and account takeover of seller accounts. Liability and incident responsibilities defined in terms and conditions.

**Why it is needed.** Ecosystems multiply both value and attack surface. A fake seller or a compromised carrier account can harm customers who trust the organization’s brand, regardless of who is technically responsible.

Customer data minimization is the strongest control in ecosystems. A carrier needs a delivery address and phone number for one delivery, not the customer’s order history; a seller needs shipping details, not the customer’s email address. Designing data flows so that each party sees only what fulfilment requires reduces both breach impact and privacy risk.

**Example.** The reference retailer managed about 1,800 supplier organizations, 22 carriers and 9 loyalty partners in a partner identity platform. Large suppliers federated from their own providers; others used partner accounts with passkeys required for price and invoice functions. Each partner had delegated administrators with entitlement ceilings. A cross-tenant test campaign found that the supplier sales report export ignored the organization filter for one report type; the defect was fixed before release.

> [!WARNING]
>
> ### Common Pitfall
>
> Isolation tested on the main screens only. Portals check the organization attribute on primary pages, while exports, search and reports query shared data without filters. Test every data path for cross-tenant access, and enforce the organization attribute in services, not only in the user interface.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how partner users are administered.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central administration by the organization | Few partners; high sensitivity | Full control; does not scale |
> | Delegated administration within ceilings | Many partners with their own staff | Scales; partner administrators must be strongly protected and monitored |
> | Federation with partner-managed lifecycle | Mature partners; contractual assurance | Least administration; depends on partner controls |

<a id="sec-customer-proofing-recovery"></a>

## 8.5 Proofing, Recovery and Passkeys

How sure the organization needs to be about who a customer is, how customers regain access when they lose it and how they authenticate day to day are tightly linked. Recovery is where most customer authentication schemes are weakest, and passkeys offer both stronger authentication and a chance to redesign recovery. <a href="#fig-8-4">Figure 8.4</a> shows passkey enrolment and layered recovery for customers.



<a id="fig-8-4"></a>

![Passkey enrolment and layered recovery for customers](../../assets/diagrams/rendered/ch08-passkey-recovery.png)

*Figure 8.4: Passkey enrolment and layered recovery for customers*



<a id="sec_8_5_1"></a>

### 8.5.1 Identity Proofing for Customers

**Definition.** Identity proofing establishes that a customer is a real, specific person, at an identity assurance level appropriate to the services they use.

**Purpose.** It matches the confidence in a customer’s identity to the risk of what they can do.

**What it includes.** Self-asserted identity, equivalent to IAL1 in <span data-source="nist-sp-800-63-4">NIST SP 800-63-4</span>, for most retail accounts. Higher proofing for specific services, such as age verification for restricted products, credit and financing, or high-value gift cards, using document checks, trusted digital identities or verification by regulated parties. Proofing at the moment it is needed rather than at registration. Retention of proofing evidence only as long as necessary. Use of national or regional digital identity wallets where available.

Proofing strength follows the service a customer asks for, not the account, as the table shows.

<a id="tbl-8-3"></a>



Table 8.3: Identity proofing levels by customer need

| Customer need | Proofing level | Typical method |
|:---|:---|:---|
| Ordinary shopping account | Self-asserted (IAL1) | Verified email or phone |
| Age-restricted products | Verified age | Document check or trusted digital identity |
| Credit and financing | Strong identity verification | Verification by a regulated party |
| High-value gift cards | Verified identity | Document check or digital identity wallet |



**Why it is needed.** Requiring strong proofing for all customers would destroy conversion; requiring none for high-risk services invites fraud and breaches legal duties such as age restrictions. Proofing per service keeps both in balance.

Proofing data is sensitive. Copies of identity documents and biometric checks are attractive to attackers and heavily regulated. Where possible, the organization should obtain a verification result from a trusted provider rather than storing the documents themselves.

<a id="sec_8_5_2"></a>

### 8.5.2 Account Recovery Design

**Definition.** Account recovery restores a customer’s access when they have lost their authenticator, forgotten their password or been locked out.

**Purpose.** It returns legitimate customers to their accounts without opening a path for attackers.

**What it includes.** Recovery through verified channels, such as a confirmed email or phone, with time-limited, single-use links or codes. Stronger recovery for accounts with high value, such as large loyalty balances or stored payment methods, using additional verification. Waiting periods and notifications for recovery that changes contact details or authenticators. Revocation of sessions and tokens after recovery. Contact centre recovery with scripts and tools that enforce the same rules. Monitoring of recovery volumes and patterns for abuse.

**Why it is needed.** Attackers who cannot break sign-in turn to recovery: SIM swapping to receive codes, compromised email accounts, social engineering of contact centres. Recovery that is weaker than sign-in defines the real strength of the account.

The contact centre is often the weakest recovery path. Agents measured on call duration and customer satisfaction are under pressure to help callers quickly. Tools that guide agents through verification, refuse to bypass it and log every override protect both customers and agents.

<a id="sec_8_5_3"></a>

### 8.5.3 Passkeys for Customers

**Definition.** Passkeys for customers are FIDO credentials, usually synced across the customer’s devices by their platform or credential manager, used to sign in without a password.

**Purpose.** They eliminate phishing and credential stuffing for customers who adopt them, with a smoother experience than passwords.

**What it includes.** Enrolment offered at registration, after a successful sign-in or at checkout. Synced passkeys as the default, since customers value recovery across devices. Support across platforms and browsers, including cross-device sign-in. A relying party identifier on a domain the organization controls long term. Fallback methods during transition. Metrics: enrolment rate, share of sign-ins using passkeys and conversion impact.

**Why it is needed.** Passkeys address the root cause of account takeover — reusable, phishable secrets — and many organizations have reported faster sign-in and fewer support calls after adoption.

The relying party identifier is a long-term commitment. Passkeys are bound to it; changing domains later breaks every passkey. Choosing an identifier that covers all the organization’s customer properties, and that will survive rebranding and platform changes, is an early architectural decision with lasting consequences.

<a id="sec_8_5_4"></a>

### 8.5.4 Transition and Coexistence

**Definition.** Transition and coexistence manage the period during which customers use both passwords and passkeys, and plan for passwords to become optional or disappear.

**Purpose.** It moves the customer base to stronger authentication without losing customers.

**What it includes.** Prompts to create a passkey at moments of high intent and low friction. Clear messaging about what passkeys are. Allowing customers to remove their password once a passkey is enrolled. Keeping stuffing defences while passwords remain. Avoiding weaker fallbacks for passkey users, so that an attacker cannot downgrade to a password or SMS code. Monitoring of drop-off in passkey journeys by platform and browser.

**Why it is needed.** Customers adopt passkeys gradually and some never will. A transition plan that prompts well, removes passwords for those ready and keeps protection for the rest achieves most of the security benefit without forcing anyone.

Downgrade paths can undo the benefit. If a customer with a passkey can still sign in with a password, an attacker who stuffs that password succeeds. Offering password removal, and treating accounts without a password as passkey-only in risk policies, ensures that the stronger method actually protects the account.

<a id="sec_8_5_5"></a>

### 8.5.5 Recovery for Passkey Users

**Definition.** Recovery for passkey users restores access when a customer has lost all devices holding their passkeys or cannot access their credential manager.

**Purpose.** It completes the passwordless design without reintroducing weak paths.

**What it includes.** Reliance first on the platform’s own recovery of synced passkeys. Multiple passkeys per account on different platforms where customers use several ecosystems. Recovery through a verified email or phone with additional checks and waiting periods for high-value accounts. Optional stronger recovery, such as identity verification through a trusted provider, for accounts with large balances. Re-enrolment of a new passkey and revocation of old credentials after recovery.

**Why it is needed.** If recovering a passkey account is as easy as resetting a password by email, the account is only as strong as the customer’s email account. Recovery design determines whether passkeys truly raise the bar.

Perfect recovery does not exist; the goal is recovery proportionate to account value. An account with no stored payment methods and few points can recover by verified email; an account with a large balance or stored cards deserves a waiting period, notifications and perhaps identity verification. Risk-based recovery applies the same logic as risk-based sign-in.

**Example.** The reference retailer offered passkeys at registration, after sign-in and after checkout, using a relying party identifier on its main brand domain. After a year, 34% of active customers had a passkey and 46% of sign-ins used one; account takeover among passkey users was close to zero. Customers with stored payment methods or balances above a threshold who recovered by email faced a 24-hour waiting period before redemptions or new payment methods, with notifications to all verified channels.

<a id="sec_8_5_6"></a>

### 8.5.6 Digital Identity Wallets

**Definition.** A digital identity wallet is an application in which a person holds credentials, such as proof of identity, age or a licence, and presents them to a relying party with their consent.

**Purpose.** It lets the organization verify a fact about a customer at high assurance without collecting a copy of the document.

**What it includes.** Under the revised eIDAS Regulation, (EU) 2024/1183, each Member State must make at least one European Digital Identity Wallet available by 24 December 2026. From the end of December 2027, private parties that must authenticate customers strongly by law or contract, and very large online platforms, must accept it; micro and small enterprises are exempt. Selective disclosure lets the customer prove “over 18” without revealing the date of birth. Credentials are signed by the issuer and checked by the relying party against trusted issuer lists. The relying party registers with the national authority and states what it will ask for. The architecture treats the wallet as one more proofing method behind the customer identity platform (Section 8.5.1), not as a separate sign-in system.

**Why it is needed.** Age checks and identity proofing today often mean photos of documents, stored for years, and a breach waiting to happen. A wallet presentation gives the same assurance and leaves nothing worth stealing. For a retailer outside the mandatory scope, acceptance is a choice. Customers will soon expect it wherever a document was asked for before.

**Example.** The reference retailer asks for proof of age for alcohol deliveries and identity checks for financing above 1,000 euros. It planned wallet acceptance for both in 2027, in the countries where wallets were live. The design kept the existing document check as a fallback, and it stored only the result, the issuer and the time, never the attributes.

> [!WARNING]
>
> ### Common Pitfall
>
> Asking the wallet for everything. Requesting full name, address and date of birth to check an age throws away the main benefit. Request the one attribute the decision needs, and register only that with the authority.

> [!WARNING]
>
> ### Common Pitfall
>
> Passkeys with a password still behind them. Customers enrol passkeys but keep a password, and attackers stuff the password as before. Let customers remove passwords once a passkey exists, and design recovery so that it is not easier than signing in.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the recovery path for a customer account with high value.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Verified email or phone only | Low-value accounts | Simple; account strength equals the email or phone account |
> | Verified channel plus waiting period and notifications | Accounts with balances or stored payment methods | Gives rightful customers time to react; delays legitimate recovery |
> | Identity verification through a trusted provider | Very high value or regulated services | Strong; cost and friction, and sensitive data to handle |

<a id="sec-customer-identity-worked-example"></a>

## 8.6 Worked Example — Merging Customer Accounts After the Acquisition

**Context and constraints.** The acquired company brought about 1.4 million customer accounts and its own loyalty programme. The reference retailer had about 5.8 million accounts on its customer identity platform. About 380,000 email addresses appeared in both systems. The acquired platform stored passwords with an outdated, fast hashing algorithm, did not verify email addresses at registration and kept consent as flags without versions. Customers had to keep their loyalty balances, the merger had to be complete before the acquired company’s platform contract ended in 14 months, and the merged programme could not create new account takeover paths.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-8-4"></a>



Table 8.4: Options considered for merging customer accounts after the acquisition

| Option | Description | Main drawback |
|:---|:---|:---|
| Force all acquired customers to re-register | Import loyalty balances only; customers create new accounts | Large drop-off and support load; balances orphaned |
| Bulk import and automatic merge by email | Import accounts with password hashes; merge where emails match | Unverified emails allow takeover of existing accounts; weak hashes imported |
| Import with wrapped hashes, merge only after proof of control | Import accounts; wrap old hashes in a modern algorithm; link accounts only when the customer proves control of both | More complex journeys; slower merge |



**Outcome.** The retailer chose the third option. All acquired password hashes were immediately wrapped in a modern memory-hard algorithm, so no weak hash was ever stored on the new platform, and replaced with a native hash on each customer’s next successful sign-in. Accounts were imported as separate identities. For the 380,000 overlapping emails, customers were invited to link accounts by signing in to both or by confirming a code sent to the email that was verified on the reference retailer’s side; balances were then combined. Imported consent flags were treated as unversioned; customers were asked to confirm marketing preferences at first sign-in, and marketing was suspended for those who did not. Passkey enrolment was offered during the linking journey. <a href="#fig-8-5">Figure 8.5</a> shows merging customer accounts only after proof of control.



<a id="fig-8-5"></a>

![Merging customer accounts only after proof of control](../../assets/diagrams/rendered/ch08-account-merge.png)

*Figure 8.5: Merging customer accounts only after proof of control*



**Costs and measures.** The programme took 11 months and about 1,400 days of effort, mostly journey design, testing and contact centre preparation. By the end of the contract, 71% of overlapping customers had linked their accounts, and 62% of all acquired customers had signed in at least once. About 19% of customers who linked also enrolled a passkey. Contact centre calls about accounts peaked at three times the normal volume in the first month and returned to normal within ten weeks. No confirmed account takeover was attributed to the merge.

**Failure scenario.** In an early pilot, linking was allowed when the email was verified on either side. Because the acquired platform had never verified emails, an attacker who had registered there with a victim’s email address years earlier could link to the victim’s verified account on the reference retailer’s side and redeem the combined balance. Monitoring caught a cluster of 27 such links in the first week, all with recent password resets on the acquired side. The rule was changed to require proof of control of the email at the time of linking, the 27 links were reversed and balances restored, and linking events were added to the takeover detection rules.

> [!NOTE]
>
> ### Review Checklist — Customer and Partner Identity
>
> - □ Customers have one identity across channels, with assurance set per channel and action.
> - □ Verification status is recorded per contact attribute, and only verified channels are used for recovery.
> - □ Account takeover is addressed across the kill chain, including persistence and monetization.
> - □ Consent is recorded as versioned events in a shared service that all processing respects.
> - □ Partners are governed as organizations, with delegated administration within ceilings.
> - □ Tenant isolation is enforced in services and tested on every data path.
> - □ Passkeys are offered to customers, passwords can be removed, and recovery is proportionate to account value.
> - □ Orders by customers’ agents carry evidence of the agent, the customer and what the customer allowed.

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- Customer identity shares protocols with workforce identity but differs in scale, user experience, privacy obligations and threat profile.
- Account takeover, driven by leaked credentials and automation, is the dominant threat to customer identity, and responses range from blocking to step-up to restricting sensitive actions.
- Consent, preferences and other lawful bases decide how customer data may be used, and downstream systems must learn about changes in time.
- Partner and marketplace access combines B2B identity with delegated administration and must be bounded by ceilings the organization sets.
- Proofing, recovery and passkeys are tightly linked, and recovery is where most customer authentication is attacked.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  What are the trade-offs between a commercial CIAM service, an in-house identity server and extending the workforce provider for customers (<a href="#sec-customer-identity-architecture">Section 8.1</a>)?
2.  How should the response to a suspicious customer sign-in be chosen between blocking, step-up and allowing with restrictions (<a href="#sec-account-takeover">Section 8.2</a>)?
3.  Why might downstream systems subscribe to consent change events rather than rely on nightly synchronization (<a href="#sec-consent-preferences">Section 8.3</a>)?
4.  When is delegated administration within ceilings preferable to central administration of partner users (<a href="#sec-partner-access">Section 8.4</a>)?
5.  In the account merge after the acquisition, how could an attacker link to a victim’s account, and which linking rule closed the gap (<a href="#sec-customer-identity-worked-example">Section 8.6</a>)?

<a id="sec_8_8"></a>

## 8.8 Further Reading

<!-- library:further-reading ch08 -->

- National Institute of Standards and Technology. *Digital Identity Guidelines*. NIST Special Publication 800-63-4, 2025.
- OWASP Foundation. *OWASP Automated Threats to Web Applications*. OWASP, current version.
- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- Siriwardena, P. *OpenID Connect in Action*. Manning, 2023.
- FIDO Alliance. *Passkeys and FIDO2 specifications*. FIDO Alliance, current versions.
- W3C. *Web Authentication: An API for accessing Public Key Credentials, Level 3*. W3C Recommendation, August 2026.
- European Data Protection Board. *Guidelines 05/2020 on Consent under Regulation 2016/679*. 2020.
- Meunier, T. and Major, S. *HTTP Message Signatures for Automated Traffic*. IETF Internet-Draft draft-ietf-webbotauth-httpsig-protocol-01, October 2026.
- Agent Payments Protocol (AP2). Specification, FIDO Alliance (from Google).

<!-- /library -->

---

← [7. Authorization and Access Governance](ch07-authorization-and-access-governance.md) · [Contents](../../README.md) · [9. Workload and Machine Identity](ch09-workload-and-machine-identity.md) →
