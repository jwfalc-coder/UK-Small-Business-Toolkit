# UK Small Business Toolkit: Handover Document

> **For Claude Code sessions:** read this document fully before touching any file. All conventions, decisions and pending tasks are recorded here. Do not deviate from established patterns without updating this file, and add a dated entry to the change log (section 12) for every change you make.

---

## 1. Project overview

UK Small Business Toolkit is a free site of 18 tools for UK limited company directors, sole traders, freelancers and small business owners, each on its own page with editorial content. Fourth site in the portfolio, monetised through Google AdSense.

**Tech stack:** self-contained static HTML files. No framework, no build step. Chart.js from jsDelivr on chart pages. Shared styles in `styles.css`, shared figures, calculations and UI in `utils.js`.

**Repository:** `https://github.com/jwfalc-coder/UK-Small-Business-Toolkit` (public)

**Live URL:** https://smallbusinesstoolkit.uk

---

## 2. Current status (17 December 2026)

- 24 HTML files: 18 tool pages, homepage, about, privacy, contact, 404 and `_template.html`. 22 URLs in `sitemap.xml`.
- Hosting: Cloudflare Pages, project `uk-small-business-toolkit`, linked to this repo. Every push to `main` deploys to live automatically. Domain registered at Fasthosts (renews 17 April 2027).
- URLs are extensionless everywhere (see section 7).
- All calculators work. Until 17 December 2026 none did, because `utils.js` had a syntax error from launch (see the change log).
- Figures checked against GOV.UK for 2026/27 in December 2026. Footer year 2026.
- Google Analytics 4 (G-MR0P3D6N1W), loaded only after the visitor accepts the site's own cookie banner (localStorage key `sbt-cookie`).
- AdSense script (ca-pub-5601434022793924) on every page. No manual ad units; ads rely on Auto ads.
- `ads.txt` live and correct: `google.com, pub-5601434022793924, DIRECT, f08c47fec0942fa0`
- Formspree contact form live (xwvaovlg).
- `_redirects` sends `/home`, `/index`, `/_template` and `/README.md` to `/` with 301s.
- No em dashes anywhere in the repo.
- Favicon in place and all tool pages fully styled (section 10).

### AdSense
- Application submitted April 2026. The account showed "wasn't approved" from 22 April 2026 with no reason given. Broken calculators on this site are a likely cause.
- All four sites were fixed on 17 December 2026 (see the change log) and the account is being resubmitted for review from 17 December 2026. Record the outcome here when it arrives.
- Google's consent message (AdSense Privacy & messaging) must be switched on for UK visitors; the privacy page already describes it. The custom banner gates GA only.

### Analytics note
GA4 shows very little data. The tag is correct, but GA loads only after Accept, and the site had about 3 search clicks a month with no working tools. Expected, not a tag fault.

### Search Console
- Property: smallbusinesstoolkit.uk. Sitemap: https://smallbusinesstoolkit.uk/sitemap.xml (last read by Google 21 May 2026).
- After the 17 December 2026 URL fix, resubmit the sitemap, press "Validate fix" on the "Page with redirect" report and request indexing for the homepage.

---

## 3. Design system (confirmed: Option C, modern B2B product)

Do not change without explicit instruction.

| Token | Value |
|-------|-------|
| Accent | `#d97706` (amber) |
| Page background | `#f0f4f8` (grey-blue) |
| Card background | `#ffffff` |
| Slate (secondary) | `#1e3a5f` |
| Text primary | `#0f172a` |
| Heading font | Outfit |
| Body font | Inter |

Fonts load through non-blocking `media="print"` link tags with preconnect; no `@import` in styles.css. Icons are inline SVG line icons in the amber palette. `.table-wrap` scrolls sideways on phones.

**Prohibited:** gradient text, gradient logos, emoji icons, em dashes (including " -- " used as a dash), lorem ipsum, TODO comments.

---

## 4. SEO status

- Canonical tags, `og:url` and JSON-LD URLs on every page, extensionless. The 404 page is noindex with no canonical.
- OG tags and complete meta descriptions on all pages.
- FAQPage (5 questions each), BreadcrumbList and WebApplication schema on all 18 tool pages. WebSite and WebPage schema elsewhere.
- `sitemap.xml`: 22 extensionless URLs, lastmod 2026-12-17. `robots.txt` allows all and lists the sitemap. `llms.txt` up to date.

