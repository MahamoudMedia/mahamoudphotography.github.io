---
name: site-update
description: Change and publish the Mahamoud Photography website: edit text or prices, add/replace portfolio photos, add reviews, fix styling, then push live to GitHub Pages and verify. Use for any "change the site", "add these photos", "update the price" request.
---

# Site update

Read `CLAUDE.md` (how the site is built) and `.claude/business.md`.

1. `git pull --ff-only` on `main` first.
2. Make the change in `index.html` (or the relevant page):
   - **Prices/packages**: update the visible package card, add-ons, the JSON-LD offers in `<head>`, the FAQ if affected, and `.claude/business.md`.
   - **Reviews**: add the visible card and a JSON-LD `Review`; keep the 5.0 / review count consistent. Only real reviews the owner supplies.
   - **Photos**: resize with `sips -Z 2000` (portfolio) or `-Z 2400` (full-width), save as JPG in `images/`, set `width`/`height` to the real pixel size, write alt text (see social-captions skill), and add to the right portfolio filter category.
   - **New external service** (embed, widget, analytics): add its domain to the Content-Security-Policy meta tag.
3. Check visually: render the changed section with headless Chrome (`--headless=new --screenshot`), extracting the `<style>` block plus the section into a temp file in /tmp (the full page shows a blank loader in headless mode). Look at desktop (1280 wide) and mobile (390 wide).
4. Update `<lastmod>` in `sitemap.xml`.
5. Commit with a plain-English message, push to `main`. The owner has authorised publishing directly.
6. Wait for the Pages build (`~/.local/bin/gh api repos/MahamoudMedia/mahamoudphotography.github.io/pages/builds/latest`, or `gh` on a machine where it's on PATH) to show `built` with the new commit, then fetch the live page with a cache-busting query string and confirm the change is there.
7. Tell the owner what changed, show the screenshot, and remind them Cmd+Shift+R if they still see the old version.
