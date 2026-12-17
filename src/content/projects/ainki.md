---
title: AInki
context: personal
start: 2026-12
repo: https://github.com/locadani/AInki
summary: A self-hosted, multi-user spaced repetition app where cards are made with AI, typed or spoken, and studied with FSRS.
tech: [rust, axum, svelte, typescript, postgresql, docker, google-cloud, github-actions, openai, vitest, playwright, claude-code]
imageCaptions: false
images:
  - src: ./ainki-architecture.png
    alt: Diagram of the AInki architecture, showing the phone sending HTTPS requests to a Rust server on Google Cloud Run, where the web layer calls a core layer with no HTTP that reads and writes PostgreSQL and calls the OpenAI API after checking the user's AI limit, with GitHub Actions deploying it and Terraform owning the cloud setup.
  - src: ./ainki-decks.png
    alt: The Decks screen on a phone, listing English, German, Italian, Spanish and Turkish decks with their counts of new, learning and due cards.
  - src: ./ainki-deck.png
    alt: The Turkish deck, with a search box, the list of its cards with their translations, and a Study button.
  - src: ./ainki-add.png
    alt: The screen for adding a card with AI to the Turkish deck, with a Word field and an optional Sentence field.
  - src: ./ainki-check-cards.png
    alt: The check screen for a card made by the AI from the Turkish word "arkadaş" and a sentence, showing the translation "friend" and an explanation that splits the example sentence into its endings, with Edit, Regenerate and Save 2 cards buttons.
  - src: ./ainki-study-question.png
    alt: Studying the Turkish deck, with the word "arkadaş" shown and a Show answer button.
  - src: ./ainki-study-answer.png
    alt: The answer to a Turkish card, with the translation and the explanation shown, and the Again, Hard, Good and Easy buttons showing when the card would come back.
---

Decks with sub-decks, and cards that pair a word with example
sentences, written by a model that checks the word against the sentence. Study uses FSRS
scheduling, and a deck can be exported as an Anki file. For the first version, with a few friends as
users, every user is assigned a monthly budget, and the cost of each call to the AI service is
measured and recorded.

A Rust backend in Axum on PostgreSQL and a SvelteKit front end built to static files that the server serves. Playwright covers the browser.

Live at [locadani.github.io/ainki](/ainki).
