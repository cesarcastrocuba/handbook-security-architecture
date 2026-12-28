---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch23-measuring-and-evolving-security-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 23, Measuring and Evolving Security Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Measure real risk, then evolve.

Measuring and evolving security architecture. Measurement makes it a managed discipline, if measures
reflect real risk and drive the right behavior.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch23-landscape-light.svg`)
- card: ch23
- reveal: main @measure | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, four kinds of measure, each answering a different
question; a balanced set uses all of them. In short, turn priorities into a funded roadmap argued in
business terms. The key ideas: maturity scores guide investment when used well, and legacy security
is retired deliberately, watching its remaining use. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 23.4); the answer in Appendix I
- screen: *Gradual migration, or a hard cut over? @gradual | Answer: gradual when usage is
  widespread or uncertain @widespread | More questions in the chapter review @more

A question from the chapter review: gradual migration or a hard cut over, to retire a legacy
control? Think about it. Gradual, with usage monitoring, when usage is widespread or uncertain, at
the cost of dual running. A hard cut over saves quickly when usage is small and known. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a three year security architecture roadmap @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example builds a three year roadmap of fourteen initiatives in five
themes, led by risk. Then practice the chapter with its flashcards, quiz, mind map and guided tour,
then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
