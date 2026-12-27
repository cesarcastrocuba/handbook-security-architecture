---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch08-customer-and-partner-identity.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 8, Customer and Partner Identity

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: One identity per customer, across channels.

Customer and partner identity. It shares protocols with workforce identity, but differs in scale,
user experience, privacy obligations and threats.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch8-landscape-light.svg`)
- card: ch8
- reveal: main @example | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the worked example: merging over a million customer
accounts after an acquisition, many with emails that already existed. In short, one identity per
customer, defended against automated attacks with layered controls. The key ideas: consent is
versioned data, partners are governed as organizations, and recovery is designed as carefully as
sign in. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 8.4); the answer in Appendix I
- screen: *Delegated or central administration of partner users? @delegated | Answer: delegated
  within ceilings for many partners; central for a few sensitive ones @ceilings | More questions in
  the chapter review @more

A question from the chapter review: when is delegated administration of partner users better than
central? Think about it. When there are many partners with their own staff: delegation within
ceilings scales, if partner administrators are protected. Central administration suits a few
sensitive partners. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: merging customer accounts after the acquisition @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example merges the acquired accounts, wrapping every old password hash
in a modern algorithm on day one. Then practice the chapter with its flashcards, quiz, mind map and
guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
