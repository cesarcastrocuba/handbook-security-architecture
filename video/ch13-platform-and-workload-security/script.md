---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch13-platform-and-workload-security.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 13, Platform and Workload Security

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Replace workloads instead of patching them.

Platform and workload security. Hardening shrinks the attack surface, and immutable infrastructure
keeps it small by replacing systems instead of changing them.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch13-landscape-light.svg`)
- card: ch13
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway in five parts, from hardened images
and cluster policy to confidential computing and devices. In short, build from hardened, minimal
images and replace them instead of patching. The key ideas: container defaults are permissive, and
confidential computing protects data in use at the cost of attestation. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 13.2); the answer in Appendix I
- screen: *Namespace, dedicated node pool, or dedicated cluster? @namespace | Answer: node pool for
  higher sensitivity; cluster for regulated scope @regulated | More questions in the chapter review
  @more

A question from the chapter review: when is a namespace not enough for a sensitive workload? Think
about it. A dedicated node pool fits higher sensitivity, with separate kernels but a shared control
plane. A dedicated cluster fits regulated scope, like card data, with the strongest isolation. The
chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a hardened runtime for the checkout platform @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example hardens the checkout runtime in stages, with base images
rebuilt weekly and only signed images admitted. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
