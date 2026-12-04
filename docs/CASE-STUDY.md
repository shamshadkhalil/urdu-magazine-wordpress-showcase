# Case study: moving two Urdu magazines online with WordPress

**Client:** a Karachi publishing house with an adult monthly (Qalandar Shaoor Monthly) and a children's monthly (Bachon Ka Qalandar Shaoor).
**Role:** design, custom development, performance work and tooling, by Shamshad Khalil.
**Platform:** WordPress, with custom code kept in managed snippets and small custom endpoints so core, theme and plugins can still be updated.

Live sites: https://qalandarshaoormonthly.online and https://bachonkaqalandarshaoor.com

---

## 1. Background

The publisher had printed magazines going back many years, a database-backed office system for subscribers and deliveries, and a small online presence. They wanted both magazines online as real, browsable archives, with members-only reading, and with two very different looks: calm and traditional for adults, bright and playful for children.

Three constraints shaped the work:

1. **Urdu first.** Right-to-left layout, proper Nastaliq and Naskh fonts, Urdu month names, Urdu category names, Urdu search.
2. **Phones first.** Most readers use mid-range Android phones on mobile data.
3. **Small team.** Editors are not developers. Every monthly task had to be repeatable and every bulk change reversible.

## 2. Qalandar Shaoor Monthly (adult magazine)

### Content model
The site is not a blog with posts. It has its own content structure:

| Concept | How it is modelled | Scale |
|---|---|---|
| Issue | A taxonomy of monthly issues with its own cover image and page gallery | 160+ |
| Article | A custom content type linked to its issue, series and writer | 5,400+ |
| Series | Named multi-part columns, with types | 80+ series, 7 types |
| Writer | Writer taxonomy, with writer archives | 890 |
| Featured list | Hand-picked highlights across content types, with an audit check | n/a |
| Media | Cover images and page images | 25,000+ files |

Custom fields hold per-issue and per-article extras, and the home page highlights the latest issue, a "Today's Talk" extract and selected articles.

### Custom code
- **Managed code snippets** for the header, footer, logo motion and a slide-in mobile menu for RTL, so the purchased theme is never edited directly.
- **Custom REST endpoints** to read and write issue galleries, category and series images, home-page images, the featured list and its audit, and to clear the page cache in one call after a publish.
- **Archive pages** for all issues (year filter), series and topics, plus a "selected articles" page.

### Membership
- A free plan (a PDF copy by email) and a paid yearly plan that includes the printed copy.
- Article pages are visible to members only, while cover pages, issue pages and previews stay public.
- Thank-you, checkout, login, account and redirect pages, all styled to match.
- Payment gateways for card and PayPal are supported through the membership plugin.

### Safety and speed
- Page caching and minification, a CDN with firewall, login protection and spam filtering.
- A content-security policy that allows only the services the site actually uses.
- Image delivery in modern formats with responsive sizes.

## 3. Bachon Ka Qalandar Shaoor (children's magazine)

### Look and feel
A bright, emoji-friendly design: a sticky rainbow header, a topic mega-menu, a 3D topic "prism" on the home page, floating shapes and glassy cards on the issue gallery. Animated 5-6 second cover clips play on the gallery cards. Every interaction is tuned for small fingers: big targets, swipe on mobile, no hint text.

