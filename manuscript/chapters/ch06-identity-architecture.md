← [5. Security Requirements and Control Design](ch05-security-requirements-and-control-design.md) · [Contents](../../README.md) · [7. Authorization and Access Governance](ch07-authorization-and-access-governance.md) →

<a id="sec-identity-architecture"></a>

# 6. Identity Architecture

Identity has become the main control plane of security. When applications run in several clouds, employees work from anywhere, and partners and devices call services directly, the network can no longer decide who may do what. Identity decides: who or what is acting, how sure we are, and which claims about them other systems may trust. That makes identity architecture both the most powerful lever a security architect has and the most attractive target for attackers, who increasingly log in rather than break in. This chapter covers the identity fabric that connects directories, providers and applications; how strongly users are authenticated and how to make authentication resistant to phishing; the federation protocols that carry identity between systems; the session and token architecture that keeps it alive and lets it be revoked; and the identity attack surface that must be defended. The *Enterprise Architecture Handbook* treats identity as an enterprise capability in [Section 15.4](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-identity-capability); the *Solutions Architecture Handbook* covers identity and authentication for one solution in [Section 13.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_2); and the *Software Architecture Handbook* shows how an application consumes identity in [Section 18.4](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-authn-authz). This chapter supplies the architecture between them. Authorization and access governance follow in <a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>, and customer and partner identity in <a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The organization runs several directories and identity providers, and nobody owns the whole picture.
> - Multi-factor authentication is deployed, but phishing and push-fatigue attacks still succeed.
> - Teams implement OAuth 2.0 and OpenID Connect differently and validate tokens inconsistently.
> - Dismissed employees or compromised accounts keep access for hours or days after revocation.
> - Incident reports increasingly start with “the attacker logged in with valid credentials”.

> [!TIP]
>
> ### Key Takeaway
>
> Design identity as a fabric with one authoritative source per population and a small number of providers; set authentication assurance by risk and make it phishing-resistant for privileged and high-value access; standardize federation on current OAuth 2.0 and OpenID Connect profiles; keep tokens short-lived, audience-bound and, where it matters, sender-constrained; and defend identity systems as the crown jewels they are.

<a id="sec-identity-fabric"></a>

## 6.1 The Identity Fabric

An identity fabric is the set of directories, identity providers, governance tools and protocols that together establish, authenticate and describe every identity the organization deals with. Designing it deliberately, rather than letting it grow one application at a time, is the foundation of every other identity decision. <a href="#fig-6-1">Figure 6.1</a> shows the identity fabric.



<a id="fig-6-1"></a>

![The identity fabric](../../assets/diagrams/rendered/ch06-identity-fabric.png)

*Figure 6.1: The identity fabric*



<a id="sec_6_1_1"></a>

### 6.1.1 Identity Populations and Sources of Truth

**Definition.** Identity populations are the distinct groups of identities the organization manages — workforce, contractors, partners, customers, devices and workloads — each with an authoritative source of truth for its attributes and lifecycle.

**Purpose.** Naming populations and their sources decides where identities are created, changed and removed.

**What it includes.** Employees, with the human resources system as the usual source of truth. Contractors and temporary staff, often sourced from a vendor management system or a sponsor process. Partner users, whose identity is owned by the partner and federated. Customers, who register themselves (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>). Devices, enrolled through device management (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). Workloads and services, created by deployment pipelines and platforms (<a href="ch09-workload-and-machine-identity.md#sec-workload-machine-identity">Chapter 9</a>). For each population: the source, the identifier, the lifecycle events and the attributes other systems may rely on.

**Why it is needed.** Most identity failures trace back to unclear sources: accounts created by hand in an application, contractors with no end date, service accounts nobody owns. When each population has one source and one lifecycle, joiner, mover and leaver events propagate reliably.

Populations also differ in risk and in user experience. Applying workforce controls to customers drives them away; applying customer conventions to administrators invites compromise. The fabric should allow different assurance, session and recovery policies per population, while sharing the underlying platforms where that is safe.

<a id="sec_6_1_2"></a>

### 6.1.2 Directories, Identity Providers and Brokers

**Definition.** A directory stores identities and their attributes; an identity provider authenticates identities and issues assertions or tokens about them; a broker mediates between providers and the applications that rely on them.

**Purpose.** Separating these roles allows each to be designed, scaled and replaced independently.

**What it includes.** Directories such as on-premises directory services used by legacy applications and devices, and cloud directories used by software-as-a-service applications. Identity providers that support modern protocols, such as SAML 2.0 and OpenID Connect. Brokers that accept identities from several providers — for example a partner’s provider or a social login — and present them to applications in one format. Synchronization between directories, with a declared direction and authority for each attribute.

<a id="tbl-6-1"></a>



Table 6.1: Market examples of identity services (December 2026)

| Kind | Examples |
|:---|:---|
| Workforce identity provider | <span data-product="google-cloud-identity">Google Cloud Identity</span>, <span data-product="jumpcloud">JumpCloud</span>, <span data-product="microsoft-entra-id">Microsoft Entra ID</span>, <span data-product="okta-workforce-identity">Okta Workforce Identity</span>, <span data-product="ping-identity">Ping Identity</span>; <span data-product="keycloak">Keycloak</span> (open source) |
| Customer identity (<a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a>) | <span data-product="amazon-cognito">Amazon Cognito</span>, <span data-product="auth0">Auth0</span>, <span data-product="microsoft-entra-external-id">Microsoft Entra External ID</span>, <span data-product="ping-identity">Ping Identity</span>; <span data-product="keycloak">Keycloak</span>, <span data-product="ory">Ory</span> (open source) |
| Privileged access (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>) | <span data-product="beyondtrust">BeyondTrust</span>, <span data-product="cyberark">CyberArk</span>, <span data-product="delinea">Delinea</span>, <span data-product="teleport">Teleport</span>; <span data-product="hashicorp-vault">HashiCorp Vault</span> and <span data-product="openbao">OpenBao</span> for secrets |
| Identity governance (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>) | <span data-product="omada">Omada</span>, <span data-product="sailpoint">SailPoint</span>, <span data-product="saviynt">Saviynt</span>; <span data-product="evolveum-midpoint">Evolveum midPoint</span> (open source) |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Workforce identity providers serve employees and contractors, with tight integration into devices and business applications. Customer identity platforms are built for millions of users, self-service registration and branding, as <a href="ch08-customer-and-partner-identity.md#sec-customer-partner-identity">Chapter 8</a> explains. Privileged access tools broker and record administrative sessions and keep secrets out of people’s hands. Identity governance tools run access requests, reviews and the joiner, mover and leaver processes. Large organizations often buy them from different vendors; some suites cover several rows, which simplifies integration and deepens dependence. Open-source options cover most rows and shift the effort from licences to operation.

