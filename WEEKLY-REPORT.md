# Weekly Master Report — 2026-12-13

## Site Audit Results

### Jacksonville — jacksonvillewaterdamagepros.com
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | All 11 pages have titles |
| Meta description | ✅ 10/11 | thank-you.html has no meta description |
| Meta keywords | ❌ FAIL | Missing on ALL 11 pages — same as last week, unresolved |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url missing on ALL 11 pages — unresolved |
| Sitemap | ✅ Pass | 10 URLs including homepage as "/" — all content pages covered, thank-you correctly excluded |
| Robots.txt | ✅ Pass | Allows all crawlers, sitemap URL linked |
| Schema markup | ⚠️ 9/10 | Missing on: sewage-backup-jacksonville.html (content page needs schema) |
| Lazy loading | ❌ FAIL | No images present in HTML — no lazy loading needed |
| Render-blocking scripts | ✅ Pass | Only JSON-LD scripts, no external render-blocking |
| Broken local files | ✅ Pass | styles.css exists, all HTML cross-links valid |

### Nashville — nashvillewaterdamagepros.com
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | All 15 pages |
| Meta description | ✅ 14/15 | thank-you.html missing description |
| Meta keywords | ❌ FAIL | Missing on ALL 15 pages — unresolved from last week |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url missing on ALL 15 pages — unresolved |
| Sitemap | ❌ FAIL | 10/14 — 4 money pages NOT in sitemap: commercial-water-damage-nashville, hardwood-floor-water-damage-nashville, insurance-claim-water-damage-nashville, water-damage-restoration-cost-nashville |
| Robots.txt | ✅ Pass | Allows all crawlers, sitemap URL linked |
| Schema markup | ❌ FAIL | Only 7/15 pages (47%) — MISSING on: basement-flooding, brentwood-water-damage, franklin-water-damage, mold-remediation, murfreesboro-water-damage, sewage-backup, storm-damage |
| Lazy loading | ❌ FAIL | No images present — not applicable |
| Broken local files | ✅ Pass | No broken internal references |

### Cincinnati — cincinnatiwaterdamagepros.com
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | All 10 pages |
| Meta description | ✅ 9/10 | thank-you.html has no description |
| Meta keywords | ❌ FAIL | Missing on ALL 10 pages — unresolved |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url missing on ALL 10 pages — unresolved |
| Sitemap | ✅ Pass | 9 URLs — homepage "/" included, all 8 content pages covered, thank-you correctly excluded |
| Robots.txt | ✅ Pass | Allows all crawlers, sitemap URL linked |
| Schema markup | ✅ 9/10 | Only thank-you.html missing schema (acceptable) |
| Lazy loading | N/A | No images in HTML |
| Broken local files | ✅ Pass | No broken internal references |

### HAKD — hakd.app (Next.js / Vercel)
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | metadata export in layout.js and per-page |
| Meta description | ✅ Pass | Descriptive per-page metadata on all routes |
| Meta keywords | N/A | Not used in modern SEO; App Router handles signals differently |
| OG tags | ⚠️ Partial | og:title ✅ og:description ✅ og:url ✅ — **og:image ❌ MISSING SITEWIDE** — no og-image.png in /public/, no image URL in layout.js openGraph block |
| Sitemap | ✅ Pass | Dynamic sitemap.js — covers static routes + DB articles + directory listings + city/category matrix |
| Robots.txt | ✅ Pass | robots.js — allows all crawlers + AI bots (Perplexity, GPTBot, ClaudeBot, Google-Extended) |
| Schema markup | ✅ Pass | WebSite schema + Person schema in layout.js; Article schema likely from per-article pages |
| Performance | ✅ Pass | Next.js handles Image optimization, code splitting, font preconnects |
| Broken local files | ✅ Pass | No broken internal references detected |

### InboundAI — inboundai.app (Cloudflare Pages)
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | "InboundAI — Every Missed Call Is a Job You Didn't Get" |
| Meta description | ✅ Pass | Descriptive product description present |
| Meta keywords | ❌ FAIL | Missing |
| OG tags | ❌ FAIL | ALL 4 OG tags missing (og:title, og:description, og:image, og:url) |
| Sitemap | ❌ FAIL | **NO sitemap.xml exists** |
| Robots.txt | ❌ FAIL | **NO robots.txt exists** |
| Schema markup | ❌ FAIL | No JSON-LD schema (SoftwareApplication or LocalBusiness) |
| Performance | ✅ Pass | No images, single-file HTML, inline CSS, minimal external deps |
| Broken local files | ✅ Pass | All hrefs are external or hash anchors — no broken local refs |

