---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch03-security-frameworks-and-reference-architectures.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 3, Security Frameworks and Reference Architectures

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Give each framework one job.

Security frameworks and reference architectures. Each framework gets one job: derive security from
business attributes, state outcomes, run the management system, or harden.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch3-landscape-light.svg`)
- card: ch3
- reveal: main @groups | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the implementation groups of the control set, from
essential cyber hygiene for every organization to more safeguards for larger ones. In short, no
architect starts from a blank page; each framework answers a different question. The key ideas: an
outcome framework states what to achieve, not how, and prescriptive benchmarks say what to
configure. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 3.4); the answer in Appendix I
- screen: *Adopt public hardening benchmarks, or write your own standards? @benchmarks | Answer:
  adopt benchmarks for common technologies, with a deviation register @common | More questions in
  the chapter review @more

A question from the chapter review: when should you adopt public hardening benchmarks rather than
write your own standards? Think about it. When the technologies are common and scanners support the
benchmarks: fast, recognized and testable, with governed deviations. Internal standards suit unusual
technologies. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a target profile for important business services @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example sets a target profile for each important service, and the
first draft costs three times the budget. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