---

## 5. Tool inventory (18 tools, 5 categories, as on the homepage)

- **Company Tax & Finance (5):** corporation-tax-calculator, ltd-company-cost-calculator, sole-trader-vs-ltd, business-mileage-calculator, capital-allowances-calculator
- **VAT & Invoicing (4):** vat-calculator, vat-return-calculator, invoice-generator, flat-rate-scheme-calculator
- **Companies House & Compliance (4):** companies-house-deadlines, late-filing-penalty-calculator, mtd-checker, business-structure-guide
- **Payroll & Employment (3):** statutory-pay-calculator, national-living-wage-checker, director-loan-calculator
- **Pricing & Profitability (2):** break-even-calculator, profit-margin-calculator

---

## 6. Tax year rates (2026/27)

Shared figures live in `utils.js` in named objects: `CT` (corporation tax), `IT` (income tax, NI, dividends), `VAT`, `NMW`, `LFP` (late filing penalties), `MTD`, plus statutory pay, mileage, capital allowances, Companies House fees and interest rates. Pages also carry figures in editorial text and FAQ schema.

- Corporation tax 19% to £50,000, 25% above £250,000, marginal relief between
- Personal allowance £12,570; Class 4 NI 6% main rate
- Dividend tax 10.75%, 35.75%, 39.35%; s455 35.75% for loans from 6 April 2026
- Employer NI 15% above £5,000
- NLW (21+) £12.71; 18 to 20 £10.85; under 18 and apprentices £8.00
- SSP £123.25 a week (or 80% of earnings if lower), from day one, no lower earnings limit
- SMP/SPP/ShPP/SAP £194.32 a week; Small Employers' Relief 109%
- Mileage, cars and vans: 55p a mile (raised June 2026, backdated to 6 April)
- Main pool WDA 14%, plus the new 40% first-year allowance
- VAT registration £90,000
- Companies House: confirmation statement £50, incorporation £100 (from 1 February 2026)
- Official rate of interest 3.75%; HMRC late payment interest base plus 4% (8% from 24 November 2026)
- CT600 late filing penalties £200 / £400 for returns due from 1 April 2026
- MTD for Income Tax live from April 2026; 2028 stage legislated

---

## 7. URLs and deployment

Cloudflare Pages serves every page without `.html` and redirects the `.html` form. Canonicals, `og:url`, JSON-LD, `sitemap.xml`, `llms.txt` and all internal links use the extensionless, root-relative form (`/vat-calculator`, homepage `/`). Files on disk keep `.html`.

`_template.html` is the starting point for new pages; copy it, then set the canonical, links and schema. It is redirected away from public view. Do not add a `/* /404.html 404` catch-all; Cloudflare serves `404.html` on its own.

Cloudflare Pages build command `exit 0`, output directory root `/`.

```
Branch -> commit -> pull request -> Josh reviews and merges -> Cloudflare deploys main
```

Never push straight to `main`.

---

## 8. How to update

### Each April (new tax year)
Update `utils.js` first, then each page's editorial text and FAQ schema:
- Corporation tax rates and marginal relief thresholds
- Income tax bands, Class 4 NI, employer NI rate and secondary threshold, Employment Allowance
- Dividend rates and s455 rate
- NLW/NMW rates (also the NLW checker table and its percentage changes)
- SSP, SMP, SPP, ShPP, SAP and Small Employers' Relief (check Employment Rights Act changes)
- VAT registration threshold and flat rate percentages
- Business mileage rates (these can change mid-year, as in June 2026)
- Capital allowances: AIA limit, WDA, first-year allowances
- Companies House fees, HMRC interest rates, late filing penalties
- MTD dates
- All year labels, "Last updated" lines and the footer year

Grep for last year's numbers as well as the year label; old figures often sit beside a new year string.

### Checks before every commit
```bash
grep -rn $'\u2014' --include='*.html' --include='*.js' --include='*.css' --include='*.md' --include='*.txt' .   # no em dashes
grep -rn ' -- ' --include='*.html' .                  # no double hyphen dashes in copy
grep -rn 'href="[^"#]*\.html' --include='*.html' .    # no .html links
node --check utils.js                                 # shared JS parses (this caught the launch bug)
```
Also check no "lorem ipsum", "TODO" or "YOURDOMAIN", load every changed page in a browser and watch the console for errors, and test at desktop and 375px width. Use Python `open()`/`write()` for HTML edits, not shell heredocs. Watch for unescaped apostrophes inside single-quoted JS strings.

