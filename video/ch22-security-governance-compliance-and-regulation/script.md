---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch22-security-governance-compliance-and-regulation.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 22, Security Governance, Compliance and Regulation

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Short policies, testable standards.

Security governance, compliance and regulation. Policies state what is required, standards say how,
and procedures say who does what.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch22-landscape-light.svg`)
- card: ch22
- reveal: main @standards | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, where standards live: in a document system, in a
repository with versioned text and checks, or in a compliance platform. In short, write short
policies and testable standards with owners. The key ideas: compliance as code produces evidence as
a byproduct, exceptions are deliberate decisions, and board reports help directors decide. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 22.2); the answer in Appendix I
- screen: *Why map new regulation into the control framework? @regulation | Answer: it reuses
  controls and evidence @reuses | More questions in the chapter review @more

A question from the chapter review: why map new regulation into the control framework? Think about
it. Most regulation overlaps existing frameworks, so mapping reuses controls and evidence. A program
per regulation duplicates them. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: one evidence model for three regimes @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example builds one evidence model with controls as data, so each audit
draws on the same evidence. Then practice the chapter with its flashcards, quiz, mind map and guided
tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
