<div align="center">

<img src="assets/logo.svg" width="96" alt="MulticolorBot logo" />

# MulticolorBot

**A free, all-in-one Discord bot with a full web dashboard: moderation, anti-nuke, tickets, welcome cards, leveling, alerts, backups and color-changing roles.**

[![Website](https://img.shields.io/badge/Website-multicolorbot.com-6366f1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://multicolorbot.com/)
[![Add to Discord](https://img.shields.io/badge/Add_to-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/oauth2/authorize?client_id=829750942248599592&permissions=1375332592887&scope=bot+applications.commands)
[![Commands](https://img.shields.io/badge/Commands-81-0ea5e9?style=for-the-badge)](https://multicolorbot.com/commands)

**400+ servers · ~47,000 members · in development since 2021 · v3.25**

<img src="assets/landing.png" width="100%" alt="MulticolorBot landing page" />

</div>

> This repository is a **project showcase**. The bot's source code is private; everything here describes the live product at **[multicolorbot.com](https://multicolorbot.com/)**.

---

## ✨ What it does

| | |
|:---|:---|
| 🛡️ **Moderation & AutoMod** | Link protection with an allow list, spam, caps and mention-flood filters, and a case log for every action |
| 🚨 **Anti-nuke** | Counts destructive actions per account. If an admin is compromised, it strips their roles, alerts staff and restores what was deleted |
| 👋 **Welcome cards** | Generated image cards with the member's avatar on your background, welcome DMs and auto-roles |
| 🎫 **Tickets** | One-button private support channels with saved transcripts |
| 📈 **Leveling & economy** | Rank cards, leaderboards, reward roles and a coin economy |
| 🔔 **Alerts** | YouTube, Twitch and RSS notifications |
| 🎉 **Community** | Giveaways and polls, suggestions with voting, starboard, birthdays, reminders and temporary voice channels |
| ✅ **Verification** | Member verification gate with a button or emoji captcha |
| 💾 **Backups** | Full server backups (settings, roles, channels, emojis, bans) that can be exported and restored |
| 🌈 **Role colors** | The original feature: roles that change color on a schedule |

Everything can be configured on the **web dashboard** with a Discord login, with live updates, a change history with undo, and shareable settings templates.

<div align="center">
<img src="assets/templates.png" width="49%" alt="Setup template gallery" />
<img src="assets/commands.png" width="49%" alt="Command reference" />
</div>

---

## 🏗️ Engineering highlights

- **Master / worker architecture:** several bot instances (main, beta, debug) run in separate Docker containers and are all controlled from one dashboard. The master serves the website and the API, and routes each request over an authenticated Socket.IO channel to the worker that is on that server.
- **Dashboard backend:** Express 5 + Socket.IO with Helmet CSP, rate limiting, Discord OAuth2 with `state`, and a SQLite session store. Every write is validated with **zod** schemas, and permissions are checked live on every request.
- **Dashboard frontend:** React + TypeScript + Vite + Tailwind with server-side rendering for the public pages, live charts (Recharts) and a scroll-driven landing page.
- **Discord features:** discord.js v14, slash commands with subcommands, user-installable app commands, Components V2 cards, and image generation with `@napi-rs/canvas` for welcome and rank cards.
- **Data:** per-module SQLite databases (better-sqlite3, WAL mode) with automated backups.
- **Quality:** 65 test files, type checking in CI, and **automated semantic releases**: after CI passes, the version is bumped from conventional commit messages, the changelog is updated and the release is tagged.
- **Localization:** English and Hungarian, with tests that check key parity and placeholders.

## 🧰 Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,nodejs,express,react,vite,tailwind,sqlite,docker,githubactions,nginx&theme=dark" alt="TypeScript, Node.js, Express, React, Vite, Tailwind CSS, SQLite, Docker, GitHub Actions, Nginx" />
</p>

`discord.js 14` · `Express 5` · `Socket.IO` · `zod` · `better-sqlite3` · `@napi-rs/canvas` · `Passport (Discord OAuth2)` · `React 19` · `Recharts` · `Google Gemini API`

## 👥 Team & my role

MulticolorBot is developed by two people: **[@richardneuvald](https://github.com/richardneuvald)** (me) and **xy0505**. I have worked on it since 2021, both on the bot and on the dashboard. Features I built include:

- Leveling with rank cards, leaderboard and reward roles
- Member verification with captcha, and the public setup-template gallery
- Growth and churn tracking with an admin Growth tab
- `/setup` panel, the new `/help`, `/config` command group and subcommand support in the command framework
- Birthdays, reminders, temporary voice channels, suggestions and starboard
- Dashboard change history with undo, shareable settings templates, "My profile" page and user-installable commands
- The scroll-driven landing page and feature pages of [multicolorbot.com](https://multicolorbot.com/)

## 🔗 Links

- 🌐 Website and dashboard: **[multicolorbot.com](https://multicolorbot.com/)**
- 📖 [All commands](https://multicolorbot.com/commands) · [Setup templates](https://multicolorbot.com/templates)
- ➕ [Add MulticolorBot to your server](https://discord.com/oauth2/authorize?client_id=829750942248599592&permissions=1375332592887&scope=bot+applications.commands)

## 💬 Bugs and ideas

- 🐛 [Report a bug](../../issues/new?template=bug_report.yml)
- 💡 [Suggest a feature](../../issues/new?template=feature_request.yml)
- 📋 [Follow the progress on the board](https://github.com/users/richardneuvald/projects/4)