---

## 9. Sources

| Data | Source |
|------|--------|
| Employer rates and thresholds | https://www.gov.uk/guidance/rates-and-thresholds-for-employers-2026-to-2027 |
| Mileage rates | https://www.gov.uk/government/publications/increase-to-approved-mileage-allowance-payments-amaps-and-self-employed-simplified-mileage-rates/increasing-mileage-rates |
| Dividends | https://www.gov.uk/tax-on-dividends |
| Capital allowances | https://www.gov.uk/work-out-capital-allowances/rates-and-pools |
| New 40% FYA and 14% WDA | https://www.gov.uk/government/publications/new-first-year-allowance-and-main-rate-of-writing-down-allowances/capital-allowances-new-first-year-allowance-and-reducing-main-rate-writing-down-allowances |
| Companies House fees | https://changestoukcompanylaw.campaign.gov.uk/changes-to-companies-house-fees/ |
| CT late filing penalties | https://www.gov.uk/government/publications/corporation-tax-increases-to-late-filing-penalties/increases-to-corporation-tax-late-filing-penalties |
| HMRC interest rates | https://www.gov.uk/government/publications/rates-and-allowances-hmrc-interest-rates-for-late-and-early-payments/rates-and-allowances-hmrc-interest-rates |
| NLW £12.71 | https://www.gov.uk/government/news/national-living-wage-increases-to-1271-per-hour |
| SSP changes | https://www.gov.uk/government/publications/employment-rights-bill-factsheets/statutory-sick-pay |
| Recover statutory payments | https://www.gov.uk/recover-statutory-payments |
| MTD for Income Tax | https://www.gov.uk/guidance/find-out-if-and-when-you-need-to-use-making-tax-digital-for-income-tax |

---

## 10. Favicon and page styles

