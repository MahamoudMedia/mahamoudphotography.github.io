---
name: venue-blog-post
description: Write and publish an SEO blog post for mahamoudphotography.com about a venue, location guide, or real wedding/session (e.g. "Photographing a wedding at Le Belvédère", "Best Ottawa engagement photo spots"). Use when the owner wants more Google traffic or has a new shoot to feature.
---

# Venue / story blog post

Goal: rank for searches like "<venue> wedding photographer", "<city> engagement photo spots".

1. Read `.claude/business.md` and `CLAUDE.md`. Get from the owner: topic, venue/city, real details from the shoot (season, light, moments, couple's first names only with permission), and which photos to use (files in `images/` or new ones they supply).
2. Never invent facts about a venue (capacity, rules, history). Use what the owner says or look it up and cite it; otherwise leave it out.
3. Write 700–1,100 words in Mahamoud's voice: hook, why the place photographs well, best spots and times of day, a short story from the shoot, practical tips for couples, a CTA to the booking form.
4. SEO: one target phrase in the title, H1, first paragraph, one H2 and the URL slug; meta description ≤155 chars; descriptive alt text on every image; link to the home page sections (#packages, #booking) and to any related posts.
5. Build it as `blog/<slug>/index.html`, reusing the site's `<head>` (fonts, CSP, favicon, Open Graph) and the colours/typography from `index.html`, with a header link back home. Add JSON-LD `BlogPosting`. Compress any new photos to ≤2000px wide with `sips -Z 2000` before adding.
6. If `blog/index.html` doesn't exist, create a simple post list, and add a "Journal" link to the site nav and footer.
7. Add the new URLs to `sitemap.xml`. Show the owner a preview and summary, then publish via the site-update skill.
