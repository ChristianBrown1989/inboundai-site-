# Weekly Master Report — 2026-12-06

## Site Audit Results

### Jacksonville — jacksonvillewaterdamagepros.com
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | All 11 pages |
| Meta description | ⚠️ 10/11 | Missing: thank-you.html |
| Meta keywords | ❌ FAIL | Missing on ALL 11 pages |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url missing on ALL 11 pages |
| Sitemap | ⚠️ 9/10 | index.html not listed in sitemap.xml |
| Robots.txt | ✅ Pass | Allows all crawlers, sitemap linked |
| Schema markup | ⚠️ 9/11 | Missing on: sewage-backup-jacksonville.html, thank-you.html |
| Lazy loading | ❌ FAIL | No `loading="lazy"` on any images across all pages |
| Render-blocking scripts | ⚠️ 2 | 2 script tags without defer/async on index.html |
| Broken local files | ✅ Pass | No broken internal references |

### Nashville — nashvillewaterdamagepros.com
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | All 15 pages |
| Meta description | ⚠️ 14/15 | Missing: thank-you.html |
| Meta keywords | ❌ FAIL | Missing on ALL 15 pages |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url missing on ALL 15 pages |
| Sitemap | ❌ FAIL | 9/14 pages — 5 MISSING: index.html, insurance-claim, hardwood-floor, water-damage-cost, commercial |
| Robots.txt | ✅ Pass | Allows all crawlers, sitemap linked |
| Schema markup | ❌ FAIL | Only 7/15 pages (46%) — 8 pages missing schema |
| Lazy loading | ❌ FAIL | No `loading="lazy"` on any images across all pages |
| Render-blocking scripts | ⚠️ 2 | 2 script tags without defer/async on index.html |
| Broken local files | ✅ Pass | No broken internal references |

### Cincinnati — cincinnatiwaterdamagepros.com
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | All 10 pages |
| Meta description | ⚠️ 9/10 | Missing: thank-you.html |
| Meta keywords | ❌ FAIL | Missing on ALL 10 pages |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url missing on ALL 10 pages |
| Sitemap | ⚠️ 8/9 | index.html not listed in sitemap.xml |
| Robots.txt | ✅ Pass | Allows all crawlers, sitemap linked |
| Schema markup | ✅ 9/10 | Missing only: thank-you.html |
| Lazy loading | ❌ FAIL | No `loading="lazy"` on any images across all pages |
| Render-blocking scripts | ⚠️ 2 | 2 script tags without defer/async on index.html |
| Broken local files | ✅ Pass | No broken internal references |

### HAKD — hakd.app (Next.js)
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | Set in layout.js metadata export |
| Meta description | ✅ Pass | Set in layout.js metadata export |
| Meta keywords | N/A | Next.js App Router; not critical for modern SEO |
| OG tags | ⚠️ Partial | og:title, og:description, og:url ✅ — og:image ❌ /public/og-image.png MISSING |
| Sitemap | ✅ Pass | Dynamic sitemap.js covers static + DB-driven articles/listings |
| Robots.txt | ✅ Pass | robots.js allows all crawlers + AI bots (Perplexity, GPTBot, ClaudeBot) |
| Schema markup | ✅ Pass | WebSite + Person schema in layout.js |
| Lazy loading | ✅ Pass | Next.js Image component handles optimization |
| Broken local files | ✅ Pass | No broken internal references |

### InboundAI — inboundai-site-
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | Present on index.html |
| Meta description | ✅ Pass | Present on index.html |
| Meta keywords | ❌ FAIL | Missing on index.html |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url all MISSING |
| Sitemap | N/A | Single-page site — no sitemap.xml found |
| Robots.txt | N/A | No robots.txt found |
| Schema markup | ❌ FAIL | No LocalBusiness/Organization schema found |
| Broken local files | ✅ Pass | No broken internal references |

---

## Deploy Queue

No new commits to any repository in the past 7 days.

| Repo | Last Commit | Action Needed |
|---|---|---|
| jacksonville-water-damage | No recent commits | None |
| nashville-water-damage | No recent commits | None |
| cincinnati-water-damage | No recent commits | None |
| hakd-site | No recent commits | None |
| inboundai-site- | 2026-11-29 `chore: weekly master report` | None (report commit only) |

---

## Broken Affiliate Links (HAKD)

### 🚨 CRITICAL — Netlify Placeholder URL in Production
**URL:** `https://deluxe-moxie-d4016f.netlify.app`
**Status:** Likely a staging/placeholder URL that was never replaced
**Impact:** This is the **primary CTA button** across the entire HAKD site — referenced in **10+ locations**:
- `app/layout.js` — Nav bar "Assessment" link, mobile nav, desktop CTA button (lines 62, 77, 80, 106)
- `app/page.js` — Homepage hero CTA, EMM banner, secondary CTA (lines 70, 196, 226)
- `app/articles/[slug]/page.js` — Article sidebar CTA (line 201)
- `app/articles/category/[category]/page.js` — Category page EMM banner (line 182)
- `app/articles/page.js` — Articles listing EMM banner (line 143)

**Action Required:** Replace `https://deluxe-moxie-d4016f.netlify.app` with the real production assessment URL (Typeform, Jotform, or Everfit assessment link) across all files.

### Other External Links (Appear Valid)
| Link | Status |
|---|---|
| https://calendly.com/christianb3/15-minute-discovery-call | Likely valid — Calendly link |
| https://coach.everfit.io/package/GL583637 | Appears valid — Everfit coaching package |
| https://coach.everfit.io/package/KX912574 | Appears valid — Everfit training package |
| https://fonts.googleapis.com | Valid — Google Fonts |

---

## Monthly Summary

Monthly summary scheduled for 1st of month. (Today is December 6, 2026)

---

## THIS WEEK'S TOP 5 PRIORITIES

### 1. 🚨 Fix HAKD Netlify Placeholder CTA — IMMEDIATE REVENUE IMPACT
The EMM Assessment CTA button (`deluxe-moxie-d4016f.netlify.app`) is broken or staging-only and appears across 10+ pages sitewide including the nav and homepage hero. Every visitor clicking the primary CTA lands on a Netlify random subdomain. Replace with the real assessment URL immediately. This is likely costing coaching conversions daily.

### 2. Add OG Tags to All 3 Rank-and-Rent Sites (Jacksonville, Nashville, Cincinnati)
All 36 pages across the 3 water damage sites are missing og:title, og:description, og:image, and og:url. This blocks social sharing previews and hurts click-through when links are shared. A bulk find/replace script can inject these in one pass. Fixes all 3 sites at once.

### 3. Fix Nashville Sitemap — 5 Pages Not Indexed
Nashville is missing 5 pages from sitemap.xml including index.html, the commercial page, and 3 high-value content pages (insurance claims, hardwood floors, restoration cost). Google may not be crawling/ranking these pages. Update sitemap.xml to include all content pages.

### 4. Add Schema Markup to Nashville's Missing 8 Pages
Nashville schema coverage is only 46% (7/15 pages). Storm damage, Brentwood, Mold remediation, Franklin, Basement flooding, Sewage backup, and Murfreesboro pages all lack LocalBusiness schema. This hurts local pack rankings. Copy schema block from an existing page and update the page-specific fields.

### 5. Add OG Image to HAKD + Fix InboundAI SEO Basics
HAKD is missing `/public/og-image.png` — when links to hakd.app are shared, there's no preview image. Create a 1200×630 branded image and add to /public/. For InboundAI site, add OG tags and LocalBusiness/Organization schema to index.html to improve discoverability.

---

*Report generated: 2026-12-06 | Next full monthly summary: 2027-01-01*
