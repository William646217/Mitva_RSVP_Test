# Mitva QA — Fake RSVP Test Site

A tiny, self-contained 3-page static site that mimics a typical school
parent-portal RSVP flow (login → slot picker → confirmation), styled
roughly like a ParentSquare-style adopter. Built so Mitva's RSVP
slot-discover automation (Stagehand/Browserbase) can be tested safely
against a site we fully control, instead of a real third-party site.

No backend, no build step — pure static HTML/CSS/JS. Login state is
kept in `sessionStorage` only (resets each new browser session, which
is what you want for repeatable automation tests).

## Why plain static pages instead of a claude.ai artifact

An earlier version of this fixture was published as a claude.ai
artifact. That worked but was unreliable for Stagehand: claude.ai
artifacts render inside a cross-origin iframe (the real content lives
on a separate `*.frame.claudeusercontent.com` origin), and Chrome
DevTools Protocol's accessibility-tree walk intermittently failed to
read into that iframe ("Frame with the given frameId is not found"),
causing flaky extraction results between runs. Plain top-level static
pages (like this one on GitHub Pages) avoid that entirely.

## Pages

- `index.html` — login (email + password)
- `slots.html` — pick one of 5 time slots (2 marked "Full" / disabled)
- `confirm.html` — confirmation screen

## Test credentials

```
Email:    qa-parent@mitva-test.dev
Password: MitvaQA-2026!
```

These are hard-coded client-side in `index.html` — fine for a
throwaway QA fixture, not for anything real.

## Deploying on GitHub Pages

1. Create a new repo (public or private — Pages works either way on a
   public repo; a private repo needs GitHub Pro/Team/Enterprise for
   Pages).
2. Push these files to the repo root (or to a `/docs` folder — either
   works, just set the Pages source accordingly).
3. In the repo's Settings → Pages, set the source branch (usually
   `main`) and folder (`/` or `/docs`).
4. GitHub will publish it at `https://<your-username>.github.io/<repo-name>/`.
5. Point Mitva's RSVP test script at that URL (see
   `scripts/testRsvpSlotDiscover.ts` and
   `src/modules/activityRegistration/rsvp/providers/index.ts` in the
   Mitva repo — update the host classifier there to match the new
   GitHub Pages host instead of the old claude.ai artifact slug).
