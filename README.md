# LLSchat — Developer Documentation

Documentation repository for **LLSchat**, a real-time chat application designed,
built and operated from scratch by [yuse1-0256](https://github.com/yuse1-0256).

- **Live app:** https://llschat.sitey.my/
- **Developer documentation:** https://yuse1-0256.github.io/llschat/

## About the software

LLSchat is an anonymous, room-based real-time chat / bulletin-board web app.
Anyone can open it in a browser, join a room and post in real time — no account
required. The whole system (server, client UI, moderation tooling, deployment)
is written and operated by one developer as a non-commercial personal project.

## Tech stack

- **Runtime:** Node.js (single process)
- **Server:** Express + Node `http` server
- **Real-time transport:** Socket.IO (WebSocket)
- **Client:** Vanilla HTML / CSS / JavaScript, mobile-first, Service Worker
  for offline support
- **Storage:** JSON files + `uploads/` for image/audio attachments
- **Hosting:** Self-hosted PC, published via Tailscale Funnel behind a
  Cloudflare Pages proxy

## What this repository contains

This repository hosts the project's developer documentation page (architecture,
API reference summary, engineering notes and changelog) via GitHub Pages.
The application source code itself is not published here.

## Recent development

- 2026-12-25 — Post menu, room-number direct entry only, sized-text wrapping
- 2026-12-24 — Music posting, rich-text editor, offline attachment queue
- 2026-12-22 — Pinned posts, lightweight/offline mode
- 2026-12-19 — Image posting, YouTube/JavaScript embeds, scheduled notices
- 2026-12-18 — Room numbers, admin login/commands, ID transfer, moderators
- 2026-12-16 — Room search sorting

See the documentation page for the full changelog and API summary.