### Structure
- **65 issues, August 2021 to today**, about 1,300 published posts: 1,235 articles and 65 issue index pages.
- **Two category layers on every article:** one *topic* and one *issue*. About 18 topics (stories, prophets' stories, friends of Allah, science, scientists, poems, activities with maths, handwriting, thinking games, drawing school, riddles and crafts, letters from children, and more) and 65 issue categories.
- **Writers** are tags, so every writer has a page.
- **Pages:** home, magazine gallery, contact, and a full set of membership pages.
- The cover gallery has year and month filters, pagination and a download button per issue.

### Reader experience
- Articles show the original magazine pages in a custom scroller, with next and previous links between stories.
- Issue index pages are generated from a small data array, and automatically mark activity and drawing items with coloured badges.
- Newest cartoons from the YouTube channel appear on the home page through a small feed endpoint, with a safe fallback if YouTube is slow.
- A book library page (private, in development) with 3D book covers and an order form.

### Membership and promotion
- Free access offer for new readers with a live countdown banner.
- A paid yearly plan for the web edition.
- Branded login and registration pages, a phone and address captured at sign-up.

### Custom API
Small endpoints for compact menu and search data, an Urdu maths-question captcha for forms, the YouTube feed and an order path. All write paths are protected, and the feed endpoint is cache-controlled.

## 4. Editorial tools

### Issue publishing pipeline
A Python tool takes a magazine PDF and a small issue description file, renders the pages, resizes and compresses them to the same size standard as existing issues, uploads them, creates the issue category, the article posts and the issue index, then publishes in the right order with the right dates. It **creates drafts first and never publishes silently**. It was used to back-fill **29 older issues** in one run.

### Category Checker and bulk sync
- A web tool where editors open each article, tick its topic categories, leave a comment and mark it reviewed.
- A sync step builds a **dry-run plan**: how many posts change, what is added and removed per category, which items are held for a missing category.
- The apply step writes a **backup of every post before changing it**, and logs the result.
- This is how 220 category corrections were reviewed and applied across the archive, and how new categories (riddles and crafts) were added without losing anything.

### Editor Review
A read-only copy of the live site where an editor can write a comment under any block of text. All comments are kept in an append-only history and can be exported to Excel. The tool cannot change the website.

### YouTube search optimisation
Title, description, tag and thumbnail sets for the cartoon channel, and a cross-check that compares what is live against the plan.

## 5. The office system

Next to the websites, the office runs a subscription and delivery system for the printed magazine, supported as part of this engagement:

- **Subscribers:** master list with legacy codes, customer types (subscriber, agent, overseas, honorary, institutions and others), cities and areas in English and Urdu.
- **Subscriptions:** periods, copies, payment, delivery method, "care-of" parents, hold flags.
- **Monthly delivery run:** builds the month's delivery list from active, un-held subscriptions, including parent and care-of rules.
- **Tracking:** delivered, returned and pending, registered-post numbers, weight and postage slabs.
- **Printing:** mailing tags and delivery and post-office summaries as Crystal Reports; exports to Excel, Word, HTML and CSV.
- **Access:** staff logins with user levels and per-table permissions.

The data in this system is private and is not shown here.

## 6. Performance work

The children's site was visually rich, and that cost CPU. An audit with a headless browser on an emulated phone (390 by 844, 4x slower CPU, no cache) found 68 to 92 infinite animations per page, most of them off screen, plus per-frame layout from animated margins and positions.

**Pass 1 (one small script and style block, no content edits):**
- Pauses any infinite animation that is off screen, resumes it when it returns.
- Pauses everything when the tab is hidden.
- Pauses videos that leave the screen, and cancels video downloads on data-saver or slow connections.
- On phones and low-end devices, holds the most expensive ambient backgrounds still. Nothing is removed.

| Page | Main thread busy (idle) | Animations | Paints/s | Layouts/s |
|---|---|---|---|---|
| Home | 61% to 36% | 68 to 21 | 261 to 81 | 60 to 0 |
| Magazine | 62% to 34% | 92 to 17 | 912 to 180 | 59 to 0 |
| Article | 32% to 18% | 26 to 15 | 119 to 7 | 0 to 0 |

**Pass 2:**
- Layout-triggering animations rewritten as transforms with the same motion.
- Full-page animated gradient replaced by an opacity cross-fade (visually identical, pixel difference under 1 of 255).
- Auto-advancing carousels stop while off screen.
- Gallery videos far off screen are unloaded on low-memory phones and reloaded on return.
- Result: layouts while scrolling went from 16-25 per second to 1-2, and desktop raster work on the gallery dropped by about 73%.

**Images:** 23 oversized images re-compressed on the same URLs, 40 MB to 22 MB.

Every change had a backup, a rollback script and a before and after capture to check that nothing looked different.

## 7. Lessons learned

- On a heavily designed site, **animation cost is the first thing to measure**, not image size.
- Keep custom code in **snippets and small endpoints**, never in the theme, so updates stay safe.
- For archives with thousands of posts, **dry-run, backup, apply** is the only sane way to bulk-edit.
- A **read-only review copy** of the site gets better editor feedback than screenshots and email.

## 8. Technology summary

WordPress, custom content types and taxonomies, block theme and child theme, PHP snippets, custom REST endpoints, vanilla JS and CSS, membership plugin with card and PayPal gateways, Yoast SEO, Google Site Kit, page cache and minification, CDN and firewall, Python tooling, headless-browser testing, SQL Server and Classic ASP for the office system.

---

*Documentation only. No source code, credentials or personal data are included in this repository.*

© 2026 Shamshad Khalil. All rights reserved.
