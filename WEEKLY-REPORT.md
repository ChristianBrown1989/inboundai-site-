# Weekly Master Report — 2026-11-29

## Site Audit Results

### Jacksonville — jacksonvillewaterdamagepros.com
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | All 11 pages |
| Meta description | ⚠️ 10/11 | Missing: thank-you.html |
| Meta keywords | ❌ FAIL | Missing on ALL 11 pages |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url missing on ALL 11 pages |
| Sitemap | ✅ Pass | 10/10 content pages covered (thank-you intentionally excluded) |
| Robots.txt | ✅ Pass | Allows all crawlers, sitemap linked |
| Schema markup | ⚠️ 9/11 | Missing on: sewage-backup-jacksonville.html, thank-you.html |
| Lazy loading | ❌ FAIL | No `loading="lazy"` on any images across all pages |
| Broken local files | ✅ Pass | styles.css + all HTML cross-links verified present |

### Nashville — nashvillewaterdamagepros.com
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | All 15 pages |
| Meta description | ⚠️ 14/15 | Missing: thank-you.html |
| Meta keywords | ❌ FAIL | Missing on ALL 15 pages |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url missing on ALL 15 pages |
| Sitemap | ❌ FAIL | 10/15 pages — 4 content pages MISSING: hardwood-floor-water-damage-nashville, insurance-claim-water-damage-nashville, commercial-water-damage-nashville, water-damage-restoration-cost-nashville |
| Robots.txt | ✅ Pass | Allows all crawlers, sitemap linked |
| Schema markup | ⚠️ 7/15 | Missing on: basement-flooding, brentwood, franklin, mold-remediation, murfreesboro, sewage-backup, storm-damage, thank-you |
| Lazy loading | ❌ FAIL | No `loading="lazy"` on any images across all pages |
| Broken local files | ✅ Pass | styles.css + all HTML cross-links verified present |

### Cincinnati — cincinnatiwaterdamagepros.com
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | All 10 pages |
| Meta description | ⚠️ 9/10 | Missing: thank-you.html |
| Meta keywords | ❌ FAIL | Missing on ALL 10 pages |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url missing on ALL 10 pages |
| Sitemap | ✅ Pass | 9/9 content pages covered (thank-you intentionally excluded) |
| Robots.txt | ✅ Pass | Allows all crawlers, sitemap linked |
| Schema markup | ⚠️ 9/10 | Missing: thank-you.html only |
| Lazy loading | ❌ FAIL | No `loading="lazy"` on any images across all pages |
| Broken local files | ✅ Pass | styles.css + all HTML cross-links verified present |

### HAKD — hakd.app (Next.js)
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | Set in layout.js metadata export |
| Meta description | ✅ Pass | Set in layout.js metadata export |
| Meta keywords | N/A | Next.js App Router; not critical for modern SEO |
| OG tags | ⚠️ Partial | og:title, og:description, og:url ✅ — og:image ❌ MISSING (no og-image.png in /public/) |
| Sitemap | ✅ Pass | Dynamic sitemap.js covers static + DB-driven articles/listings |
| Robots.txt | ✅ Pass | robots.js — allows all crawlers + explicit AI bot allowance (PerplexityBot, GPTBot, ClaudeBot) |
| Schema markup | ✅ Pass | WebSite + Person schema in layout.js |
| Lazy loading | ✅ Pass | Next.js Image component handles optimization |
| Broken local files | ✅ Pass | No broken internal references detected |

### InboundAI — inboundai-site-
| Check | Status | Notes |
|---|---|---|
| Title tag | ✅ Pass | Present on index.html |
| Meta description | ✅ Pass | Present on index.html |
| Meta keywords | ❌ FAIL | Missing |
| OG tags | ❌ FAIL | og:title, og:description, og:image, og:url ALL missing |
| Sitemap | ❌ FAIL | No sitemap.xml exists |
| Robots.txt | ❌ FAIL | No robots.txt exists |
| Schema markup | ❌ FAIL | No JSON-LD schema markup |
| Lazy loading | N/A | Single-page site, no above-fold images to defer |
| Broken local files | ✅ Pass | No local asset references |

