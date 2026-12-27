---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch07-authorization-and-access-governance.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 7, Authorization and Access Governance

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Fit the model to the permission problem.

Authorization and access governance. Authorization can follow role, attribute, relationship or
scope; each fits a different problem, and most estates need several.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch7-landscape-light.svg`)
- card: ch7
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, a review checklist: models chosen per domain,
explainable decisions, shared policies tested as code, and object checks in the owning service. In
short, drive access from authoritative lifecycle events. The key ideas: remove standing privilege in
favor of elevation just in time, and give each third party a sponsor and an end date. Six sections
cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 7.4); the answer in Appendix I
- screen: *Standing privilege, or elevation just in time? @standing | Answer: standing accounts are
  permanent targets; activate just in time @permanent | More questions in the chapter review @more

A question from the chapter review: standing privileged accounts, or elevation just in time? Think
about it. Standing accounts are simple for tiny teams, but each one is a permanent target.
Activation just in time removes them, if the service is fast and resilient; approval and recording
add control. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: removing standing privilege from store systems @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example removes standing administrator rights from store systems after
finding thousands of paths to full control. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
