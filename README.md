# Dialed — deploy-ready site

A single static page. No build step, no server. All 184 questions are baked in, with daily rotation, a one-play-per-day lock, and a 30-second timer.

## Files
- `index.html` — the whole game (HTML + CSS + JS + question bank)
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Deploy on GitHub Pages
1. Create a new GitHub repo (e.g. `dialed`).
2. Upload `index.html` and `.nojekyll` to it (drag-and-drop in the GitHub web UI → "Add file" → "Upload files", or `git push`).
3. Repo **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder: `/ (root)` → **Save**.
4. In ~1 minute the game is live at `https://YOUR-USERNAME.github.io/dialed/`.

## Point your custom domain (after you buy it)
1. In **Settings → Pages → Custom domain**, enter your domain and Save (GitHub writes a `CNAME` file to the repo).
2. At your **domain registrar**, add the DNS records GitHub shows you:
   - Apex (`yourdomain.com`): four `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: a `CNAME` → `YOUR-USERNAME.github.io`
3. Back in Pages, tick **Enforce HTTPS** once the certificate is issued (a few minutes to a few hours).

## How the daily puzzle works
- Everyone on the same local calendar day gets the same 6 questions.
- Questions are drawn from a fixed shuffled order; with 184 questions it runs ~30 days before any set could recur. Grow the bank to extend that.
- "Day 0" is 2026-12-20 (`EPOCH` in the script). Change it if you want a different launch date / puzzle numbering.
- Play state is stored in the browser (`localStorage`), one entry per day. To re-test, clear site data or open a private window.

## Before you launch publicly
- **Verify the answers.** ~60+ rows in the bank are flagged `DOUBLE-CHECK`, and the sleep-survey source/date is unconfirmed. One wrong "correct answer" is a credibility hit.
- Note: because this is a client-side game, the answers exist in the page source (same as Wordle and similar). Fine for launch; a tiny backend can hide them later if it matters.
- Replace the share-card footer if you want a branded URL (it currently uses the live host automatically).
