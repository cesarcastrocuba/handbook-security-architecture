---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch04-security-risk-engineering.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 4, Security Risk Engineering

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Controls chosen by the risks they treat.

Security risk engineering. A risk based architecture places controls by the risks they treat, not by
a checklist or a product catalog.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch4-landscape-light.svg`)
- card: ch4
- reveal: main @factors | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the factors that break risk into quantities, like
how often attackers act and what a loss costs, each estimated from evidence. In short, connect risk
to the architecture by scenario, and quantify the big decisions. The key ideas: threat modeling
works at estate level, attack paths lead to the assets that matter, and every treatment has an owner
and an expiry. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 4.2); the answer in Appendix I
- screen: *Where is quantitative risk analysis worth its effort? @quantitative | Answer: for the top
  scenarios and large decisions @scenarios | More questions in the chapter review @more

A question from the chapter review: where is quantitative risk analysis worth its effort? Think
about it. For the top scenarios and large decisions, such as big investments or insurance. Ratings
can rank risks, but only numbers can size them against the cost of controls. The chapter review has
more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: quantifying ransomware risk for store operations @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example prices ransomware in the retailer's stores, with estimates
from operations, finance and the insurer. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
