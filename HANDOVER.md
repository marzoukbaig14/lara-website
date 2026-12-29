# HANDOVER: lara-website

Last updated: 2026-12-29. Sarah's one-page law and human rights portfolio.
Static site: Vite, React 19, TypeScript, Framer Motion, Formspree. No backend.

## State (checked 2026-12-29 on a fresh clone of main, 9a6843d)

| Item | State |
|---|---|
| Build and lint | Pass, 0 errors, 0 warnings |
| npm audit | 0 vulnerabilities |
| Design, nav, scale animation, contact form UI | Built |
| About section | Built, has a bug (backlog 1) |
| Sideways overflow at 1280 and 390 wide | None |
| Real content | Missing. src/content.ts is placeholders |
| Formspree | Not connected |
| Vercel | Not confirmed. Fill in the URL here: |
| Domain | Not bought |

## Decisions

| Decision | Why |
|---|---|
| Host on Vercel Hobby as its own project | Free, non-commercial, supports custom domains |
| Keep the repo public | On Hobby, private repos block deploys from commits by anyone but the owner. Sarah will commit edits |
| Sarah edits src/content.ts on github.com | No CMS to build or pay for. Commit to main redeploys |
| Develop in Codespaces with Claude Code | Same workspace from any machine's browser, nothing to install |
| .devcontainer/devcontainer.json in the repo | Every codespace starts with Node 22, Claude Code and npm packages ready |
| Branch, preview URL, then merge to main | main is production |

## Dev sessions

| Session | Branch | Backlog items | Needs Sarah? |
|---|---|---|---|
| 1 | fix/about-and-contrast | 1, 2 | No |
| 2 | feat/content-editing | 5 | No |
| 3 | feat/content | 3, 4 | Yes |
| 4 | feat/polish | 6 | No |
| 5 | none | 7, domain | Yes |

Each session: branch, plan, change, lint, build, check on a phone size, commit, PR, check the Vercel preview, merge.

## Open decisions

| Question | Answer |
|---|---|
| How does Sarah edit the site? | Default: src/content.ts on github.com |
| Custom domain? | Open |
| Statue images? | Open |

## Backlog, in order

### 1. Bug: bio never appears on small screens
Repro: 375x667 or 360x640, scroll through About. The gavel never drops and the photo and bio stay invisible.
With a longer bio it also fails at 390x844 and 1280x600.

Cause: in src/sections/About.tsx, useInView watches the whole About block and needs 60% of it on screen.
When the block is taller than the screen, 60% never fits.

Fix: watch only the gavel. Tested at 7 screen sizes with short and long bios, bio appears in all of them.

    import { useEffect, useRef, useState } from 'react';

    const stage = useRef<HTMLDivElement>(null);
    const inView = useInView(stage, { once: true, amount: 0.6 });

    <div ref={stage} className="gavel-stage" aria-hidden="true">

### 2. Contrast: "Case No." is hard to read
.case-no uses --oxblood-bright on the card, about 1.9:1. Aim for 4.5:1. --brass gives about 5.2:1.

### 3. Real content
Fill src/content.ts. Photo goes in public/images/. Then update two places outside that file:
the title and meta tags in index.html, and the hardcoded "S" in src/components/Nav.tsx.

### 4. Contact form
Create a form at formspree.io with Sarah's inbox. Add VITE_FORMSPREE_ID in Vercel, then redeploy.
Vite reads it at build time, so it does nothing until a redeploy.

### 5. Make content.ts safe for Sarah
Short comments on what is safe to change. A broken edit fails the build, and the old version stays live.

### 6. Polish
Social share image (og:image is missing), statue images with credits, Lighthouse, reduced-motion check.

### 7. Domain
Buy it, then add it in Vercel under Settings, Domains.

## Run it

    npm ci            # runs by itself in a new codespace
    npm run dev       # http://localhost:5173
    npm run lint
    npm run build

Needs Node 22 or newer.
