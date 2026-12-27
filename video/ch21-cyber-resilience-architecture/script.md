---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch21-cyber-resilience-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 21, Cyber Resilience Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Design as if attackers are already inside.

Cyber resilience architecture. The stance is to assume breach, and to design each component as if
its neighbors, network or administrators may be compromised.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch21-landscape-light.svg`)
- card: ch21
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway in five parts, from assuming breach
to rebuilding the minimum viable company. In short, limit the blast radius of any identity, system
or site. The key ideas: recovery needs a separate identity and a clean place to restore, and
untested resilience is only a hypothesis. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 21.2); the answer in Appendix I
- screen: *What does a recovery vault give that immutable backups do not? @vault | Answer: it
  survives a full compromise of production @survives | More questions in the chapter review @more

A question from the chapter review: what does a recovery vault give that immutable backups do not?
Think about it. Immutable backups cost less but share infrastructure with production. A vault with
its own identity survives a full compromise of production, at a cost. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a cyber recovery vault @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example builds a recovery vault in a separate cloud organization, run
by four custodians with hardware keys. Then practice the chapter with its flashcards, quiz, mind map
and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
