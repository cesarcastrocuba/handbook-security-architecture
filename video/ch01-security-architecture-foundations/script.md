---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch01-security-architecture-foundations.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 1, Security Architecture Foundations

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Treat security as an architecture.

Security architecture foundations. Security architecture is not products, policies or operations; it
describes security services and controls independently of any product.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch1-landscape-light.svg`)
- card: ch1
- reveal: main @function | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, where the security function sits: inside the
architecture practice, inside security, or with dual reporting when both are mature. In short, it
replaces controls grown one audit at a time with deliberate design. The key ideas: security exists
at enterprise, solution and software level, failures cluster at the seams, and threats,
vulnerabilities and controls combine into risk. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 1.6); the answer in Appendix I
- screen: *Why were the customer service tools left out of the first scope? @tools | Answer: they
  were not critical, but their data was sensitive @critical | More questions in the chapter review
  @more

A question from the chapter review: why were the retailer's customer service tools left out of the
first scope? Think about it. Scoping used business criticality only, and those tools supported no
important service, though their data was sensitive. Data sensitivity became a second criterion. The
chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: scoping security architecture for the retailer @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example scopes a retailer's security architecture by its six important
business services, not by a framework gap assessment. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
