# Editorial brief — *Security Architecture Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 1, 2026-12-11 |
| Approval evidence | Owner approval of the merge of [PR #2](https://github.com/cesarcastrocuba/handbook-security-architecture/pull/2) |
| Version | 0.1 |
| Date | 2026-12-11 |
| Repository | `handbook-security-architecture` |
| Catalog slug | `security-architecture-handbook` |
| Cross-book key | `SEC` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

Approved at Gate 1 on 2026-12-11, when the owner merged PR #2. The owner had approved the scope,
the chapter structure (23 chapters in five parts, appendices A–H) and the writing order of the
security trilogy in the project thread the same day. This approval does not cover the pilot
(Gate 3) or any chapter text.

## 2. Purpose

This is the first book of a security trilogy that follows the architecture trilogy. The
*Enterprise Architecture Handbook*, the *Solutions Architecture Handbook* and the *Software
Architecture Handbook* each give security one chapter (EA 15, SA 13, SwA 18). That is enough to
place security in each level of architecture, but not to design it. This book designs it: which
controls an organization needs, where they sit, how they relate to each other and to the risks they
treat, and how the design is governed, tested and evolved.

The two sibling security books take over where this one stops. The *Secure Software Delivery
Handbook* (key `SSD`) builds and ships software that implements these controls. The *Detection and
Incident Response Handbook* (key `DIR`) operates them under attack. This book designs the interfaces
with both and links to them; it does not repeat them.

## 3. Reader and reader promise

**Primary readers:**

- security architects, chief security architects and domain security architects;
- enterprise, solutions and software architects who own the security of their designs;
- CISOs and security managers who sponsor or govern security architecture;
- cloud, platform and identity engineers who implement security designs;
- risk, compliance and audit professionals who assess them.

Readers know the basics of networks, cloud and software delivery and have read, or can consult, the
security chapters of the architecture trilogy. No specific vendor, cloud provider or industry is
assumed.

**After reading, the reader can:**

1. set up and run a security architecture practice inside the architecture function;
2. apply and tailor security frameworks (SABSA, NIST CSF 2.0, ISO/IEC 27001, CIS Controls) and
   quantify cyber risk to choose between designs;
3. design identity, authorization, workload identity and zero trust architectures;
4. design network, cloud, platform, data, cryptographic and privacy controls, including the
   migration to post-quantum cryptography;
5. secure applications, APIs, stores and operational technology, third parties and AI systems;
6. design for cyber resilience and recovery, and govern, measure and evolve the security
   architecture against current regulation.

**Reader promise.** *This book teaches how to design security as a coherent architecture, traced
from business risk to controls and evidence, rather than as a list of products.*

## 4. Scope

**In scope:**

- the security architecture practice, its services, roles, reviews and debt;
- security frameworks and reference architectures (SABSA, NIST CSF 2.0, ISO/IEC 27001 and 27002,
  CIS Controls, NIST SP 800-207 and published reference architectures);
- security risk engineering: ISO/IEC 27005, quantitative risk (FAIR), threat modelling at
  system-of-systems scale, attack paths and residual risk;
- security requirements, control design, control catalogues and patterns;
- identity architecture, authentication assurance, federation, sessions and tokens (including JWT),
  authorization models and policy engines, identity governance, privileged access, customer and
  partner identity, workload and machine identity, identity for AI agents;
- zero trust architecture, ZTNA, SSE and SASE;
- network, cloud, platform, workload and end-user device security, physical security and media;
- data security, encryption, tokenization, key management, PKI, cryptographic agility and
  post-quantum migration; privacy engineering;
- application, API, browser and messaging security architecture; operational technology, stores and
  IoT; third-party, SaaS and acquisition security; security architecture for AI systems;
- cyber resilience and recovery architecture; security governance, compliance as code, regulation;
  security metrics, maturity and roadmaps.

**Out of scope** (covered by sibling books and cross-referenced after this book's own treatment):

- secure coding, security testing, the software supply chain, CI/CD and IaC security, product
  vulnerability management and disclosure — *Secure Software Delivery Handbook*;
- security operations, detection engineering, threat hunting, incident response, forensics, crisis
  management and regulatory incident notification — *Detection and Incident Response Handbook*;
- enterprise risk, capability and portfolio management in general — *Enterprise Architecture
  Handbook*; one solution's design documents — *Solutions Architecture Handbook*; one system's
  internal structure — *Software Architecture Handbook*;
- product-specific configuration and certification syllabi.

## 5. Editorial stance

- **Vendor-neutral.** Products, tools and cloud providers appear only as labelled examples.
- **Framework-neutral.** Frameworks are sources of practice to tailor; no certification syllabus is
  reproduced.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision
  trade-off.
- **Deeper, not repeated.** A topic the architecture trilogy already covers is treated here in more
  depth, from the security architect's perspective first; a linked note then points to the section
  of the EA, SA or SwA handbook. A cross-reference never stands alone. Back-links from the
  architecture books are added in their next review edition.
- **Evidence over assertion.** No invented sources, measurements or validation claims. Standards
  and regulations are cited with the edition checked at writing time.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices A–H and references. The full outline is
in [`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Foundations and practice | 1–5 | What is security architecture, how is it practised, and how do risks become controls? |
| II — Identity and trust | 6–10 | Who and what may act, with which assurance, and how is trust decided? |
| III — Protecting infrastructure and data | 11–16 | How are networks, clouds, platforms, data, keys and personal data protected? |
| IV — Applications, ecosystems and emerging domains | 17–20 | How are applications, stores, suppliers and AI systems secured? |
| V — Resilience, governance and assurance | 21–23 | How does the organization recover, comply, measure and improve? |

Measured on the architecture trilogy on 2026-12-11 (EA 23 chapters, mean 6,666 words; SwA 25
chapters, mean 7,611 words), the target is 6,500–7,500 words per chapter (never under 6,200), 7 H2
sections per chapter (five content sections, a worked example and further reading), 4–5 units per
section of 250–330 words each, 6–8 tables of at most five columns, 5–7 figures and about 15
callouts. Every unit follows *Definition · Purpose · Why it is needed · What it includes*, with an
*Example* on the reference scenario; every section closes with a *Common Pitfall* and a
*Decision & Trade-off*; every worked example has *Context and constraints · Alternatives considered
· Outcome · Failure scenario* and a *Review Checklist*.

Figures are drawn with DiagramForge once the shared diagram renderer is available to books; until
then chapters are written with figure placeholders tracked in the pull request, so that no book
keeps its own copy of a renderer.

## 7. Reference scenario

The fictitious **mid-size omnichannel retailer** of the architecture trilogy, unnamed in the books:
about 150 applications, 180 stores, a web storefront and marketplaces, the online checkout of SA and
SwA (500 orders per second at peak, 1,500 in the annual sale), a primary cloud provider with a
data-centre exit, the acquisition of a regional competitor with 40 stores, an operational-resilience
regulation and generative AI in customer service.

The security facts already published are inherited: six important business services with impact
tolerances (EA 15.6: online ordering 4 h, store sales 2 h with offline tills), 142 controls with 61%
automated evidence, eight shared security services, PCI DSS scope reduced by tokenization, and three
workforce directories consolidated into one (EA 15). New security facts are fixed in a canonical
table in Appendix A before each chapter uses them, so that worked examples stay consistent and can
become DocForge cases.

## 8. Sources

Sources come from the owner's reference library, which is strong on application, API and identity
security, zero trust, cryptography and policy as code, and from public standards (NIST, ISO/IEC,
CIS, OWASP, CISA, ENISA, IEC, PCI SSC, MITRE) and regulations; they are recorded per chapter in
[`outline.md`](outline.md). Only current editions are cited, each edition is checked before
citation, and every source requires a rights check before any quotation or figure is reused.

## 9. Owner decisions

| Date | Decision | Evidence |
| --- | --- | --- |
| 2026-12-11 | After Gate 3, each chapter, front-matter, back-matter and appendix pull request is squash-merged by the implementer once its CI is green, without a separate approval per pull request. The owner reviews the book on `main` and asks for changes. Gates, releases and catalog changes still need the owner's explicit approval. | Owner's answer in the project thread, 2026-12-11 ("Sí por favor que se fusionen"), the same rule as for the Software and Enterprise Architecture handbooks |
