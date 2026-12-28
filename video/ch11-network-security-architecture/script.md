---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch11-network-security-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 11, Network Security Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Segment by risk, authenticate every link.

Network security architecture. Segmentation limits the spread of compromise, shrinks regulatory
scope and makes traffic visible.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch11-landscape-light.svg`)
- card: ch11
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: segmentation, secure
connectivity and service mesh, edge protection, domains and email, and egress control. In short,
segment by risk and function, and encrypt every link. The key ideas: every link is an attack path,
domains and email are part of your identity, and outbound traffic goes only where needed.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 11.2); the answer in Appendix I
- screen: *Why partner interfaces rather than a network tunnel? @partner | Answer: narrow access and
  clear attribution @narrow | More questions in the chapter review @more

A question from the chapter review: why connect a partner through interfaces rather than a network
tunnel? Think about it. Interfaces give narrow access and clear attribution, though both sides must
build them. A tunnel is quick, but a compromised partner reaches internal networks, so it is never
the default. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: segmenting the cardholder data environment @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example segments the cardholder data environment, moving the acquired
stores onto the standard site template. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