**Why it is needed.** Organizations that treat “the directory” as a single thing end up with legacy protocols reaching cloud applications, cloud administrators managed in an on-premises domain, or the reverse. Distinguishing the roles lets the architecture keep legacy dependencies contained while new applications use modern federation.

Brokers are also an exit strategy. When applications trust a broker rather than a specific provider, the organization can change providers, add a partner’s provider or migrate a population without touching every application. That flexibility is worth its additional component for organizations that expect mergers, acquisitions or provider changes.

<a id="sec_6_1_3"></a>

### 6.1.3 Consolidation and Coexistence

**Definition.** Consolidation reduces the number of directories and providers; coexistence designs how several of them operate together while consolidation proceeds or where it is not possible.

**Purpose.** It reduces attack surface and operating cost without breaking access.

**What it includes.** An inventory of directories, providers, trust relationships and the applications bound to each. A target state, usually one workforce provider and one customer provider, with legacy directories reduced to the applications that cannot move. Coexistence mechanisms: synchronization, federation trusts, and attribute mapping. Sequencing by application dependency and risk. Decommissioning criteria for each retired directory.

**Why it is needed.** Every directory is a separate place where accounts can be created, privileges granted and attackers persist. Mergers and acquisitions multiply them. Consolidation is one of the most effective security investments available, but it touches every application and needs careful sequencing.

Trust relationships between directories deserve special attention during coexistence. A two-way trust between an acquired domain and the main one, created to ease migration, can give an attacker in the weaker domain a path into the stronger one. Trusts should be one-way where possible, limited in scope and removed as soon as migration allows.

<a id="sec_6_1_4"></a>

### 6.1.4 Attribute and Claims Architecture

**Definition.** The attribute and claims architecture defines which identity attributes exist, who is authoritative for each, and which of them are released to which applications as claims in assertions or tokens.

**Purpose.** It ensures that applications receive the information they need, accurately and no more.

**What it includes.** An attribute catalogue: identifier, name, department, role, location, employment type, clearance and others, each with its source and update latency. Stable, non-reassignable identifiers for subjects, distinct from email addresses. Release policies per application, following data minimization. Claim formats and naming per protocol. Freshness expectations, since claims in a token reflect the state when it was issued.

**Why it is needed.** Applications make authorization decisions on claims. A stale department claim, a reassigned email used as identifier or a claim released to an application that should not see it all create security and privacy failures.

Identifiers are the subtle part. Email addresses change and are sometimes reassigned to new people; using them as the primary key in applications means that a new employee can inherit a former employee’s data or permissions. A stable, opaque identifier per subject, with email as an attribute, avoids a class of failures that is hard to detect later.

<a id="sec_6_1_5"></a>

### 6.1.5 Identity as a Platform Service

**Definition.** Identity as a platform service delivers authentication, federation, lifecycle and directory functions as a managed internal service with defined interfaces, onboarding and service levels.

**Purpose.** It lets application teams consume identity safely without becoming identity experts.

**What it includes.** Standard integration patterns and libraries for each application type: web application, single-page application, mobile application, API and batch job. Self-service onboarding of applications with secure defaults. Published claim sets and token profiles. Availability targets matching the most critical consumer, since identity outages stop everything. A product owner and a roadmap.

**Why it is needed.** When every team integrates identity its own way, the estate accumulates insecure flows, inconsistent token validation and unsupported libraries. A platform service with paved-road integrations, as <a href="ch05-security-requirements-and-control-design.md#sec-security-requirements-controls">Chapter 5</a> describes for patterns, makes correct integration the easiest path.

The availability target deserves emphasis. An identity provider that fails takes down every application that depends on it; the store sales service in the reference retailer tolerates only two hours of disruption, and its staff sign-in therefore depends on cached decisions at the store, as <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a> describes. Identity platforms need resilience designs proportionate to the services that rely on them.

**Example.** The reference retailer’s identity fabric listed six populations: employees sourced from the human resources system, contractors sourced from a sponsor process with mandatory end dates, partner users federated from their own providers, customers, devices and workloads. After the acquisition it ran three workforce directories, two identity providers and 11 trust relationships between them. The target state was one workforce identity provider, one on-premises directory for legacy applications only and no two-way trusts.

> [!WARNING]
>
> ### Common Pitfall
>
> Email address as the identifier. Applications key accounts on email addresses, which change and are reassigned, so a new employee inherits a former employee’s data or access. Use a stable, opaque identifier per subject and treat email as an attribute.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the target workforce identity topology.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One cloud identity provider, legacy directory contained | Mostly cloud and software-as-a-service estate | Modern protocols and one policy point; legacy applications need bridging |
> | On-premises directory as primary, federated to the cloud | Large legacy estate; strict data residency | Familiar operations; carries legacy protocols and attack paths forward |
> | Broker over several providers | Frequent acquisitions; federated business units | Flexibility and exit options; additional component to secure and run |

<a id="sec-authentication-assurance"></a>

## 6.2 Authentication Assurance and Phishing-Resistant Methods

Authentication establishes that the person or system presenting an identifier is the one it belongs to. How strongly it must do so depends on the risk of the transaction. Attackers have adapted to traditional multi-factor authentication with real-time phishing proxies and push-fatigue attacks; phishing-resistant methods close that gap. <a href="#fig-6-2">Figure 6.2</a> shows authentication methods by resistance to phishing.



<a id="fig-6-2"></a>

![Authentication methods by resistance to phishing](../../assets/diagrams/rendered/ch06-assurance-levels.png)

*Figure 6.2: Authentication methods by resistance to phishing*



<a id="sec_6_2_1"></a>

### 6.2.1 Factors, Authenticators and Their Weaknesses

**Definition.** Authentication factors are categories of evidence — something you know, something you have and something you are; authenticators are the concrete mechanisms that provide them.

**Purpose.** Understanding each authenticator’s strengths and weaknesses lets architects choose combinations that resist the threats that matter.

**What it includes.** Memorized secrets: passwords and PINs, vulnerable to phishing, reuse and credential stuffing. One-time codes by SMS or voice, vulnerable to phishing, SIM swapping and interception. Time-based one-time passwords from apps, vulnerable to real-time phishing. Push approvals, vulnerable to fatigue attacks unless combined with number matching and context. Cryptographic authenticators such as smart cards, security keys and platform authenticators, which can be resistant to phishing. Biometrics, usually used locally to unlock a cryptographic key rather than sent to a server.

Authenticators differ mainly in whether they resist phishing, as the table summarizes.

<a id="tbl-6-2"></a>



Table 6.2: Authenticators, their main weaknesses and phishing resistance