---

## Deploy Queue

**No new commits in the last 7 days across any repo.**

| Repo | Recent Commits (7d) | Deploy Needed |
|---|---|---|
| jacksonville-water-damage | None | No |
| nashville-water-damage | None | No |
| cincinnati-water-damage | None | No |
| hakd-site | None | No |
| inboundai-site- | None (last: weekly report 2026-12-06) | No |

No deployments needed this week.

---

## Broken Affiliate Links (HAKD)

External links found in HAKD (hakd-site/app/):

| URL | Location | Status | Notes |
|---|---|---|---|
| `https://deluxe-moxie-d4016f.netlify.app` | layout.js, page.js (5+ instances) | ⚠️ FLAGGED | Random Netlify auto-generated subdomain for EMM Assessment — used in announce bar, main nav, hero CTA, and footer. If this tool is permanent, should live on branded domain (e.g. assessment.hakd.app). Cannot verify live status from this environment. |
| `https://coach.everfit.io/package/GL583637` | layout.js footer | Unknown | Monthly Coaching package link |
| `https://coach.everfit.io/package/KX912574` | layout.js footer | Unknown | Monthly Training package link |
| `https://calendly.com/christianb3/15-minute-discovery-call` | layout.js footer | Unknown | Discovery call booking |

**Action required:** Manually verify the Netlify URL (`deluxe-moxie-d4016f.netlify.app`) loads correctly. If the EMM Assessment ever gets unpublished from that Netlify subdomain, all HAKD CTAs break simultaneously.

---

## Monthly Summary

Monthly summary scheduled for 1st of month. *(Next run: 2027-01-01)*

---

## THIS WEEK'S TOP 5 PRIORITIES

### 1. 🔴 Add sitemap.xml + robots.txt to InboundAI site
**Revenue impact: HIGH** — Google cannot reliably crawl or index inboundai.app without these files. Every organic visitor who lands on the site for "AI answering service for contractors" is potential pipeline. Add a single-page sitemap.xml and a permissive robots.txt. 30-minute fix, lasts forever.

**Files to create:**
- `inboundai-site-/sitemap.xml` (single URL: https://inboundai.app/)
- `inboundai-site-/robots.txt` (allow all, link sitemap)

### 2. 🔴 Add OG tags + schema to InboundAI index.html
**Revenue impact: HIGH** — When prospects share the InboundAI URL in Slack, text, or email, it shows as a bare link with no preview. OG tags fix this. Add og:title, og:description, og:image, og:url in `<head>`. Also add `SoftwareApplication` JSON-LD schema to tell Google what InboundAI is.

### 3. 🟠 Fix Nashville sitemap — add 4 missing money pages
**Revenue impact: HIGH** — Four high-intent pages are not in Nashville's sitemap and may not be indexed: `commercial-water-damage-nashville`, `hardwood-floor-water-damage-nashville`, `insurance-claim-water-damage-nashville`, `water-damage-restoration-cost-nashville`. These are the pages people search for when they're ready to call. Add them to `nashville-water-damage/sitemap.xml` immediately.

### 4. 🟠 Add OG tags to all 3 rank-and-rent sites (Jacksonville, Nashville, Cincinnati)
**Revenue impact: MEDIUM-HIGH** — Every page across all 3 sites is missing OG social tags. This kills click-through rates from any shared links or social signals. A script can patch all 36 HTML files in one pass. Priority order: Nashville (highest traffic potential, most pages), Jacksonville, Cincinnati.

### 5. 🟡 Add og:image to HAKD sitewide + verify EMM Assessment URL
**Revenue impact: MEDIUM** — HAKD has no og:image anywhere on the site. Twitter/X cards default to plain text. Create a 1200×630 social image, add it to `/public/og-image.png`, and add `images: [{ url: 'https://hakd.app/og-image.png' }]` to the openGraph block in `app/layout.js`. Also: manually verify the Netlify EMM Assessment URL is live — if that link breaks, all HAKD CTAs break.
