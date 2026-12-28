---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch06-identity-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 6, Identity Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Identity as a designed fabric.

Identity architecture. Directories, identity providers, governance tools and protocols form a fabric
that should be designed on purpose, not grown application by application.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch6-landscape-light.svg`)
- card: ch6
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: the identity fabric,
authentication assurance, federation, sessions and tokens, and the identity attack surface. In
short, one authoritative source per population, and few providers. The key ideas: authentication
strength follows transaction risk, with passkeys where risk is high, and token design limits how
long a stolen credential works.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 6.3); the answer in Appendix I
- screen: *Why exchange the token at each hop? @token | Answer: least privilege per hop; a replayed
  token reaches less @least | More questions in the chapter review @more

A question from the chapter review: why exchange the token at each hop instead of passing the
original along? Think about it. A compromised service can replay the original token anywhere it is
accepted. Exchange at each hop gives least privilege and a clear audit trail, at the cost of more
calls. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: consolidating three workforce directories @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example consolidates three workforce directories, with human resources
as the single source for employees. Then practice the chapter with its flashcards, quiz, mind map
and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
