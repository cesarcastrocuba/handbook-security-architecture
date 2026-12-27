---
book: security-architecture-handbook
book_commit: 327656a1d771840974621bd6dfb2b4d1b6adca96
subject:
  kind: chapter
  source: manuscript/chapters/ch12-cloud-security-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Security Architecture Handbook: chapter 12, Cloud Security Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Permissions are the new perimeter.

Cloud security architecture. Most cloud incidents happen on the customer's side of shared
responsibility, so those duties must be mapped and assigned.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch12-landscape-light.svg`)
- card: ch12
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, a review checklist: responsibilities mapped per
service, isolated accounts with protected logs, and preventive organization policies. In short,
build security into the landing zone. The key ideas: permissions are the perimeter, so production
changes flow through pipelines, and sovereignty needs key control and a tested exit. Six sections
cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 12.3); the answer in Appendix I
- screen: *Why are permissions the cloud perimeter? @permissions | Answer: changes go through
  pipelines; people read only, and elevate just in time @pipelines | More questions in the chapter
  review @more

A question from the chapter review: why are permissions the cloud perimeter? Think about it. An
identity with the right permissions can read any data and disable any control, from anywhere. So
changes flow through pipelines, people read only, and elevation is just in time. The chapter review
has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: security guardrails for the first migration wave @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example makes guardrails part of the first migration wave, with
policies every migrated workload inherits. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Security Architecture Handbook.
