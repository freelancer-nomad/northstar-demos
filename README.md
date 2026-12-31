# Northstar AI — Solutions Catalog

Interactive product demos for **Northstar AI**, a fictional AI automation SaaS brand used to pitch real AI engineering and automation services to prospective clients. Every demo runs entirely client-side with realistic fictional sample data — nothing to install, no backend, no signup.

**[Open the catalog](index.html)** to browse all solutions, or jump straight to one:

| Solution | Description |
|---|---|
| [Intelligent Document Processing](documents/index.html) | AI reads invoices, purchase orders and receipts, extracts every field, and routes them for human approval. |
| [Email & Workflow Automation](email/index.html) | AI agents classify inbound email, extract details, and draft replies for human approval. |
| [Customer Support Assistant](support/index.html) | A RAG-style agent answers customer questions from a knowledge base, with sources cited and human escalation. |
| [Sales Lead Qualification](sales/index.html) | AI agents enrich, score and route inbound leads to the right rep, with the full agent pipeline visible. |
| [Meeting Notes & Action Items](meetings/index.html) | AI transcribes calls, summarises decisions, and extracts action items with owners and due dates. |

## Running locally

These are static HTML files with no build step. Either:

- Open any `index.html` directly in a browser, or
- Serve the folder locally, e.g. `npx serve .` or `python -m http.server`, then visit `http://localhost:<port>`.

## Hosting

This repo is published for free via **GitHub Pages** from the `main` branch root — see the repository's "Settings → Pages" for the live URL once enabled.

## Notes

- All data shown (companies, people, emails, numbers) is fictional and for illustration only.
- Nothing in these demos sends real email, moves real money, or calls a real AI model — all "AI" behaviour is simulated client-side for demonstration purposes.
