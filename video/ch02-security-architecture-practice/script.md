---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch02-security-architecture-practice.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 2, The Security Architecture Practice

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: A mandate, a catalog, a design authority.

The security architecture practice. A practice without a mandate negotiates its authority in every
project; a charter and a service catalog fix that.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch2-landscape-light.svg`)
- card: ch2
- reveal: main @tiers | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the tiers of engagement: what triggers each tier and
how much time it gets, down to a self service checklist. In short, the practice keeps the
architecture current as designs, teams and threats change. The key ideas: federate through domain
architects and security champions, engage early in proportion to risk, and record each accepted
compromise as debt. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 2.4); the answer in Appendix I
- screen: *Separate security design authority, or combined with architecture? @separate | Answer:
  separate for a strong security function; combined for an integrated practice @strong | More
  questions in the chapter review @more

A question from the chapter review: when is a separate security design authority better than a
combined one? Think about it. A separate authority suits a strong, separate security function, but
teams face double reviews. A combined one gives one review and joint tradeoffs, if it has security
depth. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: standing up the practice after an acquisition @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example federates the practice after the retailer acquires a
competitor with no security architects. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
