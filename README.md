# YuvaVoice Civic Hub — FLAGSHIP

A bold sticker-style social feed for youth civic issues in India — built 11 Dec 2026 as part of Daksh Bisht's daily full-stack projects (Day 2 replacement: it replaced the retired BusSathi project). **This is Daksh's flagship project** — the best, most complete version, with login, per-user separation, Escalate to Govt and sharing.

## Live site

- **Public site (Vercel):** https://yuvavoice-civic-hub-public-dakshbisht22792-8018s-projects.vercel.app/
- **Portfolio:** https://daksh-bisht-portfolio.vercel.app/

## What it does

- **Login / signup** — create a profile with a display name and password. Your issues, saved posts and votes stay separate from other profiles on the same device — nothing gets mixed up. Logout and switch-profile included.
- **Civic issue feed** — pothole, garbage, streetlight, water, park, Wi-Fi — post an issue, upvote, comment and save, with status Raised → Seen → In Progress → Fixed
- **Escalate to Govt** — every issue has an Escalate button with a ready copy-paste complaint text and direct links to the real official portals: CPGRAMS (https://pgportal.gov.in) and Maharashtra Aaple Sarkar (https://grievances.maharashtra.gov.in)
- **Share sheet** — share any issue with a preview card via WhatsApp, X, copy link, or Instagram (copy caption + open Instagram)
- **Weekly youth poll**
- **Know Your Rights** cards
- **Voter ID guide** linking only to the official ECI portal (eci.gov.in)
- **Verified Maharashtra representatives** — Thane MP, Belapur / Airoli / Thane MLAs
- **Youth schemes** — PM Internship, Skill India, National Career Service — via official portals only
- **4 languages** — Hindi, English, Hinglish and Marathi — with a language switcher; your choice is saved
- **Animated sticker design** — animated counters, staggered cards, smooth transitions

## Security

- Passwords are stored only as a **salted SHA-256 hash** — never in plain text
- **15-minute lockout after 5 wrong passwords** for the same profile
- All user-entered text is sanitised and escaped on display (XSS-safe) — a `<script>` tag in a post shows as harmless plain text
- Phone numbers are masked when shown
- Posts containing Aadhaar-style 12-digit numbers or bank details are rejected
- No Aadhaar, PAN or bank details are collected anywhere
- No secrets, API keys or personal IP addresses in the code
- HTTPS only

These are application-level best-practice protections. They do not make any site "100% hacker-proof" — no honest project can claim that.

## Honest note about this repo

This repo holds the **public-version code** — a single self-contained `index.html` that runs fully in the browser. Posts, upvotes, comments, saved items and poll votes are stored only in **your own browser (localStorage)**; an issue posted on one phone is not visible on another device, and there is no shared database. **Accounts on the public version are per-device only** — a profile created on one phone/browser does not exist on another, and Google sign-in is not available in this public version. The full shared-login version is the main app.

The original full-stack version (shared server database) lives in the Muse artifact runtime and its server code is **not exportable** as files, so it is not in this repo. The public version here is the complete, working code that powers the live Vercel site above.

## Tech

Single-file HTML/CSS/JavaScript static app, localStorage persistence, PWA-style installable (Add to Home Screen).
