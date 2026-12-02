# Mahamoud Photography website

Live site: https://mahamoudphotography.com (custom domain set in `CNAME`)
Hosting: GitHub Pages from the `main` branch of `MahamoudMedia/mahamoudphotography.github.io`. Pushing to `main` publishes within a minute or two.

## Business
- Documentary / editorial photographer based in Ottawa; travels to Toronto and Montreal, destination weddings across Canada.
- Services: weddings, engagement & couples, portraits, events, baby showers, birthdays, corporate.
- Contact email: info@mahamoudphotography.com · Instagram: @mahamoud.photography
- Prices are CAD plus applicable taxes (shown as "CAD + tax"). Full gallery delivered within 1 week. Couples from $549; weddings Essential $2,400 / Signature $2,999 (most popular) / Premium $4,499. 50% retainer, balance due 2 weeks before.

## How the site is built
- One static page: `index.html` holds all HTML, CSS (in `<style>`) and JS (in `<script>`). No build step, no framework.
- Images live in `images/` (hero-*, port-*, chapter-*, ig-*). Portfolio grid uses small `images/port-N.jpg`; the lightbox (`lbImgs` in the script) uses sharp `images/full/port-N.jpg` (≈2000px) where one exists. Keep `width`/`height` and descriptive `alt` on every `<img>`.
- Full-size originals are NOT kept in the repo; they live on the owner's Mac in `~/Mahamoud Photography/Originals`. Resize before adding (`sips -Z 2000 -s formatOptions 80`).
- Booking form posts to Formspree (`https://formspree.io/f/xeagyblj`) via `fetch` in the FORM section of the script.
- A Content-Security-Policy `<meta>` at the top restricts scripts/styles/fonts/connects; add any new external domain there or it will be blocked.
- SEO: `<title>`, meta description, Open Graph tags and schema.org JSON-LD (business, prices, reviews) are in `<head>`. When prices or reviews change, update both the visible section and the JSON-LD.
- Update `<lastmod>` in `sitemap.xml` when content changes.

## Pages
- `/` (index.html), `/multicultural-weddings/`, `/toronto-wedding-photographer/`, `/montreal-wedding-photographer/`, `/privacy/`, `404.html`. Sub-pages share the multicultural page's head (CSP + Google Analytics), styles and nav; every footer links to `/privacy/`. Add new pages to `sitemap.xml`.
- Homepage images are `<picture>` elements: WebP versions in `images/webp/<name>-<width>.webp` (made with Chrome's canvas encoder, quality 0.8; 0.66 for the large section photos) plus the JPEG fallback. When adding or replacing a homepage photo, create its WebP sizes too.
- Share image: `images/og-image.jpg` (exactly 1200×630).
- Travel wording, used everywhere: "Toronto / Montreal travel: flat +$299, added to any package."
- Never `git add -A`: stage files by name. `.gitignore` blocks `_*.html` scratch files.

## Working rules
- Make changes on a branch and show the owner the diff before pushing to `main`, unless told to push directly.
- No privacy policy on the site (it will live in the client contract). Reviews stay first-name only. Events, baby showers, birthdays and corporate go to the inquiry form, no listed price.
- Never invent prices, turnaround times, reviews or policies; ask the owner.
- Keep the copy voice: warm, first person, short sentences, unforced.

## Skills (in `.claude/skills/`)
Business facts shared by all skills: `.claude/business.md` (keep it in sync with the site).
- `inquiry-reply`: answer a new lead with a package recommendation and quote
- `client-contract`: standard contract terms + per-client contracts
- `client-emails`: booking → prep → delivery → review → referral emails
- `venue-blog-post`: SEO blog posts / venue guides published on the site
- `social-captions`: Instagram captions, hashtags, alt text, monthly plan
- `site-update`: change the site and publish it live
- `business-advisor`: pricing, marketing and growth consulting
