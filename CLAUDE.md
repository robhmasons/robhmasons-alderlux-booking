# Alderlux booking: standing rules

Alderlux's own booking system (Cloudflare Worker + D1). Read `README.md` for how it works, deploys and
stays running. **This repository is public:** never commit a secret, token, password, admin key, client
detail or booking data, and never paste one into an issue, commit message or log.

## Alderlux hard rules
- UK English, UK dates (31/10/2026), Europe/London times, £. Never invent a figure, name or fact.
- Alderlux is not FCA-authorised and gives no investment, legal or tax advice. Never write regulatory wording:
  the footer in `public/index.html` and `public/manage.html` is the approved Alderlux footer, word for word.
  Never reword it; if it must change, take it verbatim from the `alderlux-brand` skill, section 5. The old
  placeholder marker was retired on 2 Nov 2026.
- Competitor names stay out of every page and email here.
- Any change a client sees (page text, emails, meeting types, questions) goes through the
  `alderlux-publication-review` skill first. Brand: near-black ground, gold, Satoshi; load `alderlux-brand`.

## What needs Robert's yes first
- Deploying (`wrangler deploy` or the API upload): his word "deploy". Pushing to `main`: his word "merge".
- Anything that emails a client or prospect, changes prices or meeting types, changes secrets, or connects
  an account (Outlook, Google, Calendly). Outlook stays calendar-only: never add attendees or mail permission.
- Testing must never send a real email: point SMTP at the local sink `scripts/smtp-sink.py` or leave it unset.
- Never weaken the double-booking guard, the minimum notice, the buffers or the "temporarily unavailable"
  fallback; each exists so a client is never offered a clashing time.

## Before you push
`npm test`, `npm run typecheck`, and `npm run e2e` when slots, calendars or emails change.
Work on a `claude/` branch.
