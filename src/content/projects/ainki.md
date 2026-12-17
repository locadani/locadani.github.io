---
title: AInki
context: personal
start: 2026-12
repo: https://github.com/locadani/AInki
summary: A self-hosted, multi-user spaced repetition app where cards are made with AI, typed or spoken, and studied with FSRS. Unlike the desktop app, it is reachable from anywhere with an internet connection.
tech: [rust, axum, svelte, typescript, postgresql, docker, google-cloud, github-actions, openai, vitest, playwright, claude-code]
---

The rebuild of my Anki uploader, after it showed where the setup falls short: it only works
while the desktop app is open, it is single-user, and a word is easier to remember with an
example sentence than alone.

Invite-only accounts, decks with sub-decks, and cards that pair a word with example
sentences, written by a model that checks the word against the sentence. Study uses FSRS
scheduling, and a deck can be exported as an Anki file. Every AI call is checked against the
user's limit first and recorded with its cost afterwards, so spending is measured and capped
per user. In English, Italian, German and Turkish.

A Rust backend in Axum on PostgreSQL, where the core rules never depend on the web layer,
and a SvelteKit front end built to static files that the server serves. API tests run against
a real database, and Playwright covers the browser.

Live at [locadani.github.io/ainki](/ainki).
