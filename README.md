# Team portfolio — clickable design preview

Live preview: https://lextermorgan.github.io/ui-lanjut-portfolio-mockup/

Vue 3 mockup for team review. Local sample data, placeholder content, no API calls.
This is a design preview, not the implementation.

## Run it

Open `index.html` directly in a browser.

Or serve the folder:

```bash
python3 -m http.server 8080
# http://127.0.0.1:8080/
```

`vue.global.prod.js` (Vue 3.5.13, MIT) is vendored so the mockup works offline and needs no build step.

## Flows to review

| Flow | How |
|---|---|
| Home → project → showcase | Any project card on Home opens its detail page; "← All projects" returns to the showcase. |
| Team cards | Tap a member card to expand that person's role, bio, skills, and Email / GitHub / LinkedIn rows. Tap again to close. |
| Category filter | On Work, pick a category; "All" resets. The chip row scrolls sideways on a phone, so every category stays reachable. |
| Gallery | On a project page, tap Screen 1–3 to swap the sample slot. |
| Who did what | Scroll to "Who did what" on any project page. |
| Contact | Channels grouped by member. Missing destinations are plain text, never links. |

## What is placeholder

- Team name, tagline, focus lines, project copy, bios, roles, skills, screenshots, captions, contributions.
- Contacts render as "not provided" until real destinations exist.
- The three projects are labeled samples; the finished site needs real team projects.

## Deliberately not in this preview

- The real API and its loading, error, and empty states. Those stay on the implementation checklist.
- Engineering notes inside visitor-facing screens.
- Achievements timeline, inquiry form, theme toggle.
- Real per-project links (live demo / source).

## Final implementation checklist (carry over)

- [ ] Replace sample data with `GET /api/projects` and `GET /api/projects/:slug`.
- [ ] Show loading, success with data, success empty (`200` with `[]`), and failure with Retry on the showcase.
- [ ] Keep the category filter derived from the loaded projects and applied in memory.
- [ ] Fill real roles, skills, bios, photos, contacts, gallery images, and per-member contributions.
- [ ] Keep missing destinations as plain text, not dead links.
- [ ] Keep the roster static in Vue unless the API grows a team endpoint.
- [ ] Verify desktop and mobile on the deployed build before submission.
