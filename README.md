# Urdu Magazine Platform on WordPress

**Two production Urdu magazine websites, a 1,300-article digital archive, members-only reading, and the editorial tools behind them. Built and maintained for a Karachi publishing house.**

![WordPress](https://img.shields.io/badge/WordPress-custom%20build-21759B?logo=wordpress&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-custom%20snippets%20%26%20REST-777BB4?logo=php&logoColor=white)
![Python](https://img.shields.io/badge/Python-publishing%20pipeline-3776AB?logo=python&logoColor=white)
![RTL](https://img.shields.io/badge/Urdu-RTL%20typography-2E7D32)
![Membership](https://img.shields.io/badge/Membership-subscriptions-F57C00)
![SEO](https://img.shields.io/badge/SEO-Yoast%20%2B%20Site%20Kit-FF7A00)

> **Showcase repository.** This repo is documentation only. It contains no source code, no credentials and no personal data. A live walkthrough is available on request (see [Contact](#contact)).

## The two live sites

| Site | Audience | Link |
|---|---|---|
| **Qalandar Shaoor Monthly** | Adult readers: a spiritual and knowledge magazine, 160+ monthly issues | https://qalandarshaoormonthly.online |
| **Bachon Ka Qalandar Shaoor** | Children: a colourful monthly with stories, science, activities and cartoons | https://bachonkaqalandarshaoor.com |

![Children's magazine home page](docs/screenshots/bqs-home-desktop.png)

## The client's needs

A long-running Urdu magazine publisher wanted to move its printed monthly magazines online without losing what makes them special:

- A **searchable archive** of every issue and every article, organised by issue, topic, writer and series.
- **Correct Urdu typography** (right-to-left, Nastaliq and Naskh fonts) on phones, which is where most readers are.
- **Members-only reading** and subscriptions, with a free tier and paid plans, while keeping cover pages and previews public.
- A **kid-friendly, playful** design for the children's magazine, completely different from the calm look of the adult one.
- A site that stays **fast on cheap phones** and weak connections.
- Tools so a small editorial team can upload a new issue every month **with a simple routine**, and review categories and text safely.
- A **back office** (subscriber list, deliveries, postage, printed address tags) that runs next to the websites.

## The solution

### 1. Qalandar Shaoor Monthly (adult magazine)
- **Custom content model:** issues, articles, series, series types and writers are separate, linked content types. That is roughly **160 issues, 5,400 articles, 890 writers, 80+ named series and more than 25,000 media files**.
- **Issue pages** with the cover, the page images of each article and a "Today's Talk" highlight, plus an **all-issues archive** with year filtering.
- **Custom REST endpoints and code snippets** for image galleries per issue, category and series images, a hand-picked "featured" list with an audit check, and one-call cache clearing after each publish.
- **Custom header, footer and mobile menu** (slide-in RTL drawer, sticky bar, animated logo) added as managed code snippets, so the theme stays update-safe.
- **Membership:** free sign-up and a paid yearly plan, with article pages visible to members only. Card and PayPal payments are supported through the membership plugin.
- **Speed and safety stack:** page caching, minification, a CDN with firewall in front of the site, login protection, spam-proof contact forms and Google analytics.

![Adult magazine home page](docs/screenshots/qsm-home-desktop.png)
![All issues archive](docs/screenshots/qsm-issues-desktop.png)

### 2. Bachon Ka Qalandar Shaoor (children's magazine)
- **65 monthly issues (2021 to today)** published as roughly **1,300 posts** (about 1,235 articles plus 65 issue index pages) on a **custom block theme build**.
- **Hand-built, animated interface in a kid-friendly style:** 3D topic "prism" on the home page, a filterable cover gallery with **animated cover clips**, a sticky Urdu mega-menu with all topics and issues, and playful micro-interactions.
- **Two-layer categories:** every article has a *topic* (stories, science, prophets' stories, poems, activities such as maths and drawing, and more) and an *issue* (month and year). Visitors can browse either way.
- **Page-image reader:** each article shows the original magazine pages in a custom scroller, with next and previous navigation between stories.
- **Cartoon integration:** the YouTube channel's newest videos appear on the home page through a small custom feed endpoint, and 30+ story pages embed their matching cartoon.
- **Custom API endpoints** for menu and search data, an Urdu maths-question captcha for forms, and an order path for a book library that is in development.
- **Membership** with free promotional access for new readers, a countdown banner and a branded login.
- **Brand polish:** new logo, site icon and social-sharing image, set consistently across pages, menu, footer and SEO settings.

![Children's magazine issue gallery](docs/screenshots/bqs-magazine-desktop.png)
<p>
  <img src="docs/screenshots/bqs-home-mobile.png" alt="Children's magazine on mobile" width="260">
  <img src="docs/screenshots/qsm-home-mobile.png" alt="Adult magazine on mobile" width="260">
</p>

### 3. Editorial and publishing tools (built for the team)
- **Issue publishing pipeline (Python):** takes a magazine PDF and turns it into optimised page images, creates the article posts, the issue category and the issue index, and publishes in the right order. Used to **back-fill 29 older issues** in a single run, as drafts first so nothing goes live by mistake.
- **Category Checker (web tool):** lets editors review each article and tick its topic categories, add comments and mark items reviewed. Reviewed work can then be applied to the website in bulk.
- **Safe bulk category sync:** a dry-run report first (what would change, per category), an automatic backup of every post before any write, then the apply step. This is how **220 category fixes** were planned and applied across the archive.
- **Editor Review tool:** a read-only copy of the live site where an editor writes a comment under any text block. Comments are exported to Excel, and the tool never writes back to the website.
- **YouTube search-optimisation toolkit:** title, description, tag and thumbnail sets for the cartoon channel, with a cross-check that compares what is live against the plan.

### 4. The office system (back office)
The publishing house also runs a database-backed **subscription and delivery system** for the printed magazine, supported next to the websites:
- Subscriber master with city, area, delivery method and "care-of" parents, with tens of thousands of subscription and delivery records.
- A monthly **Create Delivery** run that builds the delivery list from active, un-held subscriptions.
- Delivered, returned and pending tracking; registered-post numbers, weights and postage.
- **Printed mailing tags and delivery summaries** (Crystal Reports) and Excel, Word and CSV exports.
- User levels and per-table permissions for office staff.

## Architecture

```mermaid
flowchart LR
  subgraph Readers
    R1[Readers on phones and desktops]
  end
  subgraph Edge
    CF[CDN + firewall + caching]
  end
  subgraph QSM[Qalandar Shaoor Monthly - WordPress]
    A1[Custom content types:<br/>issues, articles, series, writers]
    A2[Custom snippets and REST endpoints]
    A3[Membership and subscriptions]
  end
  subgraph BQS[Bachon Ka Qalandar Shaoor - WordPress]
    B1[Custom block theme + hand-built UI]
    B2[Topic + issue categories, cover gallery]
    B3[Membership, custom API, YouTube feed]
  end
  subgraph Tools[Editorial tools]
    T1[Python issue pipeline<br/>PDF to pages to posts]
    T2[Category Checker + bulk sync<br/>dry-run, backup, apply]
    T3[Editor Review copy of the site]
  end
  subgraph Office[Office back office]
    O1[(Subscribers and deliveries<br/>SQL database)]
    O2[Staff web app + printed tags and reports]
  end
  R1 --> CF --> QSM
  CF --> BQS
  T1 -->|REST, drafts first| BQS
  T2 -->|REST, with backups| BQS
  T3 -.read only.-> BQS
  O2 --> O1
  QSM --- Yt[YouTube, Google analytics, payments]
  BQS --- Yt
```

## Tech stack

| Area | Technology |
|---|---|
| CMS | WordPress (custom content types and taxonomies, block theme, child theme) |
| Custom code | PHP snippets, custom REST endpoints, vanilla JavaScript and CSS (no heavy front-end frameworks) |
| Membership and payments | Membership plugin with free and paid plans, card and PayPal gateways |
| SEO and analytics | Yoast SEO, Google Site Kit, structured social-sharing images |
| Performance and security | Page caching and minification, CDN and firewall, login protection, spam filtering |
| Forms | Contact forms with an Urdu maths captcha |
| Publishing tools | Python (image processing, REST automation), small web apps, headless-browser snapshots |
| Office system | SQL Server database, Classic ASP staff app, Crystal Reports |
| Languages | Urdu (RTL) and English |

## Results

- **Complete digital archive:** 65 children's issues and 160+ adult issues, browsable by issue, topic, writer and series.
- **A repeatable monthly routine:** a documented, step-by-step publishing process. The pipeline removes most of the manual image and post work.
- **Safer changes:** every bulk edit starts as a dry run and keeps a backup of each post, with a rollback script.
- **Mobile performance:** the children's site had around 70 to 90 always-running animations per page. After a performance pass, measured on an emulated mid-range phone (4x slower CPU):

| Page | Main-thread busy (idle) | Animations running | Paints per second |
|---|---|---|---|
| Home | 61% to 36% | 68 to 21 | 261 to 81 |
| Magazine gallery | 62% to 34% | 92 to 17 | 912 to 180 |
| Article | 32% to 18% | 26 to 15 | 119 to 7 |

  A second pass removed per-frame layout work while scrolling (about 16-25 layouts per second down to 1-2) and cut desktop gallery raster work by about 73%. The look of the site did not change.
- **Images:** 23 oversized images re-compressed, 40 MB to 22 MB, on the same URLs.
- **SEO and branding:** consistent logo, icon, social-sharing image and site name across pages and SEO settings; Urdu language and direction set site-wide; Google analytics connected through Site Kit.

## Live site links

- Qalandar Shaoor Monthly: https://qalandarshaoormonthly.online
- Bachon Ka Qalandar Shaoor: https://bachonkaqalandarshaoor.com
- More detail: [docs/CASE-STUDY.md](docs/CASE-STUDY.md)

## Who is this for?

- Publishers, newspapers and magazines that want an online archive and members-only reading.
- Urdu, Arabic and other RTL websites that need correct typography and fast mobile pages.
- Organisations that need WordPress customised with their own content model, membership, forms and editorial workflow.
- Teams that want a safe, repeatable way to bulk-edit large WordPress archives.

## What I can build for you

- Custom WordPress sites and themes, RTL and Urdu typography.
- Custom content types, membership, subscriptions and paid content.
- Speed and mobile performance audits and fixes.
- Content migration and publishing automation, including bulk and safe bulk-edit tools.
- Small internal web tools and back-office systems that work next to your website.

## Contact

**Shamshad Khalil**: https://github.com/shamshadkhalil

Open an issue on this repository or message me through my GitHub profile for a walkthrough or a quote.

## Note

This repository is documentation only. All client data, member information and source code stay private. The two live sites are public and linked above.

© 2026 Shamshad Khalil. All rights reserved.
