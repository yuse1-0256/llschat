# yuse1-0256 — Developer Portfolio (LLSchat)

Developer portfolio of [yuse1-0256](https://github.com/yuse1-0256), featuring
**LLSchat**, a real-time chat application designed, built and operated from
scratch by one developer.

- **Portfolio site:** https://yuse1-0256.github.io/llschat/
- **Live demo of the software:** https://llschat.sitey.my/

## About the developer

I build and operate web applications end to end: server, real-time transport,
client UI, moderation tooling and deployment. Skills: JavaScript (Node.js and
browser), HTML/CSS, Express, Socket.IO, Service Workers / offline-first
clients, self-hosting, DNS and reverse proxies, performance tuning and
security hardening.

## Featured project: LLSchat

LLSchat is an anonymous, room-based real-time chat / bulletin-board web app.
Anyone can open it in a browser, join a room and post in real time — no
account required. The whole system is written and operated by me as a
non-commercial personal software project, developed continuously with a
public development log on the portfolio page.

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

This repository hosts my developer portfolio page (about the developer,
skills, featured project architecture, API reference summary, engineering
notes and development log) via GitHub Pages. The application source code
itself is not published here.

## Recent development

- 2026-12-26 — Desired room numbers, custom display IDs, quote replies,
  synchronized YouTube watching, faster post display
- 2026-12-25 — Post menu, room-number direct entry only, sized-text wrapping
- 2026-12-24 — Music posting, rich-text editor, offline attachment queue
- 2026-12-22 — Pinned posts, lightweight/offline mode
- 2026-12-19 — Image posting, YouTube/JavaScript embeds, scheduled notices
- 2026-12-18 — Room numbers, admin login/commands, ID transfer, moderators
- 2026-12-16 — Room search sorting

See the portfolio page for the full development log and API summary.
