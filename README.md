# LLSchat

**LLSchat is a real-time web chat application I built from scratch** — a software development project by [yuse1-0256](https://github.com/yuse1-0256).

- **Live app / demo:** https://llschat.saiga-leaffish.ts.net/
- **Developer page:** https://yuse1-0256.github.io/llschat/
- **Developer:** yuse1-0256 (GitHub)

## About the software

LLSchat is an anonymous, room-based real-time chat / bulletin-board web app.
Anyone can open it in a browser, join a room, and post in real time.
I designed, wrote, and operate the whole thing myself: the server, the
client UI, moderation tooling, and the deployment.

## Tech stack

- **Runtime:** Node.js
- **Server:** Express + Node `http` server
- **Real-time transport:** Socket.IO (WebSocket)
- **Client:** Vanilla HTML / CSS / JavaScript (no framework), mobile-first UI
- **Storage:** JSON files on the server (posts, rooms, stats, accounts)
- **Hosting:** Self-hosted on my own PC, published via Tailscale Funnel
- **Security:** scrypt-hashed admin password, HttpOnly session cookies,
  sandboxed iframes for user JavaScript embeds, server-side image
  validation and metadata stripping

## Features I implemented

- Real-time rooms: public, password-protected, and private rooms
- Room search with multiple sort orders (popularity, trending, occupants, relevance)
- Image posting with client-side compression; animated GIF support
- YouTube embeds and sandboxed JavaScript embeds (mini-games can run in a post)
- Admin login, moderation commands, scheduled admin notices
- Room rules, moderators, creator transfer, ID transfer / email recovery
- Likes, typing indicators, pinned rooms, per-room statistics
  (peak concurrent users, post counts, storage size)
- 10,000-character posts, mobile-optimized interface

## Development notes

This repository contains the project's developer / documentation page
only. The application source code itself is not published here.

LLSchat is actively developed: features above were added iteratively,
with adversarial debugging (rapid tapping, edge-case inputs, injection
attempts) before each release.

## 日本語

LLSchatは、自分で一から作ったリアルタイムチャットWebアプリです。
Node.js + Express + Socket.IO で動作し、部屋ごとのチャット、画像投稿、
YouTube / JavaScript埋め込み、管理者機能などを実装しています。

- 本体: https://llschat.saiga-leaffish.ts.net/
- 開発者: https://github.com/yuse1-0256