| Authenticator | Main weaknesses | Resists phishing |
|:---|:---|:---|
| Password or PIN | Phishing, reuse, credential stuffing | No |
| One-time code by SMS or voice | Phishing, SIM swapping, interception | No |
| Time-based one-time password app | Real-time phishing | No |
| Push approval | Fatigue attacks without number matching and context | No |
| Smart card, security key or platform authenticator | Loss of the device; recovery design | Yes, when origin-bound |



**Why it is needed.** “Multi-factor” is not one level of security. A password and an SMS code stop password reuse but not a phishing proxy; a security key stops both. Designs that treat all multi-factor methods as equal leave the organization exposed to attacks that are now routine.

The weakest authenticator an account can fall back to determines its real strength. An administrator with a security key who can also recover access by SMS has the strength of SMS. Recovery and fallback paths must therefore be designed with the same rigour as the primary method, as <a href="#sec-identity-attack-surface">Section 6.5</a> discusses.

<a id="sec_6_2_2"></a>

### 6.2.2 Assurance Levels: IAL, AAL and FAL

**Definition.** <span data-source="nist-sp-800-63-4">NIST SP 800-63-4</span>, *Digital Identity Guidelines*, defines three dimensions of assurance: identity assurance level (IAL) for proofing, authentication assurance level (AAL) for authentication and federation assurance level (FAL) for assertions, each with three levels.

**Purpose.** Separate dimensions let an organization choose the assurance it needs for each aspect of a transaction.

**What it includes.** IAL1 to IAL3, from self-asserted or lightly verified identity to rigorous proofing with strong evidence and, at the highest level, supervised verification. AAL1 to AAL3, from single-factor authentication to multi-factor authentication with a phishing-resistant, hardware-bound cryptographic authenticator at AAL3; at AAL2, Revision 4 requires that a phishing-resistant option be offered and accepts syncable authenticators such as synced passkeys. FAL1 to FAL3, from signed bearer assertions to assertions bound to the subscriber’s authenticator or key. A risk-based process for selecting levels per transaction, with documented compensating controls when a level cannot be met. Companion volumes SP 800-63A, B and C for proofing, authentication and federation.

**Why it is needed.** Assurance levels give architects and auditors a common, testable language. “Admin access requires AAL3” is a precise requirement; “admin access requires strong authentication” is not.

Organizations outside the United States federal context use the levels as a reference rather than an obligation, often alongside regional frameworks such as the eIDAS assurance levels in the European Union. The value is the separation of dimensions: knowing who someone is, how strongly they authenticate and how safely that is conveyed are different questions with different controls.

<a id="sec_6_2_3"></a>

### 6.2.3 FIDO2, WebAuthn and Passkeys

**Definition.** <span data-source="fido2-passkeys">FIDO2</span> is a set of specifications from the FIDO Alliance and the W3C — the Web Authentication (<span data-source="w3c-webauthn-level-3">WebAuthn</span>) API and the Client to Authenticator Protocol (CTAP) — for public-key authentication bound to the website or application origin; passkeys are FIDO credentials designed for everyday use.

**Purpose.** They provide authentication that resists phishing and eliminates shared secrets on the server.

**What it includes.** A key pair per account and relying party, with the private key held by an authenticator. Origin binding: the browser or platform includes the relying party’s identity in the signed challenge, so a credential cannot be used on a look-alike site. Platform authenticators built into devices and roaming authenticators such as security keys. Device-bound passkeys, which never leave the authenticator, and synced passkeys, which are backed up and synchronized across a user’s devices by a credential manager. Attestation, which can identify the authenticator model for high-assurance use.

**Why it is needed.** Origin binding is what makes FIDO2 phishing-resistant: the user cannot be tricked into giving the credential to the wrong site, because the browser will not produce a valid signature for it. No server-side secret means a breach of the relying party yields no reusable credentials.

The choice between device-bound and synced passkeys is a trade-off between assurance and recovery. Synced passkeys survive a lost phone and suit customers and most employees; device-bound keys, often on security keys, suit administrators and other high-risk roles where the organization must control exactly where the key lives. Many organizations use both, by population.

<a id="sec_6_2_4"></a>

### 6.2.4 Adaptive and Risk-Based Authentication

**Definition.** Adaptive authentication adjusts the authentication required according to signals about the context and risk of each attempt.

**Purpose.** It applies stronger checks where risk is higher and reduces friction where it is lower.

**What it includes.** Signals such as device posture and management state, network and location, behavioural patterns, impossible travel, threat intelligence on addresses and credentials, and the sensitivity of the resource requested. Responses: allow, require step-up, restrict the session, or deny. Step-up authentication for sensitive actions within a session, such as changing payment details or approving a refund. Integration with the policy decision service of the zero trust architecture (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>).

**Why it is needed.** A single authentication policy is either too weak for sensitive actions or too strong for routine ones. Adaptive policies let the organization demand phishing-resistant authentication for an administrator’s console while allowing a store employee to check stock on a shared handheld with a badge and PIN.

Risk signals should strengthen, not replace, the baseline. A low risk score must never downgrade an administrator below phishing-resistant authentication, because attackers can manipulate signals such as location. Adaptive policies are safest when they only add requirements above a floor set by the transaction’s assurance level.

<a id="sec_6_2_5"></a>

### 6.2.5 Passwordless Transition

**Definition.** A passwordless transition moves populations from passwords to phishing-resistant authenticators as the primary method and eventually removes passwords from their accounts.

**Purpose.** It removes the most attacked credential.

**What it includes.** Population-by-population sequencing, usually starting with administrators and high-risk roles. Enrolment journeys that bind new authenticators to existing, verified identities. Recovery processes that do not fall back to passwords or weaker factors. Handling of legacy applications that require passwords, through federation, password vaulting or isolation. Shared devices and frontline workers, who may need badges, PINs bound to devices or kiosk modes. Metrics: share of sign-ins that are phishing-resistant, share of accounts with no usable password.

**Why it is needed.** As long as a password exists and can be used somewhere, attackers will phish it and try it. Adding factors on top of passwords reduces the risk; removing passwords eliminates whole classes of attack.

Legacy applications are the long tail of every passwordless programme. A few applications that only understand passwords keep passwords alive for everyone who uses them. Federating those applications through a gateway or isolating their users is often the critical path, and it should be planned from the start rather than discovered at the end.

**Example.** The reference retailer set AAL3 for administrators and payment-environment access, using device-bound passkeys on security keys; AAL2 with phishing-resistant methods for office staff, using platform passkeys on managed laptops; and shift sign-in with badge and PIN on enrolled shared devices for store staff (<a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>). After 18 months, 93% of workforce sign-ins were phishing-resistant, and passwords had been removed from all administrator accounts.

