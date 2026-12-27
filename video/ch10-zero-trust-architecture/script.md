---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch10-zero-trust-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 10, Zero Trust Architecture in Depth

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Separate the decision from its enforcement.

Zero trust architecture in depth. Zero trust separates the roles that decide, enforce and inform
access, even when one product plays several.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch10-landscape-light.svg`)
- card: ch10
- reveal: main @device | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, how each device class proves its identity and
posture, and the access it gets, from managed laptops to shared devices. In short, one logical
decision service fed by explicit signals, with enforcement close to each resource. The key ideas:
zero trust comes through many small changes, and a valid user on a compromised device is still a
compromised session. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 10.3); the answer in Appendix I
- screen: *How to admit devices that cannot be fully managed? @devices | Answer: browser isolation,
  a portal, or app protection; never privileged access @isolation | More questions in the chapter
  review @more

A question from the chapter review: how do you admit devices that cannot be fully managed? Think
about it. Through browser isolation or a portal, which leave no data at rest, or application
protection on personal phones. Privileged and payment access still need managed devices. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: zero trust access for store and warehouse staff @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example gives store staff zero trust access, with a certificate on
each shared handheld and a badge tap per shift. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