---

## Deploy Queue

| Repo | Commits (last 7 days) | Action Needed |
|---|---|---|
| jacksonville-water-damage | 0 new commits | No deploy needed |
| nashville-water-damage | 0 new commits | No deploy needed |
| cincinnati-water-damage | 0 new commits | No deploy needed |
| hakd-site | 0 new commits | No deploy needed |
| inboundai-site- | 1 commit (2026-11-22: `chore: weekly master report 2026-11-22`) | Automated report only — no content changes |

**No repos have new feature/content commits requiring manual deployment this week.**

---

## Broken Affiliate Links (HAKD)

External links scanned from `/app` directory:

| URL | Domain | Status |
|---|---|---|
| https://deluxe-moxie-d4016f.netlify.app | Netlify (EMM Assessment) | ⚠️ Could not verify (proxy restricted) — domain pattern looks valid |
| https://coach.everfit.io/package/GL583637 | Everfit (Monthly Coaching) | ⚠️ Could not verify (proxy restricted) — legitimate coaching platform |
| https://coach.everfit.io/package/KX912574 | Everfit (Monthly Training) | ⚠️ Could not verify (proxy restricted) — legitimate coaching platform |
| https://calendly.com/christianb3/15-minute-discovery-call | Calendly | ⚠️ Could not verify (proxy restricted) — standard Calendly URL pattern |
| https://fonts.googleapis.com | Google Fonts | ✅ Standard CDN, no issues |
| https://fonts.gstatic.com | Google Fonts | ✅ Standard CDN, no issues |

**No obviously dead domains, placeholder URLs, or suspicious affiliate links detected.** Outbound verification was blocked by the execution proxy — manually open each Everfit package link and the Netlify EMM Assessment link to confirm they're live.

---

## Monthly Summary

Monthly summary scheduled for 1st of month (next run: 2026-12-01).

---

## THIS WEEK'S TOP 5 PRIORITIES

### 1. 🔴 InboundAI — Add Full SEO Foundation (Highest Revenue Impact)
The product site for your AI calling business has the worst SEO of all 5 sites. Add OG tags (og:title, og:description, og:image, og:url), JSON-LD schema (SoftwareApplication or LocalBusiness), sitemap.xml, and robots.txt to index.html. InboundAI is a scalable revenue product — every organic visitor matters.

### 2. 🔴 Nashville — Fix Sitemap (4 Content Pages Not Indexed)
Four revenue-generating pages are invisible to Google: `hardwood-floor-water-damage-nashville`, `insurance-claim-water-damage-nashville`, `commercial-water-damage-nashville`, `water-damage-restoration-cost-nashville`. Add these to sitemap.xml immediately. These are high-intent commercial keywords losing rank juice every day they're uncrawled.

### 3. 🟠 All 3 Rank-and-Rent Sites — Add OG Tags Sitewide
Zero OG tags across 36 pages on Jacksonville, Nashville, and Cincinnati. This kills social sharing CTR and reduces how well AI tools (ChatGPT, Perplexity) cite these pages. Batch-add `og:title`, `og:description`, `og:image`, and `og:url` to every HTML file. Use the existing meta description as `og:description` and the site's hero image as `og:image`.

### 4. 🟠 HAKD — Create og-image.png for Social Shares
The OG image is missing from `/public/`. Every HAKD article share on social media renders a blank card instead of a branded preview. Create a 1200×630 branded og-image.png and add `og:image` to layout.js. High-leverage for newsletter growth and social traction.

### 5. 🟡 Nashville — Add Schema Markup to 7 Missing Pages
basement-flooding, brentwood, franklin, mold-remediation, murfreesboro, sewage-backup, and storm-damage pages have no LocalBusiness/Service schema. Nashville has the worst schema coverage of the 3 rank-and-rent sites (53%). Copy the schema block from a passing page and update the service name and URL on each missing page.