> [!WARNING]
>
> ### Common Pitfall
>
> A strong front door with a weak back door. Administrators authenticate with security keys, but account recovery falls back to SMS or a help-desk call that only checks the employee number. Design recovery to the same assurance as primary authentication, and test it as an attack path.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the passkey type for a population.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Synced passkeys | Customers and most employees | Easy recovery and good usability; key location depends on the credential manager |
> | Device-bound passkeys on managed devices or security keys | Administrators; high-risk roles; AAL3 | Strong control of key location; lost devices require managed recovery |
> | Mixed by role | Diverse workforce | Proportionate assurance; more policies to explain and operate |

<a id="sec-federation-architecture"></a>

## 6.3 Federation Architecture

Federation lets one system rely on another’s authentication. It is what makes single sign-on, partner access and API delegation possible, and it is also where many identity vulnerabilities live. The protocols are mature; the risks come from choosing the wrong flow, configuring it loosely or trusting assertions without validating them. <a href="#fig-6-3">Figure 6.3</a> shows workforce federation to SaaS, internal and legacy applications.



<a id="fig-6-3"></a>

![Workforce federation to SaaS, internal and legacy applications](../../assets/diagrams/rendered/ch06-federation.png)

*Figure 6.3: Workforce federation to SaaS, internal and legacy applications*



<a id="sec_6_3_1"></a>

### 6.3.1 SAML 2.0

**Definition.** Security Assertion Markup Language (SAML) 2.0, an OASIS standard, is an XML-based framework for exchanging authentication and attribute assertions between an identity provider and a service provider.

**Purpose.** It enables browser-based single sign-on, particularly for enterprise and software-as-a-service applications.

**What it includes.** Signed XML assertions containing the subject, authentication context, attributes, audience and validity period. Bindings, such as HTTP redirect and HTTP POST, and profiles, such as the web browser single sign-on profile. Metadata exchange describing endpoints and signing certificates. Identity-provider-initiated and service-provider-initiated flows. Optional assertion encryption.

**Why it is needed.** SAML remains the most widely supported federation protocol for enterprise applications. Architects will run it for years and must configure it safely even when newer protocols are preferred for new development.

SAML’s complexity is a source of vulnerabilities. XML signature wrapping, acceptance of unsigned assertions, weak audience checks and long-lived signing keys have all been exploited. Applications should use well-maintained libraries, validate signatures over the whole assertion, check audience and validity strictly and prefer service-provider-initiated flows, which bind the response to a request.

<a id="sec_6_3_2"></a>

### 6.3.2 OpenID Connect

**Definition.** OpenID Connect (OIDC) is an identity layer built on OAuth 2.0 that lets clients verify a user’s identity through an ID token and obtain profile information.

**Purpose.** It provides modern, JSON-based authentication for web, mobile and single-page applications.

**What it includes.** The ID token, a JSON Web Token (JWT) asserting the user’s authentication to a specific client, with issuer, subject, audience, expiry, issue time, nonce and authentication context claims. The authorization code flow, used with Proof Key for Code Exchange (PKCE) for all client types. Discovery and dynamic metadata, including the provider’s signing keys. The UserInfo endpoint. Logout mechanisms: front-channel, back-channel and session management.

**Why it is needed.** OIDC is the default for new applications because it is simpler than SAML, works natively for mobile and single-page applications and shares its token model with API authorization.

The ID token is for the client, not for APIs. A common error is to send ID tokens to APIs as if they were access tokens; their audience is the client, their claims describe authentication rather than authorization, and accepting them at an API breaks the audience model. Access to APIs uses access tokens, as the next unit describes.

<a id="sec_6_3_3"></a>

### 6.3.3 OAuth 2.0 and OAuth 2.1 Flows

**Definition.** OAuth 2.0, defined in RFC 6749 and extended by many later specifications, is a framework for delegated authorization in which a client obtains an access token from an authorization server to call a resource server; OAuth 2.1 is a draft consolidation that removes insecure options.

**Purpose.** It lets applications act on behalf of users or themselves without sharing passwords.

**What it includes.** The authorization code grant with PKCE for user-delegated access by any client. The client credentials grant for service-to-service access. The device authorization grant (RFC 8628) for devices with limited input. Refresh tokens for obtaining new access tokens. Deprecated grants: the implicit grant and the resource owner password credentials grant, both discouraged by the OAuth 2.0 Security Best Current Practice (<span data-source="rfc-9700">RFC 9700</span>) and omitted from OAuth 2.1. Pushed authorization requests (RFC 9126) and rich authorization requests (RFC 9396) for high-assurance and fine-grained cases.

The grants serve different clients, and two of them no longer belong in new designs, as the table shows.

<a id="tbl-6-3"></a>



Table 6.3: OAuth grants, their use and their status

| Grant | Used for | Status |
|:---|:---|:---|
| Authorization code with PKCE | User-delegated access by any client | Recommended |
| Client credentials | Service-to-service access | Recommended |
| Device authorization (RFC 8628) | Devices with limited input | Recommended where needed |
| Refresh token | New access tokens without a new sign-in | Recommended, rotated or sender-constrained |
| Implicit | Former browser clients | Discouraged by RFC 9700, omitted from OAuth 2.1 |
| Resource owner password credentials | Former first-party clients | Discouraged by RFC 9700, omitted from OAuth 2.1 |



**Why it is needed.** Choosing the wrong grant is a design flaw that no implementation can fix. The implicit grant exposes tokens in browser history and logs; the password grant trains users to give passwords to applications. RFC 9700 collects a decade of lessons into current requirements.

A practical standard is short: authorization code with PKCE for every interactive client, client credentials with strong client authentication for services, exact redirect URI matching, no implicit or password grants, and sender-constrained tokens where theft would be serious. Teams that follow those rules avoid most OAuth vulnerabilities seen in practice.

<a id="sec_6_3_4"></a>

### 6.3.4 Token Exchange and Delegation Chains

**Definition.** Token exchange, defined in RFC 8693, lets a service exchange one token for another with a different audience, scope or subject, for example to call a downstream service on behalf of a user.

**Purpose.** It preserves the user’s identity across service calls while limiting each token to its destination.

**What it includes.** Impersonation, where the new token represents the user alone, and delegation, where it records both the user and the acting service through an actor claim. Audience restriction: each token is valid only for the next service. Scope reduction along the chain. Policies at the authorization server deciding which services may exchange which tokens. Alternatives such as passing the original token through, which is simpler but lets every service in the chain reuse it anywhere it is accepted.

**Why it is needed.** In microservice and API architectures, a request may cross many services. Passing one broadly scoped token through all of them means a compromise of any service yields a token valid everywhere. Exchange limits each token to one hop.

