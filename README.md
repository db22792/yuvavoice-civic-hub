# YuvaVoice Civic Hub — FLAGSHIP · LIVE

A bold sticker-style civic hub for young India — built 11 Dec 2026 as part of Daksh Bisht's daily full-stack projects (Day 2 replacement: it replaced the retired BusSathi project). **This is Daksh's flagship project** — the best, most complete version, now the **LIVE version**: real login, a 3-step File with Government wizard with real reference-number tracking, and zero demo elements — no sample issues, no fake counts, no "demo" wording anywhere.

## Live site

- **Public site (Vercel):** https://yuvavoice-civic-hub-public-dakshbisht22792-8018s-projects.vercel.app/
- **Portfolio:** https://daksh-bisht-portfolio.vercel.app/ (YuvaVoice is marked ★ Flagship)

## What it does

- **Login / signup with your Gmail address** — sign in with your Gmail address as username plus your YuvaVoice password. Your issues, saved posts, votes and complaints stay separate from other profiles — nothing gets mixed up. Logout and switch-profile included.
- **REAL Sign in with Google** — a genuine Google Identity Services button (Google OAuth 2.0 Client ID `221207832536-cafe3kp8rn6djd1rl605g3i1g9aq0n7u.apps.googleusercontent.com`, authorized origin https://yuvavoice-civic-hub-public-dakshbisht22792-8018s-projects.vercel.app). Signing in with Google creates/logs in a per-device profile from the verified Google account (email + name from the ID token). The Google Cloud OAuth app is published and **In production** (since 11 Dec 2026), so anyone with a Google account can sign in.
- **Best login design** — black split-screen, "TERI GALI. TERI AWAAZ." lime headline, megaphone illustration, security pills, sliding LOGIN KARO / ACCOUNT BANAO tabs, lime Gmail info box, email + password with eye icon and signup strength meter, big orange LOGIN KARO button, AWAAZ FAILAO share row.
- **Privacy Policy** — a full plain-language policy inside the app (anchor `#privacy-policy`, linked from the login card and footer): what data is stored on the device, how Google sign-in data is used, no Aadhaar/bank data, contact dakshbisht22792@gmail.com.
- **Civic issue feed** — pothole, garbage, streetlight, water, park, Wi-Fi — post a real issue, upvote, comment and save, with status Raised → Seen → In Progress → Fixed. New users start with an empty feed and real guidance for posting their first issue.
- **File with Government — 3-step wizard on every issue**
  1. Auto-generated formal complaint text from your issue, editable, with a copy button.
  2. One-tap buttons open the real official portals — CPGRAMS (https://pgportal.gov.in) for central government and Maharashtra Aaple Sarkar (https://grievances.maharashtra.gov.in) — with the complaint text auto-copied first. The app states clearly that no outside app can submit directly into CPGRAMS, because it needs the citizen's own login + OTP/CAPTCHA.
  3. Paste back the official reference number from the portal and track it in the **My Complaints** dashboard — status stepper Filed → Under Process → Resolved, with a "Track on official portal" link. Nothing counts as filed until a real reference number is entered.
- **Share sheet** — share any issue with a preview card via WhatsApp, X, copy link, or Instagram (copy caption + open Instagram)
- **Weekly youth poll** (real counts only)
- **Know Your Rights** cards
- **Voter ID guide** linking only to the official ECI portal (eci.gov.in)
- **Verified Maharashtra representatives** — Thane MP, Belapur / Airoli / Thane MLAs
- **Youth schemes** — PM Internship, Skill India, National Career Service — via official portals only
- **4 languages** — Hindi, English, Hinglish and Marathi — with a language switcher; your choice is saved
- **Animated sticker design** — animated counters, staggered cards, smooth transitions

## Security

- Passwords are stored only as a **salted hash** — never in plain text. Since the 11 Dec 2026 security audit, new passwords use **PBKDF2 with 100,000 iterations (SHA-256)** via WebCrypto; older accounts are transparently upgraded to PBKDF2 on their next successful login
- **Content-Security-Policy header** (added in the 11 Dec 2026 security audit) limiting scripts, styles, images, fonts, connections and frames to the app itself and the Google sign-in/fonts origins
- **15-minute lockout after 5 wrong passwords** for the same profile
- All user-entered text is sanitised and escaped on display (XSS-safe) — a `<script>` tag in a post shows as harmless plain text
- Phone numbers are masked when shown
- Posts containing Aadhaar-style 12-digit numbers or bank details are rejected, and Aadhaar-like reference numbers are rejected in the wizard
- No Aadhaar, PAN or bank details are collected anywhere
- No secrets, API keys or personal IP addresses in the code
- HTTPS only

These are application-level best-practice protections. They do not make any site "100% hacker-proof" — no honest project can claim that.

## Honest note about this repo

This repo holds the **public-version code** — the complete working code that powers the live Vercel site above. **Deployment note:** on Vercel the app is served as `index.html` + `i18n1.js` + `i18n2.js` + `app.js` + `illus.webp` (the single-file export was split only to fit Vercel's per-file upload limit; the code is identical). Posts, upvotes, comments, saved items, poll votes and complaints are stored only in **your own browser (localStorage)**; an issue posted on one phone is not visible on another device, and there is no shared database. **Accounts on the public version are per-device only** — a profile created on one phone/browser does not exist on another. Google sign-in works for anyone with a Google account — the OAuth app is In production (see above).

The original full-stack version (shared server database, real server data shared between users) lives in the Muse artifact runtime and its server code is **not exportable** as files, so it is not in this repo. The public version here is the complete, working code that powers the live Vercel site above. Google sign-in is live for all users — the OAuth app is In production.

## Tech

Single-file HTML/CSS/JavaScript static app, localStorage persistence, PWA-style installable (Add to Home Screen).
