---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch19-third-party-and-ecosystem-security.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 19, Third-Party and Ecosystem Security

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Tier third parties by access and dependency.

Third party and ecosystem security. It adds the technical view to procurement: what each third party
can reach, how it connects and what it supplies.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch19-landscape-light.svg`)
- card: ch19
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, a review checklist: third parties inventoried and
tiered by access, data and dependency, connecting with named accounts. In short, spend assurance
effort by tier. The key ideas: many depend on the same few providers, so plan fallbacks and exits,
and an acquisition is the largest onboarding there is. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 1, Section 19.1); the answer in Appendix I
- screen: *Why a supplier gateway with named accounts? @supplier | Answer: narrow, approved and
  recorded access @narrow | More questions in the chapter review @more

A question from the chapter review: why give supplier support staff a gateway with named accounts?
Think about it. A network tunnel is simple for the supplier but gives broad access and weak
visibility. A zero trust gateway gives narrow, approved and recorded access. The chapter review has
more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: day one security for the acquired chain @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example stages detection and logging for the acquired chain before the
deal closes. Then practice the chapter with its flashcards, quiz, mind map and guided tour, then
Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