Delegation chains also improve auditability. When each token records who acted on whose behalf, logs at the payment service can show that a refund was requested by a store employee through the store application and the order service, rather than only by “the order service”. That trail matters for fraud investigation and for non-repudiation.

AI agents are the newest participants in delegation chains, and token exchange is how they should join them. An agent acting for a customer or an employee should exchange the person’s token for one that names the agent as actor, is limited to the tools it calls and expires within minutes. Every downstream log then shows both the person and the agent, and a hijacked agent holds no more than one narrow delegation. Agents that call APIs with a shared service account, or with the person’s full token, lose both properties; the <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span> lists the resulting identity and privilege abuse among the main risks of agents. <a href="ch09-workload-and-machine-identity.md#sec-ai-agent-identity">Section 9.5</a> develops agent identity, and <a href="ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents">Section 20.3</a> the tool gateway that enforces it.

<a id="sec_6_3_5"></a>

### 6.3.5 High-Assurance Profiles: FAPI 2.0

**Definition.** The <span data-source="fapi-2-0-security-profile">FAPI 2.0 Security Profile</span> (Financial-grade API), published by the OpenID Foundation, is a hardened profile of OAuth 2.0 for APIs that need high security, such as open banking, payments and health data.

**Purpose.** It provides a tested set of choices that remove optional, weaker features.

**What it includes.** Pushed authorization requests, so that request parameters are not exposed in the browser. Authorization code with PKCE. Sender-constrained access tokens using mutual TLS (<span data-source="rfc-8705">RFC 8705</span>) or DPoP (<span data-source="rfc-9449">RFC 9449</span>). Strong client authentication with private-key JWTs or mutual TLS. Strict redirect URI handling and issuer identification in responses. An attacker model stating what the profile defends against. Conformance testing by the OpenID Foundation.

**Why it is needed.** OAuth’s flexibility lets each implementer make different, sometimes weak choices. A profile with a formal attacker model and conformance tests lets organizations require a known level of security from their own services and from partners.

FAPI 2.0 is useful beyond finance. Any API that moves money, exposes sensitive personal data or grants partners significant authority benefits from its choices. Organizations can adopt it as the standard for their highest API tier while keeping a simpler profile for internal, low-risk APIs.

**Example.** The reference retailer published two federation standards. The baseline profile required OIDC with authorization code and PKCE for all interactive applications, client credentials with private-key JWT authentication for services, token exchange for calls between order, payment and customer services, and SAML only for software-as-a-service applications without OIDC support. The high profile, based on FAPI 2.0, applied to the payment provider integration and to partner APIs that could change orders or refunds.

> [!WARNING]
>
> ### Common Pitfall
>
> ID tokens sent to APIs. Clients forward the OIDC ID token as a bearer credential, and APIs accept it, ignoring that its audience is the client and its claims describe authentication. Use access tokens with the API as audience, and reject ID tokens at every resource server.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how user identity travels across a chain of services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pass the original token through | Short chains inside one trust domain | Simple; a compromised service can replay the token anywhere it is accepted |
> | Token exchange per hop with audience restriction | Many services; sensitive downstream actions | Least privilege per hop and clear audit; more calls to the authorization server |
> | Service identity only, user context as a claim | Back-end batch or event processing | Simple trust; weaker attribution to the user |

<a id="sec-session-token-architecture"></a>

## 6.4 Session and Token Architecture

Authentication happens once; sessions and tokens carry its result through every request afterwards. Their design decides how long a stolen credential is useful, how fast access can be revoked and whether the browser or mobile client holds anything worth stealing. <a href="#fig-6-4">Figure 6.4</a> shows tokens kept server-side by a back end for front end.



<a id="fig-6-4"></a>

![Tokens kept server-side by a back end for front end](../../assets/diagrams/rendered/ch06-bff-tokens.png)

*Figure 6.4: Tokens kept server-side by a back end for front end*



<a id="sec_6_4_1"></a>

### 6.4.1 Opaque Tokens and Introspection

**Definition.** An opaque token is a random reference that carries no readable information; the resource server learns its meaning by asking the authorization server through token introspection (RFC 7662) or by looking it up in a shared store.

**Purpose.** It keeps token contents private and allows immediate revocation.

**What it includes.** Random, high-entropy token values. An introspection endpoint returning whether the token is active and its subject, scope, audience and expiry. Caching of introspection results for a short period to limit load. Revocation (RFC 7009) that takes effect at the next introspection. Use at gateways, which can introspect and pass a signed internal token to services behind them.

**Why it is needed.** Opaque tokens leak nothing if logged or intercepted beyond their use as bearer tokens, and revocation is immediate because every use is checked. They suit external clients and high-risk resources.

The cost is a dependency on the authorization server for every request, or for every cache period. Gateways that introspect once and issue short-lived internal tokens to downstream services — sometimes called the phantom token pattern — combine immediate revocation at the edge with local validation inside.

<a id="sec_6_4_2"></a>

### 6.4.2 JSON Web Tokens: Structure and Validation

**Definition.** A JSON Web Token (JWT), defined in RFC 7519, is a compact, URL-safe set of claims, usually signed as a JSON Web Signature (JWS, RFC 7515) and occasionally encrypted as a JSON Web Encryption (JWE, RFC 7516).

**Purpose.** It lets resource servers validate tokens locally, without calling the issuer.

**What it includes.** A header naming the algorithm and key identifier; a payload of claims such as issuer (`iss`), subject (`sub`), audience (`aud`), expiry (`exp`), not-before (`nbf`), issued-at (`iat`) and token identifier (`jti`); and a signature. Validation steps: accept only allow-listed algorithms and never `none`; select the key by identifier from the issuer’s published key set; verify the signature; check issuer, audience, expiry and not-before with small clock tolerance; check the token type; then check scopes and claims for the requested action. The JWT Best Current Practices (RFC 8725) for further guidance.

**Why it is needed.** Local validation scales and removes a runtime dependency, but every step skipped is a vulnerability. Algorithm confusion, missing audience checks and acceptance of expired tokens have all led to serious breaches.

Validation should be centralized in libraries or gateways, not written by each team. A shared, well-tested validation library with a configuration that names the issuer, the audience and the algorithms removes the most common errors and lets the security team fix a flaw once.

<a id="sec_6_4_3"></a>

### 6.4.3 Access Token Profile and Lifetimes

**Definition.** An access token profile standardizes the format and claims of access tokens; lifetimes set how long each kind of token remains valid.

**Purpose.** A profile makes tokens interoperable and predictable; short lifetimes limit the value of stolen tokens.

