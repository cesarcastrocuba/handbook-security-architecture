---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: overview
language: en
target_seconds: 120
voice: owner-clone
status: approved
---

# Security Architecture Handbook: overview

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned.

## 1. Title

- layout: title
- visual: "Security Architecture Handbook" and the catalog summary, in the book's theme
- source: Introduction, Purpose (second paragraph)

Most organizations do not lack security products. They lack a design that says which risks those
products treat, where each control sits, and what happens when one of them fails.

## 2. Purpose

- layout: statement
- visual: three steps appear one by one: business risks, security services and controls, evidence
- source: Introduction, Purpose
- screen: Business risks @risks | Services and controls @controls | Evidence @evidence

The Security Architecture Handbook traces security from the business risks, through the services
and controls that treat them, to the evidence that shows they work. It is a practitioner reference
for designing security as one coherent architecture.

## 3. Three books, three questions

- layout: diagram
- visual: three columns, security architecture, secure software delivery, detection and response,
  each with its question and time horizon; this book's column is highlighted
- source: Introduction, Security Architecture and the Two Trilogies (The three books of the security
  trilogy table)
- shape: columns
- screen: *Security architecture: which controls, where, and why @controls | Secure software
  delivery: build and ship them @build | Detection and response: detect, contain, recover @detects

It is the first book of a security trilogy. This one decides which controls are needed, where they
sit and why, over months to years. Its siblings build and ship the software that implements them,
and detect, contain and recover when they fail.

## 4. What it covers

- layout: list
- visual: the five parts of the book, each lighting up as it is named
- source: Introduction, Structure of the Handbook (Parts of the handbook table)
- screen: Foundations and practice @foundations | Identity and trust @identity | Infrastructure and
  data @infrastructure | Applications and ecosystems @applications | Resilience and governance
  @resilience

Five parts. Foundations and practice, from risk to controls. Identity and trust, up to zero trust.
Protecting infrastructure and data, keys and privacy. Applications and ecosystems, including stores,
suppliers and artificial intelligence. Then resilience and governance: how to recover, comply,
measure and improve.

## 5. Every chapter, the same anatomy

- layout: diagram
- visual: a decision table becomes a worked example, a review checklist and review questions
- source: Introduction, Structure of the Handbook (chapter anatomy)
- shape: flow
- screen: Decision and tradeoffs @decision | Worked example @worked | Review checklist @checklist |
  Review questions @questions
- caption: Each review question names the section that answers it.

Every chapter has the same anatomy: a decision table with its tradeoffs, a worked example with its
costs and a failure scenario, a review checklist, and review questions, each answered in an
appendix.

## 6. One running example

- layout: diagram
- visual: the retailer: stores, web shop and app, a hundred and fifty applications, six important
  business services
- source: Introduction, Reference Scenario
- shape: boxes
- screen: About 180 stores @stores | Web shop and app @web | 150 applications @applications | Six
  important business services @six
- caption: An acquisition, new regulation, and real attacks test the design.

Examples share one retailer, with about a hundred and eighty stores, a web shop and an app, a
hundred and fifty applications and six important business services. Along the way it acquires a
competitor, faces new regulation, and suffers the attacks that test the design.

## 7. Who it is for

- layout: list
- visual: reader profiles appear as tags
- source: Introduction, Audience and Prerequisites
- screen: Security architects @security | Enterprise, solutions and software architects @enterprise
  | Security leaders @leaders | Engineers, risk and audit @engineers

It is written for security architects, and for the enterprise, solutions and software architects
who own the security of their designs. Security leaders use it to govern, engineers to implement,
and risk and audit professionals to assess.

## 8. Close

- layout: closing
- visual: the handbook's web address and its two sibling books
- source: `book.yaml` (licence, repository); Introduction (the two trilogies)
- screen: Secure Software Delivery Handbook @Delivery | Detection and Incident Response Handbook
  @Detection

The handbook is free to read online, with two siblings: the Secure Software Delivery and the
Detection and Incident Response Handbooks. This voice was generated with artificial intelligence
from my own.
