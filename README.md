# Five / UI Lanjut — student studio portfolio

Clickable design preview for team review. Live: **https://lextermorgan.github.io/ui-lanjut-portfolio-mockup/**

Vue 3, no build step, local sample data. This is a visual-feedback pass, not the course implementation.

## Run it

Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8080
# http://127.0.0.1:8080/
```

`vue.global.prod.js` (Vue 3.5.13, MIT, license header retained) is vendored so the preview works offline.

## Flows

| Flow | How |
|---|---|
| Home → project → showcase | Feature block or any card opens the case study; "← All work" returns to the showcase. |
| Team profiles | Tap a card to open bio, skills, and contact rows. Enter/Space work too. |
| Category filter | Work page chips filter the loaded list; "All" resets. Chips are derived from the projects and scroll sideways on a phone. |
| Gallery | Three tabs plus prev/next arrows on each case study, keyboard operable. |
| Contributions | "Who did what ↓" in the sidebar jumps to three reserved contributor slots. |
| Contact | Channels grouped by member; missing destinations stay plain text. |

## Fictional sample concepts

The three projects are **fictional sample concepts**, labeled on every page, not claims about the team's real work:

- **Roomline** — campus room booking (room list, weekly schedule, confirmation)
- **Ledger** — student spending dashboard (overview, categories, transactions)
- **Turnout** — event attendance report (summary, sessions, check-in log)

People are the five supplied names. Roles, bios, photos, contacts, and contributions stay unfilled until the team supplies them.

## References used

Layout and typography direction, from Dribbble:

- Search: https://dribbble.com/search/studio-portfolio-selected-work
- Chosen reference: https://dribbble.com/shots/27693545-Adria-Vale-Personal-Portfolio-Creative-Studio
  — oversized display type against micro mono meta labels, and a three-part meta bar under the intro.
- Also opened, not used as a layout model: https://dribbble.com/shots/27531948-Selected-Work-Studio-Portfolio

Project card idea, from 21st.dev:

- Search: https://21st.dev/community/components?q=project%20card
- Component: https://21st.dev/@ravikatiyar162/components/project-card — bordered card with cover, content block, and CTA.
  The demo is React + Tailwind and its own source sits behind an account with no adaptation licence shown on the page, so **no code was copied**. Only the generic card structure informed the layout.

Nothing else is reused: no fonts, images, gradients, or markup from those references. The sample screens, covers, type scale, palette, and copy were written for this preview.

## Carry into the course build

- Replace sample data with `GET /api/projects` and `GET /api/projects/:slug`.
- Add loading, success, empty (`200` with `[]`), and failure with Retry on the showcase.
- Keep the category filter derived from the loaded list and applied in memory.
- Fill real roles, skills, bios, photos, contacts, screenshots, and per-member contributions.
- Keep missing destinations as plain text, not dead links.
- Verify desktop and phone on the deployed build before submission.

## Checks run

- 375px, 390px, 1440px: document width equals viewport (no horizontal overflow).
- Home → project → gallery → back to Work; category filter and reset; team expand/collapse by tap and by keyboard; contact list.
- All 9 case-study views fit their frames without clipping at 375/390/1440.
- Interactive targets: nav 44px, chips 42px+, gallery tabs 66px, arrows 44px.