**What it includes.** The JWT profile for OAuth 2.0 access tokens (<span data-source="rfc-9068">RFC 9068</span>), with a specific token type header (`at+jwt`) and required claims including `iss`, `exp`, `aud`, `sub`, `client_id`, `iat` and `jti`. Scope and authorization claims. Lifetimes by risk: minutes for access tokens to sensitive resources, longer only where revocation is otherwise assured. Refresh token lifetimes and idle timeouts. Session lifetimes at the identity provider, separate from token lifetimes.

**Why it is needed.** A self-contained token cannot be revoked before it expires unless every resource server checks a revocation list. Its lifetime is therefore the window during which a stolen or over-privileged token can be used. Short lifetimes are the simplest revocation mechanism.

The type header matters more than it appears. Without it, a resource server might accept an ID token or a token issued for another purpose that happens to share the same issuer and signing key. Checking `at+jwt` and the audience together makes such token confusion much harder.

<a id="sec_6_4_4"></a>

### 6.4.4 Refresh Tokens, Proof-of-Possession and Revocation

**Definition.** Refresh tokens obtain new access tokens without re-authentication; proof-of-possession binds tokens to a key held by the client; revocation ends a token’s or session’s validity before expiry.

**Purpose.** Together they allow short access tokens without constant sign-in, make stolen tokens useless without the key, and let the organization end access quickly.

**What it includes.** Refresh token rotation, issuing a new refresh token with each use and invalidating the old one, so that reuse of a stolen token is detected; <span data-source="rfc-9700">RFC 9700</span> requires public clients’ refresh tokens to be either rotated or sender-constrained. Sender-constrained tokens with mutual TLS (<span data-source="rfc-8705">RFC 8705</span>) or <span data-source="rfc-9449">DPoP</span> (RFC 9449), in which the client proves possession of a private key with each request and the token carries a confirmation of that key. Revocation endpoints, session termination at the identity provider, and event-based revocation through shared security signals, such as the OpenID Shared Signals Framework and its Continuous Access Evaluation Profile. Revocation targets by risk.

**Why it is needed.** Bearer tokens work for whoever holds them. Attackers increasingly steal tokens and session cookies rather than passwords, bypassing multi-factor authentication entirely. Sender constraint and fast revocation are the controls that address token theft.

Revocation is only as fast as its slowest consumer. If one software-as-a-service application ignores revocation events and honours its own long session, a dismissed employee keeps access there. Revocation targets — for example five minutes for administrative and payment access, as <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a> set — must be tested end to end, application by application.

<a id="sec_6_4_5"></a>

### 6.4.5 Browser Applications and the Back End for Front End

**Definition.** The back end for front end (BFF) pattern places a server-side component, owned by the application, between a browser application and the authorization server, so that tokens are held on the server and the browser holds only a secure session cookie.

**Purpose.** It keeps tokens out of the browser, where cross-site scripting and malicious extensions can steal them.

**What it includes.** The BFF acting as a confidential OAuth client, performing the authorization code flow and storing tokens server-side. Session cookies with `Secure`, `HttpOnly` and `SameSite` attributes. Cross-site request forgery protection. The BFF proxying API calls and attaching tokens. Alternatives: token-mediating back ends, which obtain tokens and pass them to the browser, and pure browser clients, which hold tokens in memory and rely on short lifetimes and sender constraint. Guidance in the IETF’s work on OAuth 2.0 for browser-based applications.

**Why it is needed.** Single-page applications that store tokens in browser storage expose them to any script that runs on the page, including injected ones. The card-skimming incident of <a href="ch01-security-architecture-foundations.md#sec-security-architecture-foundations">Chapter 1</a> showed how easily third-party scripts reach checkout pages; tokens in the browser would be just as easy to take.

The BFF adds a server component and couples the front end to it, which some teams resist. For applications that handle payments, personal data or administrative functions, the security gain is worth it; for low-risk public applications, in-memory tokens with short lifetimes may be acceptable. The choice should be recorded per application tier.

**Example.** The reference retailer’s token standard set access token lifetimes of 5 minutes for payment and administrative APIs and 15 minutes for others, refresh token rotation for all public clients, <span data-source="rfc-9449">DPoP</span> for the mobile application’s calls to order and payment APIs, and a BFF for the web checkout and the store back-office web application. Gateways introspected external opaque tokens and issued internal JWTs following <span data-source="rfc-9068">RFC 9068</span> to services, validated by a shared library.

> [!WARNING]
>
> ### Common Pitfall
>
> Validation written by every team. Each service parses JWTs with its own code, some skipping audience checks or accepting any algorithm the header names. Provide one validation library or gateway policy, configured with issuer, audience and algorithms, and test services for token confusion.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the access token format for an API tier.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Opaque tokens with introspection | External clients; immediate revocation required | Private and revocable; runtime dependency on the authorization server |
> | Self-contained JWTs with short lifetimes | Internal services; high request volumes | Local validation and scale; revocation limited to lifetime unless events are consumed |
> | Opaque at the edge, internal JWTs behind the gateway | Mixed external and internal consumers | Combines revocation and scale; gateway becomes critical |

<a id="sec-identity-attack-surface"></a>

## 6.5 The Identity Attack Surface

