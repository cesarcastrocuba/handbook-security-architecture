← [Appendix D — Security Architecture Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Security Pattern and Anti-Pattern Catalog

This catalogue collects the security patterns and anti-patterns that the chapters describe. A pattern is a proven solution to a recurring security problem in a context, with known consequences; an anti-pattern is a solution that looks reasonable but repeatedly leads to failure (Sections <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_5_1">5.5.1</a> and <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_5_3">5.5.3</a>). <a href="#sec_e_1">E.1</a> lists the core patterns the reference retailer turned into paved roads. E.2 to <a href="#sec_e_6">E.6</a> list, part by part, the anti-patterns named in each section’s Common Pitfall, with what goes wrong; the section cited gives the remedy. <a href="#sec_e_7">E.7</a> explains how to use and maintain the catalogue.

**Using the catalogue.** Start from the problem, not from the pattern name: find the patterns that address the threat or requirement in front of you, read the section cited for the conditions and consequences, and prefer the pattern that a platform already implements as a paved road (<a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_5_4">Section 5.5.4</a>). When a review finds an anti-pattern, name it with the term used here, so that the finding links to its remedy and the practice can count recurrences. Broader solution-level catalogues are in the *Solutions Architecture Handbook*’s Appendices <a href="appendix-h-glossary.md#sec_app_h">H</a> and <a href="appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a>; the *Enterprise Architecture Handbook*’s <a href="#sec_app_e">Appendix E</a> lists enterprise patterns.

<a id="sec_e_1"></a>

## E.1 Core Security Patterns

<a id="tbl-e-1"></a>



Table E.1: Core security patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Central authenticator | Each application authenticates users its own way | One identity provider issues assertions and tokens; applications federate | <a href="../chapters/ch06-identity-architecture.md#sec_6_1_2">6.1.2</a>, <a href="../chapters/ch06-identity-architecture.md#sec-federation-architecture">6.3</a> |
| Phishing-resistant sign-in | Passwords and one-time codes are phished and replayed | Passkeys or security keys bound to the origin, by role and assurance level | <a href="../chapters/ch06-identity-architecture.md#sec_6_2_3">6.2.3</a> |
| Back end for front end | Tokens stored in the browser can be stolen by scripts | A server-side component holds tokens; the browser holds only a secure session cookie | <a href="../chapters/ch06-identity-architecture.md#sec_6_4_5">6.4.5</a> |
| Token exchange per hop | A user token is replayed by any service in a chain | Each hop exchanges the token for one restricted to the next audience | <a href="../chapters/ch06-identity-architecture.md#sec_6_3_4">6.3.4</a> |
| Externalized authorization | Authorization logic is scattered and inconsistent | Policy decision points evaluate versioned policies; services enforce decisions | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-externalized-authorization">7.2</a> |
| Just-in-time privilege | Standing administrator rights are stolen and abused | Eligible roles activated for a limited time against a ticket or approval | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_4_4">7.4.4</a> |
| Privileged access workstation | Administrators work from devices exposed to phishing | Dedicated, hardened devices for each privilege tier | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_4_2">7.4.2</a> |
| Break-glass access | Emergency access fails when the normal path is down | Sealed credentials with a two-person rule, alerting and regular exercises | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_4_5">7.4.5</a> |
| Supplier access through a zero trust gateway | VPNs give suppliers broad network reach | Named accounts, per-application access, approval and session recording | <a href="../chapters/ch07-authorization-and-access-governance.md#sec_7_5_3">7.5.3</a> |
| Step-up authentication | One authentication strength for all actions | Stronger or fresher authentication for risky actions | <a href="../chapters/ch06-identity-architecture.md#sec_6_2_4">6.2.4</a>, <a href="../chapters/ch08-customer-and-partner-identity.md#sec_8_2_4">8.2.4</a> |
| Platform-issued workload identity | Services authenticate with long-lived secrets | Identities attested by the platform and federated to clouds and services | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-identity-federation">9.2</a> |
| Secrets broker with short-lived credentials | Static secrets leak and are never rotated | Credentials issued on demand with short lifetimes and automatic rotation | <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_3_2">9.3.2</a> |
| Delegated agent credentials | AI agents act with broad service rights | Agents act on behalf of a user with scoped, short-lived tokens through a tool gateway | <a href="../chapters/ch09-workload-and-machine-identity.md#sec_9_5_2">9.5.2</a>, <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec_20_3_2">20.3.2</a> |
| Policy decision and enforcement points | Trust decided once at the network edge | Per-request decisions on identity, device and context signals | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-logical-components">10.1</a> |
| Enclave gateway for sites | Stores depend on the central network to trade | A local enforcement point per site with cached policy for offline operation | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-worked-example">10.6</a>, <a href="../chapters/ch18-ot-stores-and-iot.md#sec_18_3_5">18.3.5</a> |
| Zones and allowed flows | A flat network lets a compromise spread | Zones by risk and function with default-deny flows between them | <a href="../chapters/ch11-network-security-architecture.md#sec-segmentation">11.1</a> |
| Secure API gateway | APIs exposed without consistent controls | All external and partner APIs pass a gateway that authenticates, validates and limits | <a href="../chapters/ch17-application-and-api-security.md#sec_17_2_2">17.2.2</a> |
| Egress proxy | Compromised workloads reach any destination | Default-deny egress with named destinations per workload | <a href="../chapters/ch11-network-security-architecture.md#sec-egress-control">11.5</a> |
| Landing zone guardrails | Cloud teams can create insecure resources | Preventive organization policies and default security services in every account | <a href="../chapters/ch12-cloud-security-architecture.md#sec-secure-landing-zones">12.2</a> |
| Immutable infrastructure | Servers drift and are patched in place | Rebuild from hardened images and redeploy instead of changing running systems | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_1_3">13.1.3</a> |
| Admission control | Non-compliant workloads reach production | Policies evaluated at deployment block images and configurations that break the standard | <a href="../chapters/ch13-platform-and-workload-security.md#sec_13_2_3">13.2.3</a> |
| Tokenization | Sensitive values spread to many systems | Values replaced by tokens; a controlled vault detokenizes | <a href="../chapters/ch14-data-security-architecture.md#sec-tokenization-scope">14.4</a> |
| Envelope encryption | Data encrypted with keys that cannot be rotated or controlled | Data keys encrypted by key-encryption keys held in a key management service | <a href="../chapters/ch14-data-security-architecture.md#sec_14_3_2">14.3.2</a> |
| Pseudonymization per domain | Analytics joins identities across purposes | Keyed pseudonyms per domain with a controlled re-identification interface | <a href="../chapters/ch14-data-security-architecture.md#sec_14_4_3">14.4.3</a>, <a href="../chapters/ch14-data-security-architecture.md#sec-data-security-worked-example">14.6</a> |
| Crypto-agile configuration | Algorithms hard-coded and impossible to replace | Algorithms and profiles set by configuration, with an inventory | <a href="../chapters/ch15-cryptography-and-key-management.md#sec_15_1_4">15.1.4</a> |
| Content security policy with nonces | Injected or third-party scripts run on sensitive pages | Only scripts with a per-response nonce or approved hash execute | <a href="../chapters/ch17-application-and-api-security.md#sec_17_3_2">17.3.2</a> |
| Business invariants server-side | Business rules enforced only in the client | Limits and invariants checked by the service that owns the transaction | <a href="../chapters/ch17-application-and-api-security.md#sec_17_5_4">17.5.4</a> |
| Isolated backup domain | Attackers who own production also delete the backups | Backups administered from a separate identity domain with immutable retention | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_2_2">21.2.2</a>, <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_3_2">21.3.2</a> |
| Cyber recovery vault | Recovery depends on systems the attacker destroyed | Pulled, immutable copies of critical data and configuration in a separate organization | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec_21_2_3">21.2.3</a> |
| Controls as data | Mappings to obligations kept in spreadsheets | Controls, mappings and component definitions in a machine-readable catalogue with automated tests | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_3_1">22.3.1</a> |



<a id="sec_e_2"></a>

## E.2 Anti-Patterns in Part I — Foundations and Practice

<a id="tbl-e-2"></a>



Table E.2: Anti-patterns from Chapters 1–5

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| The product diagram | The “security architecture” is a picture of the firewalls, gateways and agents the organization owns. | <a href="../chapters/ch01-security-architecture-foundations.md#sec-what-security-architecture-is">1.1</a> |
| Security architecture at one level only | An enterprise security team writes standards that no solution reads, or solution architects design controls that the code never implements. | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-three-levels">1.2</a> |
| High, high, high | Every system is rated high for confidentiality, integrity and availability, so the ratings drive no decision. | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-objectives">1.3</a> |
| Vulnerability lists mistaken for risk assessments | A scan with thousands of findings is presented as the organization’s risk. | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-vocabulary">1.4</a> |
| The lifecycle that stops at design | Security architects approve designs and never see what was built or how it behaved in production. | <a href="../chapters/ch01-security-architecture-foundations.md#sec-security-lifecycle">1.5</a> |
| A mandate of activities rather than decisions | The charter lists everything the practice does — reviews, advice, workshops — but not what it decides. | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-practice-mandate">2.1</a> |
| Champions in name only | Teams nominate a champion, but the role has no time allocation, no training and no recognition, so it lapses within months. | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-practice-roles">2.2</a> |
| The review at the end | Security architecture is engaged only when the design document is finished, so every finding is a late change or an exception. | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-practice-engagement">2.3</a> |
| A design authority that only says no | Rejections without alternatives push teams to hide designs or to go to executives for exceptions. | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-design-authority">2.4</a> |
| Exceptions without expiry | Exceptions are granted “until the replacement system arrives”, and the replacement is cancelled. | <a href="../chapters/ch02-security-architecture-practice.md#sec-security-architecture-debt">2.5</a> |
| Filling the matrix instead of using it | Teams complete every cell for every system, the documents are approved and filed, and controls are still chosen from vendor catalogues. | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-sabsa-in-depth">3.1</a> |
| Treating CSF scores as a maturity league table | Programmes average tier numbers into a single score and push every area towards Tier 4. | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-nist-csf">3.2</a> |
| A parallel ISMS | The certification team keeps its own asset register, risk register and policy set, updated once a year for the audit. | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-iso-27001">3.3</a> |
| Declaring a safeguard implemented when it is deployed somewhere | Status reports show green because the tool is licensed and installed on most assets. | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-cis-controls">3.4</a> |
| Adopting a vendor diagram as the reference architecture | The design embeds one vendor’s products and tiers, ignores the organization’s security services and silently becomes a purchasing decision. | <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec-reference-security-architectures">3.5</a> |
| Registers of causes | Entries such as “legacy systems”, “lack of awareness” or “unpatched servers” cannot be compared or traced to services. | <a href="../chapters/ch04-security-risk-engineering.md#sec-risk-based-architecture">4.1</a> |
| False precision | Quantitative results are presented as single figures to the euro, and executives treat them as forecasts. | <a href="../chapters/ch04-security-risk-engineering.md#sec-quantifying-cyber-risk">4.2</a> |
| Islands of threat models | Each team models its own service carefully, assumes its neighbours are trustworthy and never checks. | <a href="../chapters/ch04-security-risk-engineering.md#sec-threat-modelling-scale">4.3</a> |
| Leaving control planes off the crown jewels list | The list contains business systems and data, while the directory, the backup system and the pipelines that can reach all of them are treated as infrastructure. | <a href="../chapters/ch04-security-risk-engineering.md#sec-attack-paths">4.4</a> |
| Acceptance by the wrong person | Residual risks are accepted by a security or IT manager who does not own the business objective at risk and cannot weigh it against other business concerns. | <a href="../chapters/ch04-security-risk-engineering.md#sec-risk-treatment">4.5</a> |
| Copying a standard into a project | A team pastes hundreds of controls from a framework into its requirements document, cannot tell which apply, and implements none with conviction. | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-risks-to-requirements">5.1</a> |
| Counting layers that share a dependency | A design lists five layers of protection, all administered by the same identity and all trusting the same tokens. | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-control-types-layers">5.2</a> |
| Optimistic mappings | A control is marked as satisfying a requirement because the topics are similar, without checking scope, strength or evidence. | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-control-catalogues">5.3</a> |
| Average coverage | A dashboard reports 97% coverage for endpoint protection, while the recently acquired stores sit at 40%. | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-control-effectiveness">5.4</a> |
| Patterns without consequences | A pattern describes its solution but not the new risks it introduces, such as a token vault becoming a crown jewel or a gateway becoming a single point of failure. | <a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-patterns">5.5</a> |



<a id="sec_e_3"></a>

## E.3 Anti-Patterns in Part II — Identity and Trust

<a id="tbl-e-3"></a>



Table E.3: Anti-patterns from Chapters 6–10

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Email address as the identifier | Applications key accounts on email addresses, which change and are reassigned, so a new employee inherits a former employee’s data or access. | <a href="../chapters/ch06-identity-architecture.md#sec-identity-fabric">6.1</a> |
| A strong front door with a weak back door | Administrators authenticate with security keys, but account recovery falls back to SMS or a help-desk call that only checks the employee number. | <a href="../chapters/ch06-identity-architecture.md#sec-authentication-assurance">6.2</a> |
| ID tokens sent to APIs | Clients forward the OIDC ID token as a bearer credential, and APIs accept it, ignoring that its audience is the client and its claims describe authentication. | <a href="../chapters/ch06-identity-architecture.md#sec-federation-architecture">6.3</a> |
| Validation written by every team | Each service parses JWTs with its own code, some skipping audience checks or accepting any algorithm the header names. | <a href="../chapters/ch06-identity-architecture.md#sec-session-token-architecture">6.4</a> |
| Identity systems administered like ordinary servers | Domain controllers and identity provider consoles are managed from everyday workstations by accounts that also browse the web. | <a href="../chapters/ch06-identity-architecture.md#sec-identity-attack-surface">6.5</a> |
| Stopping at the scope | APIs check that the token carries the right scope and return any object the caller asks for, exposing other users’ data. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-authorization-models">7.1</a> |
| Externalizing policy without its data | Policies move to a central engine, but attributes reach it through nightly synchronization, so revoked roles stay effective for hours. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-externalized-authorization">7.2</a> |
| Reviewing everything, every time | Campaigns present thousands of unreadable entitlements to managers, who approve them all to meet the deadline. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-identity-governance">7.3</a> |
| Vaulting what you know | The vault holds the domain administrator and cloud root credentials, while hundreds of local administrator accounts, embedded service credentials and supplier accounts remain unknown. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-privileged-access">7.4</a> |
| Shared supplier accounts | A support supplier uses one account for all its technicians, so no action can be attributed to a person and the password survives staff turnover at the supplier. | <a href="../chapters/ch07-authorization-and-access-governance.md#sec-third-party-access">7.5</a> |
| Unverified contact details used for recovery | An email address typed at registration and never confirmed becomes the recovery channel, so anyone who registers with a victim’s address can later take the account. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-identity-architecture">8.1</a> |
| Defending sign-in only | Controls concentrate on the login page while attackers who get through add their own email and passkey and redeem points unnoticed. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-account-takeover">8.2</a> |
| Consent stored per channel | The app, the website and the marketing platform each keep their own consent flags, so a withdrawal in one channel is ignored in others. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-consent-preferences">8.3</a> |
| Isolation tested on the main screens only | Portals check the organization attribute on primary pages, while exports, search and reports query shared data without filters. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-partner-access">8.4</a> |
| Asking the wallet for everything | Requesting full name, address and date of birth to check an age throws away the main benefit. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-proofing-recovery">8.5</a> |
| Passkeys with a password still behind them | Customers enrol passkeys but keep a password, and attackers stuff the password as before. | <a href="../chapters/ch08-customer-and-partner-identity.md#sec-customer-proofing-recovery">8.5</a> |
| Counting identities but not credentials | The inventory lists service accounts and their permissions but not how they authenticate, so a federated identity and one with a three-year-old static secret look the same. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-non-human-identity-inventory">9.1</a> |
| Loose federation trust policies | A cloud role trusts every token from the continuous integration issuer, so any project, branch or fork can assume production access. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-workload-identity-federation">9.2</a> |
| Moving static secrets into a vault and stopping there | Secrets are now stored centrally but never rotate, and workloads authenticate to the vault with another static token. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-eliminating-secrets">9.3</a> |
| Trusting any certificate from the internal authority | Services validate the chain but not the identity in the certificate, so every workload in the estate can call every service. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-certificates-short-lived">9.4</a> |
| Agents running on a shared, privileged service account | An assistant is given the order service’s own credentials so it “can do anything it needs”, and a single prompt injection can issue refunds or export customer data. | <a href="../chapters/ch09-workload-and-machine-identity.md#sec-ai-agent-identity">9.5</a> |
| Several decision points with no single source of policy | An access gateway, a cloud console and a device-management tool each hold their own copy of “who may reach the order back office”, and the copies drift. | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-logical-components">10.1</a> |
| The maturity model as the goal | Teams optimize the score — enabling features that move a pillar to “advanced” — without checking that the attack paths of <a href="../chapters/ch04-security-risk-engineering.md#sec-security-risk-engineering">Chapter 4</a> are closed. | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-maturity-models">10.2</a> |
| Posture that nobody checks for freshness | Policies demand a “compliant” device, but the compliance flag is updated once a day and is not attested, so it lags reality and can be forged. | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-device-trust">10.3</a> |
| Virtual private network semantics in a new product | The access broker is configured to give each user group access to whole network ranges, because that was faster to migrate. | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-network-access">10.4</a> |
| Coexistence without an end | New zero trust access is added for every application, but the virtual private network and the broad firewall rules stay “for emergencies”. | <a href="../chapters/ch10-zero-trust-architecture.md#sec-zt-migration">10.5</a> |



<a id="sec_e_4"></a>

## E.4 Anti-Patterns in Part III — Infrastructure and Data

<a id="tbl-e-4"></a>



Table E.4: Anti-patterns from Chapters 11–16

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Segmentation on paper | Diagrams show separate zones, but broad rules, management interfaces reachable from user networks or a forgotten “any to any” rule connect them. | <a href="../chapters/ch11-network-security-architecture.md#sec-segmentation">11.1</a> |
| Trusting private circuits | Links rented from carriers are left unencrypted because they are “private”, although traffic crosses provider infrastructure the organization does not control. | <a href="../chapters/ch11-network-security-architecture.md#sec-secure-connectivity">11.2</a> |
| Reachable origins | Applications sit behind the edge service, but their origin addresses are discoverable and accept traffic from anywhere, so attackers bypass every edge control. | <a href="../chapters/ch11-network-security-architecture.md#sec-edge-protection">11.3</a> |
| DMARC stuck at monitoring | A `p=none` policy is published and never progressed, so spoofed mail is still delivered while the organization believes it is protected. | <a href="../chapters/ch11-network-security-architecture.md#sec-dns-email-domain">11.4</a> |
| Servers with unrestricted internet access | Internal servers and cloud workloads can reach any external destination, so attackers download tools and upload data freely. | <a href="../chapters/ch11-network-security-architecture.md#sec-egress-control">11.5</a> |
| Assuming the provider secures the configuration | Teams rely on the provider’s certifications while leaving storage public, logging disabled or keys unmanaged on their side of the model. | <a href="../chapters/ch12-cloud-security-architecture.md#sec-shared-responsibility">12.1</a> |
| Logs in the same account as the workload | Audit logs are stored where the workload’s administrators can delete them, so an attacker with those rights erases the trail. | <a href="../chapters/ch12-cloud-security-architecture.md#sec-secure-landing-zones">12.2</a> |
| Ignoring resource policies | Identity permissions are reviewed carefully, while bucket and key policies grant access to external accounts or to any authenticated user of the provider. | <a href="../chapters/ch12-cloud-security-architecture.md#sec-cloud-entitlements">12.3</a> |
| A central queue of thousands of findings | Posture tools report everything to the security team, which cannot fix anything itself, and the queue grows. | <a href="../chapters/ch12-cloud-security-architecture.md#sec-posture-management">12.4</a> |
| Treating residency as sovereignty | Data is pinned to an EU region, and the organization assumes no foreign party can access it, while the provider holds the keys and its global support staff can reach the data. | <a href="../chapters/ch12-cloud-security-architecture.md#sec-multicloud-sovereignty">12.5</a> |
| Too many base images | Every team builds its own images from different sources, and nobody can rebuild them all when a critical vulnerability appears. | <a href="../chapters/ch13-platform-and-workload-security.md#sec-hardening-immutable">13.1</a> |
| Overlooking indirect privileges in Kubernetes | A role that can create pods looks harmless, but lets its holder mount any secret or service account in the namespace. | <a href="../chapters/ch13-platform-and-workload-security.md#sec-container-kubernetes">13.2</a> |
| Trusting internal events | Functions validate HTTP requests but process queue messages, file names and database records without checks, assuming internal sources are safe. | <a href="../chapters/ch13-platform-and-workload-security.md#sec-serverless-tenant-isolation">13.3</a> |
| Confidential computing without attestation | Workloads run in confidential virtual machines, but keys and data are delivered without verifying what is running, so the protection is unproven. | <a href="../chapters/ch13-platform-and-workload-security.md#sec-confidential-computing">13.4</a> |
| Forgetting disposal | Devices are encrypted and managed throughout their life, then handed to a recycler without sanitization records, sometimes with old unencrypted disks inside. | <a href="../chapters/ch13-platform-and-workload-security.md#sec-devices-media-physical">13.5</a> |
| Classification without consequences | Users are asked to label every document and data owners to classify every table, but no control reads the labels. | <a href="../chapters/ch14-data-security-architecture.md#sec-data-discovery-classification">14.1</a> |
| Treating DLP as the data security programme | A DLP product is bought, thousands of alerts appear, and nobody has time to review them, while the underlying problem — too many people with access to too much data — remains. | <a href="../chapters/ch14-data-security-architecture.md#sec-data-centric-controls">14.2</a> |
| “Encrypted at rest” as the answer to every data question | A database is reported as protected because its volumes are encrypted, while hundreds of accounts can query it in clear text. | <a href="../chapters/ch14-data-security-architecture.md#sec-encryption-architecture">14.3</a> |
| Tokenizing data while leaving detokenization open | Card numbers or identifiers are replaced with tokens everywhere, but every service account and support role can call the token service. | <a href="../chapters/ch14-data-security-architecture.md#sec-tokenization-scope">14.4</a> |
| Giving data scientists raw data because masking “breaks the models” | The raw zone becomes the default workspace, and customer contact details are copied into notebooks and personal storage. | <a href="../chapters/ch14-data-security-architecture.md#sec-securing-analytics">14.5</a> |
| An inventory built once for an audit | A consultant produces a spreadsheet of algorithms and certificates, it is filed with the evidence, and it is out of date within months. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-crypto-inventory-agility">15.1</a> |
| Key administrators who can also use the keys | The same cloud administrators who manage key policies can grant themselves decrypt permission and read any data. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture">15.2</a> |
| Assuming revocation will save you | A device certificate is reported stolen, it is revoked, and the gateway that should reject it never checks revocation. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-pki-design">15.3</a> |
| Waiting for the dates to approach | The migration is treated as a problem for the 2030s, while devices with fixed algorithms and non-updatable roots continue to be bought. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-post-quantum-migration">15.4</a> |
| Cryptographic decisions without an owner | Each team picks its own libraries, key storage and certificate sources, and nobody notices that four different approaches exist until an audit or an incident. | <a href="../chapters/ch15-cryptography-and-key-management.md#sec-cryptographic-governance">15.5</a> |
| Privacy review as a legal sign-off at the end | The DPIA is written after the design is built, by someone who was not involved, and its findings cannot be applied without rework. | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-threat-modelling">16.1</a> |
| Calling pseudonymized data “anonymous” | Names and customer numbers are removed, the dataset is labelled anonymous, and it is shared with a partner or kept indefinitely. | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-privacy-enhancing-technologies">16.2</a> |
| Matching requesters to records by email address alone | Household members share addresses, and an erasure request deletes the wrong person’s loyalty history, or an access response discloses someone else’s orders. | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-data-subject-rights">16.3</a> |
| Soft deletion reported as deletion | Applications set a “deleted” flag, the data remains in tables and every downstream copy, and reports show deletion requests as completed. | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-retention-deletion">16.4</a> |
| Treating residency as storage location only | Data is stored in an EU region, the residency box is ticked, and support engineers, monitoring tools and disaster recovery copies outside the region are ignored. | <a href="../chapters/ch16-privacy-engineering-architecture.md#sec-transfers-residency">16.5</a> |



<a id="sec_e_5"></a>

## E.5 Anti-Patterns in Part IV — Applications, Ecosystems and Emerging Domains

<a id="tbl-e-5"></a>



Table E.5: Anti-patterns from Chapters 17–20

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Relying on the web application firewall | The firewall blocks common injection patterns, and the team assumes the application is protected, while any customer can read another customer’s orders by changing an identifier. | <a href="../chapters/ch17-application-and-api-security.md#sec-appsec-reference-architecture">17.1</a> |
| Authorizing the endpoint but not the object | The gateway checks that the caller has a valid customer token for the “get order” endpoint, and the service returns whichever order identifier is requested. | <a href="../chapters/ch17-application-and-api-security.md#sec-api-security-architecture">17.2</a> |
| A content security policy with wildcards | A policy is deployed to satisfy an audit, but it allows inline scripts and broad domains such as an entire content delivery network, so it blocks almost nothing. | <a href="../chapters/ch17-application-and-api-security.md#sec-browser-front-end-security">17.3</a> |
| Trusting webhooks because they arrive at a secret URL | The endpoint is not advertised, so nobody verifies signatures, until the URL appears in a log, a browser history or a repository and anyone can post a forged notification. | <a href="../chapters/ch17-application-and-api-security.md#sec-event-messaging-security">17.4</a> |
| Trusting values from the client | The basket total, discount or price is sent from the browser or app and accepted by the server, and attackers change it. | <a href="../chapters/ch17-application-and-api-security.md#sec-business-logic-abuse">17.5</a> |
| Scanning OT like IT | An active vulnerability scan is pointed at a warehouse control network, a PLC crashes, the sorter stops, and logistics bans security from the site. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-cyber-physical-retail">18.1</a> |
| A DMZ in name only | An OT DMZ is built, but firewall rules allow the warehouse management servers to reach the controllers directly “temporarily” for a project, and the rules remain. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-zones-conduits">18.2</a> |
| Assuming P2PE removes all store obligations | Terminals are replaced, the P2PE listing is cited, and nobody follows the instruction manual: terminals are not inventoried, inspections lapse and repaired devices return without checks. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-pos-payment-terminals">18.3</a> |
| Buying devices on features and price alone | A new camera, signage or refrigeration system is chosen by facilities without security requirements, and arrives with default passwords, no update mechanism and a cloud connector to the supplier. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-device-lifecycle">18.4</a> |
| Applying IT incident response unchanged to OT | Responders isolate a distribution centre network during an incident without consulting operations, robots stop mid-aisle, and safety procedures are bypassed to clear them. | <a href="../chapters/ch18-ot-stores-and-iot.md#sec-safety-security">18.5</a> |
| One questionnaire for every supplier | A long questionnaire is sent to thousands of suppliers, the answers are filed unread, and the critical managed service provider with administrative access receives no more scrutiny than a catering contractor. | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture">19.1</a> |
| Assuming the provider protects the data | A SaaS service is sanctioned because the provider holds a certification, while external sharing is open, former employees keep local accounts and a forgotten integration reads every record. | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-saas-security">19.2</a> |
| Diversifying for its own sake | A second cloud provider is added for resilience, but security tooling, skills and controls lag on the second platform, and the organization ends up with two weaker estates. | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-concentration-fourth-party">19.3</a> |
| Filing assurance reports unread | A supplier’s SOC 2 report is collected, checked for existence and filed, while its scope excludes the service in use and its complementary controls are not operated. | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-contracts-assurance">19.4</a> |
| Connecting first and securing later | Under pressure to show synergies, the networks are joined and a two-way trust is created on Day 1, before anyone knows whether the acquired estate is compromised. | <a href="../chapters/ch19-third-party-and-ecosystem-security.md#sec-mergers-acquisitions">19.5</a> |
| Security by system prompt | An assistant is told in its instructions never to reveal other customers’ data or exceed refund limits, and those instructions are treated as controls. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-threat-landscape">20.1</a> |
| Indexing everything with a privileged account | A knowledge assistant is built by indexing the whole document store under a service account, and any employee can now ask it about salaries, acquisitions and investigations. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-securing-models-retrieval">20.2</a> |
| Giving an agent the administrator’s API | An agent is connected to an existing back-office API so that it “can do anything it needs”, and a prompt injection in a customer message changes delivery addresses or issues refunds. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents">20.3</a> |
| Treating AI regulation as a legal project only | Legal classifies systems under the AI Act, while the logging, oversight and cybersecurity the Act requires are left for later, and the first high-risk deployment lacks the evidence it needs. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-frameworks-regulation">20.4</a> |
| Letting AI security tools act unchecked | A security assistant is allowed to disable accounts or isolate hosts automatically, and an attacker plants text in log data that persuades it to lock out administrators during an incident. | <a href="../chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-in-security-practice">20.5</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part V — Resilience, Governance and Assurance

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns from Chapters 21–23

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Backups administered from the production directory | Backups are immutable on paper, but the backup console uses the same domain accounts as everything else, and an attacker with domain administration shortens retention or deletes the vault before deploying ransomware. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-assume-breach-blast-radius">21.1</a> |
| Treating replication as backup | The disaster recovery region receives every write within seconds, so it also receives the ransomware’s encryption within seconds. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery">21.2</a> |
| Planning for encryption but not theft | Immutable backups are in place, and the organization believes it is ransomware-proof, until the attacker publishes stolen customer data instead. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-ransomware-resilient-design">21.3</a> |
| Defining the minimum viable company in IT alone | Architects list the systems they consider critical, and the first real exercise shows that stores cannot open without a label printing service or a price file job nobody listed. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company">21.4</a> |
| Restore tests that use production | Backups are restored into an environment that can still reach the production directory, key service and secrets manager, so the test passes. | <a href="../chapters/ch21-cyber-resilience-architecture.md#sec-testing-resilience">21.5</a> |
| Policies written for auditors | A long policy document restates every framework requirement, is approved once, and is never read by the engineers who must follow it. | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-policy-architecture">22.1</a> |
| A separate compliance programme for each regulation | NIS2, PCI DSS and the GDPR each get a project, a spreadsheet and an evidence request, and engineering teams answer the same questions three times. | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape">22.2</a> |
| Trusting green dashboards | Automated tests report all controls passing, but some tests check only a subset of systems, and others have stopped receiving data. | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-compliance-as-code">22.3</a> |
| Exceptions without end dates | An exception is approved “until the system is replaced”, the replacement slips for years, and the register fills with permanent deviations nobody reviews. | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-exceptions-risk-acceptance">22.4</a> |
| Reporting activity instead of risk | The board receives counts of blocked emails, training completions and patched servers, and cannot tell whether the organization is more or less exposed than last year. | <a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec-board-reporting">22.5</a> |
| Measuring what is easy | The dashboard shows emails blocked, scans run and training completed, because the tools report them, while the factors that drive top risk scenarios go unmeasured. | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-metrics">23.1</a> |
| Maturity as the goal | The security programme commits to “reach level 4 across all domains”, investment goes into documenting processes to pass the assessment, and risk indicators do not move. | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-maturity-assessment">23.2</a> |
| A roadmap of products | The security roadmap lists tools to buy each year, driven by vendor cycles and analyst reports, with no link to risk scenarios or enterprise programmes. | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-roadmaps">23.3</a> |
| Adding without removing | A new zero trust proxy, secrets manager or detection platform is introduced, and the old VPN, password vault and log tool keep running for years. | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-modernizing-legacy-security">23.4</a> |
| Chasing every trend | Each new technology or threat triggers a project, a product purchase or a strategy rewrite, and the roadmap loses coherence. | <a href="../chapters/ch23-measuring-and-evolving-security-architecture.md#sec-emerging-directions">23.5</a> |



<a id="sec_e_7"></a>

## E.7 Using the Catalogue in Practice

**Grow it from evidence.** The reference retailer started with 22 patterns, 9 paved roads and 8 anti-patterns chosen from its own review history and incidents (<a href="../chapters/ch05-security-requirements-and-control-design.md#sec-security-patterns">Section 5.5</a>). A problem solved the same way three times in the design authority is a candidate pattern; a pattern that is rarely used or often departed from is a candidate for revision. Anti-patterns that recur in reviews or exceptions point to a missing pattern or paved road (<a href="../chapters/ch22-security-governance-compliance-and-regulation.md#sec_22_4_5">Section 22.4.5</a>).

**Pair every anti-pattern with its replacement.** Forbidding an anti-pattern without a workable alternative produces non-compliance or a worse workaround. Each entry in <a href="#sec_e_2">E.2</a> to E.6 points to a section that describes the replacement, and the standard that forbids an anti-pattern should name the pattern that replaces it and how to migrate (<a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_5_3">Section 5.5.3</a>).

**Make the pattern the default.** A pattern delivers most value when a platform implements it, so that teams inherit it instead of building it: the landing zone implements guardrails, the service templates implement authentication and authorization, the site template implements zones and the enclave gateway (Sections <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_5_4">5.5.4</a>, <a href="../chapters/ch12-cloud-security-architecture.md#sec-secure-landing-zones">12.2</a> and <a href="../chapters/ch17-application-and-api-security.md#sec_17_1_3">17.1.3</a>). The review then checks that the paved road is used, not how the pattern was built.

**Keep it short and owned.** A catalogue of hundreds of patterns is as unusable as none. Each pattern needs an owner, a version and a review date, and the catalogue is reviewed at least once a year together with the reference architectures that use it (Sections <a href="../chapters/ch03-security-frameworks-and-reference-architectures.md#sec_3_5_5">3.5.5</a> and <a href="../chapters/ch05-security-requirements-and-control-design.md#sec_5_5_5">5.5.5</a>).

---

← [Appendix D — Security Architecture Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
