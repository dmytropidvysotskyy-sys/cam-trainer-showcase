# CAM Trainer

**A custom exam-prep platform for a truck driver taking the CAM (Code 95) exam in a language he barely speaks. Built end to end with [Claude Code](https://claude.com/claude-code).**

> This repository is a showcase. The source code is private.

<p align="center">
  <img src="screenshots/02-translation.jpg" width="230" alt="Question in Portuguese with one-tap translation">
  <img src="screenshots/03-explanation.jpg" width="230" alt="Instant feedback with an explanation">
  <img src="screenshots/04-exam.jpg" width="230" alt="Exam simulator with a 120-minute timer">
</p>

## The story

A client reached out with a simple problem. He was preparing for the **CAM exam**, the Code 95 certificate for professional truck drivers in Portugal. The exam is in Portuguese, a language he doesn't speak well.

Ready-made prep platforms existed, but none of them fit. The biggest pain: every unclear question meant switching tabs, pasting it into a translator and coming back. Hundreds of times.

The best solution was clear: a custom platform built around exactly how he studies.

## What it does

- **Portuguese first, translation in one tap.** Questions stay in Portuguese, like the real exam. The translation of the question and every option appears right inside the test.
- **Instant feedback.** After every answer: right or wrong, the correct option and a short explanation of *why*, even when the answer was correct.
- **597 questions** from the official IMT question bank, with answers verified against the client's own prep materials.
- **10 practice tests and 11 topics.** Fixed order, so progress is easy to follow. Every test and topic remembers where you stopped.
- **Exam simulator.** 60 random questions, a 120-minute timer and the real pass mark (36 of 60).
- **Smart mistakes review.** A wrong answer goes to "My mistakes" and leaves only after 2 correct answers in a row.
- **Saved questions** with the answer, translation and explanation.
- **Glossary of 427 key terms**, each with pronunciation and links to the questions where it appears.
- **Text-to-speech** in Portuguese for every question.
- **Installs on the phone and works offline** (PWA). Updates itself automatically.
- **Sync between phone and laptop** with an 8-character code. No account, no password, and progress from several devices is merged, never overwritten.

## Screenshots

| Home | Translation | Explanation | Exam |
|---|---|---|---|
| <img src="screenshots/01-home.jpg" width="190"> | <img src="screenshots/02-translation.jpg" width="190"> | <img src="screenshots/03-explanation.jpg" width="190"> | <img src="screenshots/04-exam.jpg" width="190"> |

| Result | My mistakes | Glossary | Sync |
|---|---|---|---|
| <img src="screenshots/05-result.jpg" width="190"> | <img src="screenshots/06-mistakes.jpg" width="190"> | <img src="screenshots/07-glossary.jpg" width="190"> | <img src="screenshots/08-sync.jpg" width="190"> |

The interface is in the client's native language (Ukrainian), the exam content stays in Portuguese.

## How it was built with Claude Code

The whole project, from raw PDFs to a live app, was built in a few days with Claude Code as the development partner:

1. **Question bank.** Parsed the official IMT question PDFs into structured data (690 questions, duplicates detected and merged).
2. **Answer pipeline.** An OCR pipeline (Windows OCR plus color detection of the marked answer) read 600 screenshots of the client's study materials and matched every one to the official questions with fuzzy text matching. Validated against a manually checked test: 60 of 60.
3. **Content.** Translations and plain-language explanations for all 597 questions, topic classification and a 427-term glossary.
4. **App.** A mobile-first PWA in plain HTML, CSS and JavaScript, with offline caching and automatic updates.
5. **Sync.** A serverless function where each device writes only its own document, and the app merges them: answers are combined from all devices, the newest change wins for saved items and positions.
6. **Shipping on a budget.** Hosted on Netlify's free plan: changes are tested on free preview deploys first and published to production in batches.

## Architecture

```mermaid
flowchart LR
    subgraph Data pipeline
        PDF[Official IMT PDFs] --> Parse[Parser]
        Shots[Screenshots of study materials] --> OCR[OCR and answer detection]
        Parse --> Match[Fuzzy matching]
        OCR --> Match
        Match --> Content[Questions, translations, explanations, glossary]
    end
    Content --> App[PWA: tests, topics, exam, mistakes, glossary]
    App <--> Sync[Serverless sync: Netlify Functions + Blobs]
    Phone[Phone] --- App
    Laptop[Laptop] --- App
```

## Tech stack

- HTML, CSS, vanilla JavaScript, Progressive Web App (service worker, manifest)
- Web Speech API for Portuguese pronunciation
- Netlify hosting, Netlify Functions and Netlify Blobs for sync
- PowerShell and C# for the OCR and matching pipeline, Python for PDF parsing
- Claude Code for development end to end

## In numbers

| | |
|---|---|
| Questions | 597 |
| Practice tests | 10 |
| Topics | 11 |
| Glossary terms | 427 |
| Screenshots processed automatically | 600 |
| Answer matching accuracy on the validation test | 60 / 60 |

## Contact

Interested in a similar custom learning platform? Reach out via LinkedIn.

---

© 2026. All rights reserved. The source code is private and not licensed for reuse.