- Favicon: amber (#d97706) rounded square with white "SB": `favicon.svg`, `favicon.ico` (16, 32 and 48px) and `favicon.png` (180px, also the Apple touch icon). Linked from every page and `_template.html`; keep the links when adding pages.
- Every class used by tool pages must exist in `styles.css`. Result cards and grids, calculation rows, info boxes, related tool icons, titles and descriptions, sidebar links, form hints, radio labels and the Companies House deadline list are all defined. Before adding a page, check that its classes are styled.
- On phones the VAT rates table and the invoice line items stack into labelled rows.

---

## 11. Known behaviour

- The sole trader vs limited company tools now say plainly that, with 2026/27 rates and all profit drawn out, a company rarely beats sole trading. The old wording (incorporation pays from about £30,000 to £35,000 profit) was wrong.

---

## 12. Change log

### 17 December 2026: cookie banner and links to two calculators (PR #5)
Why: a policy check found the cookie banner mentioned only Google Analytics, and the Profit Margin and Director Loan calculators were missing from the footer tool lists and most related pages.
- Cookie banner wording: it said cookies were only for Google Analytics, although AdSense is on every page. It now says Accept covers Google Analytics, that ads come from Google AdSense and use advertising cookies, and that personalised ads are only shown if the visitor agrees to them (Google will not serve them to UK visitors without consent; its consent message still needs switching on in AdSense Privacy & messaging). All pages and the template.
- Footer: "Director Loan" and "Profit Margin" added to the Tax & Finance column on every page that has one (footers still vary between pages).
- Related tools: Director Loan Account Calculator added on Corporation Tax, Ltd Company Cost and Sole Trader vs Ltd. Profit Margin added on Corporation Tax and Invoice Generator (sidebar and Related tools cards). Break-Even, Statutory Pay and NLW Checker already linked them.
- Checked locally at 1280px and 375px: no sideways scroll, no script errors.

### 17 December 2026: favicon and unstyled tool pages (PR #3)
Why: the visual check found no favicon (`/favicon.ico` returned 404) and 15 tool pages using classes missing from `styles.css`, so Related tools icons rendered at about 300px, the VAT rates table clipped on phones and invoice totals ran together.
- Added the "SB" favicon set (section 10) to all 24 pages and the template.
- Added the missing styles, using the site's existing colours and radii. Related tools icons are now 20px in a 36px tile.
- VAT rates table and invoice line items stack into labelled rows on phones; invoice totals rows are spaced and aligned.
- Invoice generator: each line's total now updates as you type (it stayed at £0.00 until a line was added or removed).
- About page now says 18 tools across 5 categories and lists them all, matching the homepage.
- Checked locally at 1280px and 375px: icon returns 200, no page wider than 375px, no script errors from site code; VAT, invoice, deadline and break-even tools driven.

### 17 December 2026: AdSense readiness (PR #1 with review fix from PR #2)
Why: the AdSense application had sat at "not approved" since April with no reason given. An inventory found URL faults and stale 2025 text, and this work found that no calculator had ever worked.

**Broken calculators.** `utils.js` had an unescaped apostrophe (`children's clothing`), so the shared script never parsed and every calculator did nothing (confirmed on the live VAT calculator). The Companies House deadline export and invoice line editor had their own string errors. All pages now load with no script errors.

**URLs.** Canonicals, `og:url`, JSON-LD, `sitemap.xml`, `llms.txt` and internal links use extensionless addresses, removing the "Page with redirect" problem. lastmod 2026-12-17. 404 page noindex with no canonical. `/_template` and `/README.md` were public; now redirected to `/`.

**Figures checked against GOV.UK for 2026/27** (sources in section 9)
| Item | Was | Now |
|---|---|---|
| Personal allowance in shared tax code | 20,000 | 12,570 |
| Class 4 NI main rate | 9% | 6% |
| Dividend tax in code | 8.75% / 33.75% | 10.75% / 35.75% / 39.35% |
| Mileage, cars and vans | 45p | 55p (raised June 2026, backdated to 6 April) |
| SMP / SPP / ShPP | 184.03 | 194.32 |
| SSP | 3 waiting days, LEL 123 | Day one, no LEL, 80% of earnings cap |
| Small Employers' Relief | 103% | 109% |
| Main pool WDA | 18% | 14%, plus new 40% FYA |
| Confirmation statement / incorporation | 34 / 50 | 50 / 100 (from 1 February 2026) |
| s455 | 33.75% | 35.75% for loans from 6 April 2026 |
| Official rate of interest | 2.25% | 3.75% |
| HMRC late payment interest | base + 2.5%, 7.25% | base + 4%, 8% from 24 November 2026 |
| CT600 late filing penalties | 100 / 200 | 200 / 400 for returns due from 1 April 2026 |
| NLW table | labelled April 2025, wrong % changes | April 2026, +4.1% / +8.5% / +6.0% |
| MTD | April 2026 "Coming", 2028 "proposed" | April 2026 live, 2028 legislated |

**Dates, pages and layout**
- Footer 2025 to 2026 on every page; stale "2025" titles, badges and examples updated; truncated meta descriptions completed.
- About page lists sources and "last checked December 2026". Privacy page dated December 2026, AdSense cookie wording made accurate, cdnjs listed, and the aboutads.info opt-out added alongside Google Ads Settings.
- Emoji icons replaced with SVG line icons. `.table-wrap` had no CSS; tables now scroll sideways on phones with no page overflow.
- Sole trader vs limited company wording corrected (section 11).

**Testing:** all JS parses, all 22 sitemap pages load with no script errors and no sideways scroll at 375px; VAT, flat rate, break-even, mileage, SSP, SMP, invoice and deadline tools exercised. Live check after merge: every sitemap URL returns 200 with no `.html` addresses.

### 17 December 2026: README brought up to date
This document rewritten to match the live site, with this change log and the "How to update" section.

### April 2026: launch
18 tools live on Cloudflare Pages, GA4 behind a cookie banner, AdSense script and ads.txt added, SEO schema.

---

## 13. Still open

- **Josh:** resubmit the sitemap in Search Console, run "Validate fix" on "Page with redirect" and request indexing for the homepage.
- **Josh:** record the AdSense review outcome; switch on Google's UK consent message in AdSense Privacy & messaging.
- Search Console reported 1 not-found URL between April and October. Not yet identified.
- Optional: move GA to Google Consent Mode v2 (as ClearCost does), or let Google's consent message handle GA consent and drop the custom banner.
- Fasthosts account: the payment card has expired, and the domain renews 17 April 2027. Josh is aware.
