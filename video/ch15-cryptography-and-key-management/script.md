---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch15-cryptography-and-key-management.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 15, Cryptography and Key Management

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: You cannot manage cryptography you cannot see.

Cryptography and key management. You cannot manage cryptography you cannot see; an inventory and
crypto agility make change possible.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch15-landscape-light.svg`)
- card: ch15
- reveal: main @teams | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, a choice: how teams consume cryptography. Approved
libraries, paved road wrappers, or cryptography as a service. In short, cryptography is only as
strong as the protection of its keys. The key ideas: key management decides where keys live and how
they rotate, and hybrid key exchange starts the quantum safe move now. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 15.6); the answer in Appendix I
- screen: *Why did older handhelds fail after hybrid key exchange? @handhelds | Answer: larger key
  shares split the greeting; a device lab and canary stores followed @greeting | More questions in
  the chapter review @more

A question from the chapter review: why did older handhelds fail after hybrid key exchange? Think
about it. One model could not handle a client greeting split across packets by the larger keys. The
team added a device lab to the change process and rolled out through canary stores. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a post quantum migration plan @example | Practice: flashcards, quiz, mind
  map, guided tour @practice | *Study this book @study

To see it applied, the worked example plans the post quantum move in phases ordered by risk,
starting with the inventory and public services. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
