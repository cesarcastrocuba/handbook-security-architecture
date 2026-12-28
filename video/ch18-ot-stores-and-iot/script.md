---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch18-ot-stores-and-iot.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 18, Operational Technology, Stores and IoT

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Cyber-physical systems are their own estate.

Operational technology, stores and connected devices. They are in every store, distribution center
and vehicle, and knowing the estate comes first.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch18-landscape-light.svg`)
- card: ch18
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: cyber physical systems,
zones and conduits, payment terminals, device lifecycle, and safety. In short, treat these systems
as a distinct estate with their own owners and risks. The key ideas: the central control is zones
joined by controlled conduits, and security must never undermine safety.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 18.2); the answer in Appendix I
- screen: *One way gateway, or brokered two way flows? @gateway | Answer: one way when only
  monitoring data leaves the zone @monitoring | More questions in the chapter review @more

A question from the chapter review: when does a critical zone need a one way gateway? Think about
it. When only monitoring data must leave the zone: it gives strong assurance but no commands in.
Brokered two way flows are needed when operations send orders in. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: securing warehouse automation @example | Practice: flashcards, quiz, mind
  map, guided tour @practice | *Study this book @study

To see it applied, the worked example secures warehouse automation with zones and conduits, and
higher security levels for the sorter. Then practice the chapter with its flashcards, quiz, mind map
and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
