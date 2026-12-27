---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch16-privacy-engineering-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 16, Privacy Engineering Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Model privacy threats beside security threats.

Privacy engineering architecture. A privacy threat model also asks how the system, working as
designed, could harm the people in it.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch16-landscape-light.svg`)
- card: ch16
- reveal: main @categories | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the seven categories of privacy threat, each with a
retail example and a typical mitigation. In short, model privacy threats alongside security threats.
The key ideas: honoring rights for millions of customers is an architecture problem, and deletion
fails silently in copies, logs and backups. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 16.4); the answer in Appendix I
- screen: *When is crypto shredding the better way to delete? @shredding | Answer: for immutable
  stores, streams and archives, with keys per person @immutable | More questions in the chapter
  review @more

A question from the chapter review: when is crypto shredding the better way to delete? Think about
it. For immutable stores, event streams and archives, where it deletes without rewriting, if each
person has a key from the start. Hard deletion and anonymization fit other data. The chapter review
has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: deletion across a hundred and fifty applications @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example orchestrates erasure across a hundred and fifty applications
from one privacy request service. Then practice the chapter with its flashcards, quiz, mind map and
guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
