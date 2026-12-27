---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch05-security-requirements-and-control-design.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 5, Security Requirements and Control Design

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Testable requirements, layered controls.

Security requirements and control design. Good requirements come from business attributes, risk
scenarios and obligations, written to be designed, tested and traced.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch5-landscape-light.svg`)
- card: ch5
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway in five parts, from deriving
requirements to proving that each control works. In short, derive testable requirements, then design
the controls that meet them. The key ideas: layer controls so one failure is not total failure, map
one control framework to every obligation, and test that controls work. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 5.2); the answer in Appendix I
- screen: *Shared platform, each application, or both? @platform | Answer: application if specific,
  platform if common, both for high value @specific | More questions in the chapter review @more

A question from the chapter review: should a common control sit in a platform, in each application,
or both? Think about it. In each application when it is specific; in a shared platform when it is
common, with one set of evidence; and in both for high value assets. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: one control set for three obligations @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example maps payment card, European cybersecurity and management
system obligations to one set of controls. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
