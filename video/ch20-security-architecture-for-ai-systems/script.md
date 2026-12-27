---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 20, Security Architecture for AI Systems

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Any text the system reads can carry instructions.

Security architecture for artificial intelligence systems. Any text the system reads can carry
instructions, so design it so that following them cannot cause harm.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch20-landscape-light.svg`)
- card: ch20
- reveal: main @example | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the worked example: securing a customer service
assistant that answers order questions, starts returns and offers vouchers. In short, these systems
inherit every software threat and add new ones from language. The key ideas: models and training
data are core assets, and agents that use tools can act, so their authority must be designed. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 1, Section 20.1); the answer in Appendix I
- screen: *Why delegated access rather than a broad service account? @delegated | Answer: the model
  sees only what the user may see @user | More questions in the chapter review @more

A question from the chapter review: why is delegated access safer than a broad service account?
Think about it. With a broad account, any injection exposes everything the account reads. With
access delegated by the user, the model sees only what that user may see. The chapter review has
more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: securing the customer service assistant @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example limits the assistant to four tools, acting with a token from
the customer's own session. Then practice the chapter with its flashcards, quiz, mind map and guided
tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
