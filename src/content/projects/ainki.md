---
title: AInki
context: personal
start: 2026-12
repo: https://github.com/locadani/AInki
summary: A self-hosted, multi-user spaced repetition app where cards are made with AI, typed or spoken, and studied with FSRS.
tech: [rust, axum, svelte, typescript, postgresql, docker, google-cloud, github-actions, openai, vitest, playwright, claude-code]
---

Decks with sub-decks, and cards that pair a word with example
sentences, written by a model that checks the word against the sentence. Study uses FSRS
scheduling, and a deck can be exported as an Anki file. For the first version, with a few friends as
users, every user is assigned a monthly budget, and the cost of each call to the AI service is
measured and recorded.

A Rust backend in Axum on PostgreSQL and a SvelteKit front end built to static files that the server serves. Playwright covers the browser.

Live at [locadani.github.io/ainki](/ainki).
