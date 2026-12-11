# YuvaVoice Civic Hub

A bold sticker-style social feed for youth civic issues in India — built 11 Dec 2026 as part of Daksh Bisht's daily full-stack projects (Day 2 replacement: it replaced the retired BusSathi project).

## Live site

- **Public site (Vercel):** https://yuvavoice-civic-hub-public-dakshbisht22792-8018s-projects.vercel.app/
- **Portfolio:** https://daksh-bisht-portfolio.vercel.app/

## What it does

- **Civic issue feed** — pothole, garbage, streetlight, water, park, Wi-Fi — post an issue, upvote, comment and save, with status Raised → Seen → In Progress → Fixed
- **Weekly youth poll**
- **Know Your Rights** cards
- **Voter ID guide** linking only to the official ECI portal (eci.gov.in)
- **Verified Maharashtra representatives** — Thane MP, Belapur / Airoli / Thane MLAs
- **Youth schemes** — PM Internship, Skill India, National Career Service — via official portals only
- **4 languages** — Hindi, English, Hinglish and Marathi — with a language switcher; your choice is saved

## Security

- All user-entered text is sanitised and escaped on display (XSS-safe)
- No Aadhaar, PAN or bank details are collected anywhere
- No secrets, API keys or personal IP addresses in the code
- HTTPS only

## Honest note about this repo

This repo holds the **public-version code** — a single self-contained `index.html` that runs fully in the browser. Posts, upvotes, comments, saved items and poll votes are stored only in **your own browser (localStorage)**; an issue posted on one phone is not visible on another device, and there is no shared database.

The original full-stack version (shared server database) lives in the Muse artifact runtime and its server code is **not exportable** as files, so it is not in this repo. The public version here is the complete, working code that powers the live Vercel site above.

## Tech

Single-file HTML/CSS/JavaScript static app, localStorage persistence, PWA-style installable (Add to Home Screen).