Identity systems are the most valuable target in a modern estate: compromise them and every application that trusts them follows. Attackers target users, authenticators, recovery processes, tokens, federation trusts and the identity infrastructure itself. Defending identity is therefore a design discipline, not only a monitoring task; [*Detection and Incident Response*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch08-identity-threat-detection.md#sec-identity-threat-detection) covers identity threat detection and response in depth.

<a id="sec_6_5_1"></a>

### 6.5.1 Credential and Authentication Attacks

**Definition.** Credential and authentication attacks obtain or bypass the evidence a user presents to authenticate.

**Purpose.** Understanding them shows which authenticators and policies resist which attacks.

**What it includes.** Password spraying and credential stuffing using leaked passwords. Phishing, including adversary-in-the-middle proxies that capture passwords, one-time codes and session cookies in real time. Multi-factor fatigue, in which repeated push requests are sent until a user approves. SIM swapping to capture SMS codes. Device code phishing, which tricks users into authorizing an attacker’s device. Defences: phishing-resistant authenticators, number matching and context in push approvals, rate limiting and anomaly detection, breached-password screening and removal of passwords where possible.

**Why it is needed.** These attacks are cheap, automated and widely sold as services. Organizations that rely on passwords plus one-time codes are exposed to them daily, whatever their other defences.

Each defence should be mapped to the attacks it stops. Number matching stops blind push approval but not an adversary-in-the-middle proxy; breached-password screening stops credential stuffing but not phishing. Only origin-bound authenticators stop real-time phishing, which is why <a href="#sec-authentication-assurance">Section 6.2</a> makes them the target for high-risk access.

<a id="sec_6_5_2"></a>

### 6.5.2 Token and Session Theft

**Definition.** Token and session theft obtains session cookies, access tokens or refresh tokens after authentication and replays them from the attacker’s environment.

**Purpose.** It bypasses authentication entirely, including multi-factor authentication.

**What it includes.** Theft by information-stealing malware on endpoints, by malicious browser extensions, by cross-site scripting and by adversary-in-the-middle proxies. Two related tricks obtain tokens without stealing them: *consent phishing* makes a user grant a malicious application access through a genuine consent screen, and *device code phishing* makes a user enter an attacker’s code on a genuine sign-in page. Defences against them are admin approval for applications that request broad permissions, and disabling the device code flow where no device needs it. Theft of refresh tokens from mobile devices or developer machines. Defences: sender-constrained tokens, short lifetimes, refresh rotation with reuse detection, binding sessions to device posture, re-evaluation of sessions on context change, endpoint protection against information stealers and the BFF pattern for browsers.

**Why it is needed.** As phishing-resistant authentication spreads, attackers shift to stealing what authentication produces. Designs that protect only the sign-in moment leave the following hours open.

Detection complements prevention here. A session suddenly used from a new country, a new device or an unusual network, or a refresh token reused after rotation, are strong signals. Continuous access evaluation, which re-checks risk during a session and can revoke it, connects identity architecture to the policy decision service of <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a>.

<a id="sec_6_5_3"></a>

### 6.5.3 Recovery, Help Desk and Enrolment Attacks

**Definition.** Recovery, help desk and enrolment attacks exploit the processes by which users regain access or register new authenticators.

**Purpose.** They target the weakest link around strong authentication.

**What it includes.** Social engineering of help desks to reset passwords or multi-factor authentication, often with information gathered from social media. Abuse of self-service recovery with weak questions or SMS. Registration of an attacker’s authenticator after a successful phishing attempt. Defences: identity verification for recovery at the same assurance as the account, such as video verification against a photo record or in-person checks for privileged users; waiting periods and notifications for authenticator changes; requiring an existing strong authenticator to add a new one; help desk scripts and tools that prevent agents from bypassing controls.

**Why it is needed.** Several widely reported intrusions against large companies began with a call to the help desk. Strong authentication with weak recovery is weak authentication.

Recovery design should be tested like any other attack path. Red team exercises that call the help desk, attempt self-service recovery or try to register a new authenticator after a phishing simulation find gaps that design reviews miss, and they give help desk staff experience of real social engineering.

<a id="sec_6_5_4"></a>

### 6.5.4 Federation and Identity Infrastructure Attacks

**Definition.** Federation and infrastructure attacks compromise the identity provider, its signing keys, its configuration or the trusts between providers.

**Purpose.** They give attackers the ability to mint identities or tokens accepted everywhere.

**What it includes.** Theft of token-signing keys, allowing forged SAML assertions or JWTs, as in attacks known as Golden SAML. Malicious changes to federation trusts, such as adding an attacker-controlled identity provider. Abuse of on-premises directory weaknesses, such as credential theft from domain controllers or abuse of Kerberos. Consent phishing that tricks users into granting broad permissions to malicious applications. Defences: signing keys in hardware security modules, tier 0 administration of identity systems (<a href="ch07-authorization-and-access-governance.md#sec-authorization-access-governance">Chapter 7</a>), change monitoring and approval for trusts and applications, restricted user consent and regular review of application permissions.

**Why it is needed.** Compromise of the identity infrastructure defeats every control built on it. Recovering from it is among the hardest incidents an organization can face, often requiring a rebuild of the identity estate.

Identity systems should be the first entries on the crown jewels list (<a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>) and the most tightly administered systems in the estate. Their administrators, their servers, their keys and their configuration changes need controls stronger than any application they protect.

<a id="sec_6_5_5"></a>

### 6.5.5 Designing for Identity Resilience

**Definition.** Identity resilience is the ability of the identity fabric to resist attack, continue critical functions during outages and recover a trustworthy state after compromise.

**Purpose.** It ensures that identity failures do not become business failures.

**What it includes.** Redundancy and regional failover for identity providers. Cached or offline authentication for critical sites, such as stores, with limited scope and duration. Break-glass accounts stored securely, monitored and tested. Recovery plans for compromise: rotating signing keys, resetting privileged credentials, revoking sessions and tokens at scale, and rebuilding directories from trusted backups. Exercises that test these plans.

**Why it is needed.** Identity outages stop everything that depends on them, and identity compromises can force rebuilds measured in weeks. Resilience planning shortens both.

The two goals pull in different directions. Caching and offline authentication keep stores running during an outage but extend the life of credentials an attacker might hold; aggressive revocation limits attackers but risks locking out legitimate users. The architecture must decide, per service, which way to lean, using the tolerances from <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a>, as <a href="ch10-zero-trust-architecture.md#sec-zero-trust-architecture">Chapter 10</a> did with fail-closed refunds and cached stock lookups.

**Example.** The reference retailer’s identity threat review found that its help desk could reset multi-factor authentication for any employee after checking the employee number and date of birth. Recovery for administrators was changed to in-person verification or video verification against the badge photo, with a 24-hour delay and a notification to the line manager; for office staff, recovery required verification against the human resources photo record. Signing keys of both identity providers moved to hardware security modules, and a compromise recovery exercise rotated them in under four hours.

> [!WARNING]
>
> ### Common Pitfall
>
> Identity systems administered like ordinary servers. Domain controllers and identity provider consoles are managed from everyday workstations by accounts that also browse the web. Administer identity systems from dedicated tier 0 workstations with phishing-resistant authentication, and monitor every change to trusts, keys and applications.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a critical site authenticates during an identity provider outage.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No offline authentication | Site can stop without material harm | Simplest and strongest; outage stops the site |
> | Cached authentication with limited scope and duration | Site must continue critical functions | Business continues; cached credentials extend exposure |
> | Local break-glass accounts | Rare emergencies; small number of trusted staff | Last-resort access; accounts must be vaulted, monitored and tested |

<a id="sec-identity-worked-example"></a>

## 6.6 Worked Example — Consolidating Three Workforce Directories

**Context and constraints.** After the acquisition described in <a href="ch02-security-architecture-practice.md#sec-security-architecture-practice">Chapter 2</a>, the reference retailer operated three workforce directories: its own on-premises directory, the acquired company’s on-premises directory and a cloud directory that served office software-as-a-service applications. Two identity providers issued tokens, and 11 trust and synchronization relationships connected the directories, two of them two-way forest trusts created to ease the first integration tranche. About 16,500 workforce identities existed across the three, for roughly 13,800 people: about 7,200 employees, the rest contractors, seasonal staff and supplier users. The difference was duplicates, orphaned accounts and service accounts used by people. The estate had about 150 applications, of which 23 supported important business services. The consolidation had to finish within the 24-month integration programme, could not interrupt store trading, and had to respect the two-hour offline tolerance of store sales.

**Alternatives considered.** Three target topologies were compared.

<a id="tbl-6-4"></a>



Table 6.4: Options considered for consolidating the workforce directories

| Option | Description | Main drawback |
|:---|:---|:---|
| Migrate everything into the retailer’s on-premises directory | Acquired users and applications join the existing domain; cloud directory synchronized from it | Carries legacy protocols and attack paths forward; cloud administration depends on on-premises domain |
| One cloud identity provider, on-premises directory contained for legacy applications | Human resources drives one workforce identity; modern applications federate to the cloud provider; legacy applications stay on one remaining on-premises directory | Legacy applications need bridging; directory administrators need new skills |
| Keep three directories behind a broker | Applications trust the broker; directories remain | Fast to implement; three places to create accounts and attackers to persist |



**Outcome.** The retailer chose the second option. The human resources system became the single source for employees and the sponsor process for contractors, provisioning one identity per person with a stable opaque identifier. The cloud identity provider became the only provider for interactive sign-in, with the authentication levels of <a href="#sec-authentication-assurance">Section 6.2</a>. Applications were migrated in waves by dependency: 108 federated to the cloud provider through OIDC or SAML, 24 legacy applications remained bound to the retained on-premises directory, now synchronized from the cloud identity, and 18 were retired. The acquired company’s directory was decommissioned in month 23, on 28 September 2026, once the last acquired store tills had stopped signing in to it. Both two-way trusts were removed by month 9; the remaining synchronization ran one way from the authoritative source. <a href="#fig-6-5">Figure 6.5</a> shows consolidating three workforce directories.



<a id="fig-6-5"></a>

![Consolidating three workforce directories](../../assets/diagrams/rendered/ch06-directory-consolidation.png)

*Figure 6.5: Consolidating three workforce directories*



**Costs and measures.** The programme took 23 months and about 9,000 days of effort across identity, application and store teams, much of it application testing. Workforce identities fell from about 16,500 to about 13,900, after 2,600 duplicate and orphaned accounts were removed; 340 service accounts used by people were replaced with personal accounts or workload identities. Leaver deprovisioning, measured from the human resources termination event to the disabling of all access, fell from a median of 3 days to 22 minutes. Directory-related findings in the identity attack path analysis of <a href="ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> fell by more than three quarters, and the store sales service passed a test in which the cloud provider was made unreachable for three hours.

**Failure scenario.** Three months after a wave of software-as-a-service migrations, a leaver test found that a dismissed employee could still use a merchandising planning application for up to 30 days. The application accepted federation from the cloud provider but kept its own long-lived sessions and refresh tokens, and it supported neither back-channel logout nor deprovisioning through the System for Cross-domain Identity Management (<span data-source="rfc-7643">SCIM</span>). The retailer added automated leaver tests to the onboarding checklist for every application, required SCIM deprovisioning or shared-signals revocation for applications serving important services, and negotiated a session lifetime limit with the supplier as an interim measure until its next release supported deprovisioning.

> [!NOTE]
>
> ### Review Checklist — Identity Architecture
>
> - □ Each identity population has one authoritative source, a stable identifier and a defined lifecycle.
> - □ Directories, providers and trusts are inventoried, and two-way trusts are justified or removed.
> - □ Assurance levels are set per transaction, with phishing-resistant authentication for privileged and high-value access.
> - □ Recovery and enrolment processes meet the same assurance as primary authentication.
> - □ Federation follows a published profile: authorization code with PKCE, no implicit or password grants, and a high-assurance profile for sensitive APIs.
> - □ Tokens are validated by shared libraries or gateways, with short lifetimes, rotation and sender constraint where theft is serious.
> - □ Revocation targets are tested end to end for every application serving important services.

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- An identity fabric of directories, identity providers, governance tools and protocols should be designed deliberately rather than grown one application at a time.
- The strength of authentication should follow the risk of the transaction, with phishing-resistant methods such as passkeys where the risk is high.
- Federation makes single sign-on, partner access and API delegation possible, and it is also where many identity vulnerabilities live.
- Session and token design decides how long a stolen credential stays useful, how fast access can be revoked and what clients hold that is worth stealing.
- Identity systems are the most valuable target in the estate, so users, authenticators, recovery, tokens, federation trusts and the identity infrastructure all need protection.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  What are the options for a target workforce identity topology, and why does the chapter warn against letting it grow application by application (<a href="#sec-identity-fabric">Section 6.1</a>)?
2.  When are synced passkeys acceptable, and when are device-bound passkeys or security keys needed (<a href="#sec-authentication-assurance">Section 6.2</a>)?
3.  Why does token exchange per hop with audience restriction protect a chain of services better than passing the original token through (<a href="#sec-federation-architecture">Section 6.3</a>)?
4.  What are the trade-offs between opaque tokens with introspection and self-contained JWTs for an API tier (<a href="#sec-session-token-architecture">Section 6.4</a>)?
5.  In the directory consolidation, why could a dismissed employee still use a planning application for up to 30 days, and which requirements were added for applications (<a href="#sec-identity-worked-example">Section 6.6</a>)?

<a id="sec_6_8"></a>

## 6.8 Further Reading

<!-- library:further-reading ch06 -->

- National Institute of Standards and Technology. *Digital Identity Guidelines*. NIST Special Publication 800-63-4, 2025.
- Richer, J. and Sanso, A. *OAuth 2 in Action*. Manning, 2017.
- Siriwardena, P. *OpenID Connect in Action*. Manning, 2023.
- Thorgersen, S. and Silva, P. I. *Keycloak — Identity and Access Management for Modern Applications*, 2nd ed. Packt, 2023. (Labelled product example.)
- Lodderstedt, T., Bradley, J., Labunets, A. and Fett, D. *Best Current Practice for OAuth 2.0 Security*. IETF RFC 9700, 2025.
- Bertocci, V. *JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens*. IETF RFC 9068, 2021.
- Fett, D., Campbell, B., Bradley, J., Lodderstedt, T., Jones, M. and Waite, D. *OAuth 2.0 Demonstrating Proof of Possession (DPoP)*. IETF RFC 9449, 2023.

<!-- /library -->

---

← [5. Security Requirements and Control Design](ch05-security-requirements-and-control-design.md) · [Contents](../../README.md) · [7. Authorization and Access Governance](ch07-authorization-and-access-governance.md) →
