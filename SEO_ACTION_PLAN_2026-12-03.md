# E Green Solution — 2-Week SEO Execution Plan & Following-Weeks Playbook

**Created:** 3 December 2026  
**Target Domain:** `https://www.egreensolution.in/`  
**Baseline Audits Referenced:** `SEO_AUDIT_2026-11-02.md`, `SEO_AUDIT_2026-11-12.md`, `SEO_AUDIT_2026-11-24.md`, `SEO_CONTENT_RESEARCH_2026-11-24.md`, `SCHEMA_AND_CRAWL_PLAN_2026-11-24.md`, `SEO_KEYWORD_MAP_2026-11-24.csv`.

---

## Executive Context (Observed Baseline)

- **Search Console baseline (23 Aug – 21 Nov 2026):** `61` clicks, `3,049` impressions, `2.00%` CTR, average position `26.7` across the domain property (`sc-domain:egreensolution.in`).
- **Core commercial visibility gaps:**
  - `/services` classified as **Discovered – currently not indexed** (`SEO_AUDIT_2026-11-24.md`).
  - Commercial Pune terms (`solar installation in pune`, `solar panel installation in pune`, `solar installation company in pune`, `solar panel dealers in pune`, `solar panels for industrial establishment in pune`) sit between average positions **34 and 62** with zero clicks in the 91-day export.
  - `/solar-net-meter-msedcl-pune` had `61` impressions and `0` clicks on apex while lacking mutual contextual links with `/blog/msedcl-solar-bill-explained-pune` and `/blog/msedcl-solar-net-metering-pune-delays-process`.
- **Technical & Schema issues identified in repo:**
  - Six locality pages (`pimpri-chinchwad`, `baner-bavdhan`, `chakan`, `bhosari-pcmc`, `kiwale`, `lonavala`) use invalid `SolarEnergyContractor` schema type (404 on schema.org), conflicting branch names under the shared `#organization` `@id`, and self-serving `aggregateRating` counts.
  - `/solar-panel-pimpri-chinchwad` lacks Open Graph metadata; both PCMC and Baner/Bavdhan pages have low-contrast `#e8f5e9` sidebar boxes, ungrounded absolute claims, and anti-cannibalization links pointing to `/` instead of `/solar-panel-pune` for installation intent.
  - `/services`, `/industrial-solar`, `/commercial-solar-pune`, `/solar-net-meter-msedcl-pune`, and `/solar-panel-pune` need stronger intent-distinct content, quote/sizing tables, consistent factual qualification, and unified schema entity IDs.

---

## Part 1: This 2-Week Execution Plan (Completed in Codebase — 3 Dec 2026)

> **Status:** All Week 1 & Week 2 codebase items below are **completed and verified** (`52` HTML files checked, `0` JSON-LD parse errors, `0` `SolarEnergyContractor` / `aggregateRating` leftovers, `0` broken internal links, `48` valid URLs in `sitemap.xml`). Detailed verification output is logged in `SEO_EXECUTION_LOG_2026-12-03.md`.

### Week 1 — Commercial & Service Money Pages (Content Depth + Intent Separation)
1. **`/services` (`services.html`) — Resolve "Discovered – currently not indexed":** `[x] Completed`
   - Added **Service Scope Comparison** (6-row matrix distinguishing Residential, Housing Society, Commercial, Industrial, Solar Water Heaters, and Solar AMC / Cleaning / Net Meter / Repair) plus **What Every Written Proposal Includes** box.
   - Cleaned unverified/absolute claims (`200+`, `2.0+ MW`, `100% Net Meter Approval`, `4-hour` guarantees, universal payback ranges, `"Mumbai"` schema areaServed).
   - Added `"Housing Society Guide ->"` card link and contextual links across all 10 Q&As (`/blog/housing-society-solar-pune-rules-subsidy`, `/blog/msedcl-solar-bill-explained-pune`, `/blog/msedcl-solar-net-metering-pune-delays-process`, `/blog/solar-inverter-offline-still-generating`, `/blog/white-spots-solar-panels-hard-water`, `/projects/eagle-burgmann-200kw-solar-pune`, `/projects/konark-a-plus-100kw-housing-society-solar-pune`, `/calculator`).
2. **`/solar-panel-pune` (`solar-panel-pune.html`) — Main Pune Installation Landing Page:** `[x] Completed`
   - Added **Indicative Pune Rooftop Sizing & Cost Factors** table, expanded MSEDCL Pune circles (`Ganeshkhind`, `Rasta Peth`, `Padmavati`, `Kothrud`) + links to both MSEDCL guides, and added 3 clickable `.dt-faq-item` FAQs.
   - Converted low-contrast `#e8f5e9` sidebar card to Dark Technical surface.
3. **`/residential-solar` (`residential-solar.html`) — Homeowner & Subsidy Authority:** `[x] Completed`
   - Added **Single-Phase vs. Three-Phase MSEDCL Sanction & Home Sizing** guidance + **4-Step PM Surya Ghar Application Callout**, updated Housing Society guide link label, and linked `/blog/dcr-solar-panels-pune`, `/blog/elevated-rooftop-solar-structure-pune`, `/blog/does-solar-work-during-power-cut-pune`, and `/solar-net-meter-msedcl-pune`.
4. **`/commercial-solar-pune` & `/industrial-solar` — C&I Differentiation:** `[x] Completed`
   - Expanded `/commercial-solar-pune` with **Typical Commercial Sizing & Engineering Focus by Facility** 4-row table + links to `/solar-net-meter-msedcl-pune` and `/solar-amc-pune`.
   - Expanded `/industrial-solar` (472 → ~664 words) with **Industrial Rooftop Engineering & Utility Scope (Pune & MIDC)** 4-row table, expanded `areaServed` (`Bhosari MIDC`, `Talegaon MIDC`, `Ranjangaon MIDC`), and added links to `/solar-panel-chakan`, `/solar-panel-bhosari-pcmc`, `/solar-plant-revamping-repowering`, and `/calculator`.
5. **`/solar-net-meter-msedcl-pune` & MSEDCL Blog Cluster:** `[x] Completed`
   - Replaced unverified hero stats (`200+`, `4.9 / 5`, `100%`) with `Site Audit`, `MSEDCL Liaisoning`, and `Meter Testing`.
   - Replaced light `#eee` borders with `var(--border-muted)`, converted `.faq-card` accordions to clickable Dark Technical `.dt-faq-item` / `.dt-faq-btn` accordions, qualified `"10 to 18 business days"` / `"No Spam Guarantee"`, and built mutual contextual links across `/solar-net-meter-msedcl-pune`, `/blog/msedcl-solar-bill-explained-pune`, and `/blog/msedcl-solar-net-metering-pune-delays-process`.
   - Updated `blog/msedcl-solar-net-metering-pune-delays-process.html` table & headings to remove absolute `"14 to 21 working days"` / `"100% end-to-end portal clearance"` wording and link back to `/solar-net-meter-msedcl-pune` and `/blog/msedcl-solar-bill-explained-pune`.

### Week 2 — Schema Reconciliation, Locality Pages Cleanup & Technical Validation
6. **Structured Data (JSON-LD) Cleanup Across Core & Locality Pages:** `[x] Completed`
   - Reconciled `"@id": "https://www.egreensolution.in/#organization"` and `"name": "E Green Solution"` across `index.html`, `services.html`, `residential-solar.html`, `commercial-solar-pune.html`, `industrial-solar.html`, `solar-net-meter-msedcl-pune.html`, and all 6 locality pages.
   - Replaced invalid `"SolarEnergyContractor"` with `"HomeAndConstructionBusiness"`, removed all self-serving `"aggregateRating"` blocks, and cleaned unverified/absolute claims inside `FAQPage` JSON-LD across all 6 locality pages (`pimpri-chinchwad`, `baner-bavdhan`, `chakan`, `bhosari-pcmc`, `kiwale`, `lonavala`).
7. **Locality Page Metadata, Contrast, Accordions & Internal Links:** `[x] Completed`
   - Added Open Graph (`og:*`) meta tags to `solar-panel-pimpri-chinchwad.html`.
   - Replaced low-contrast `#e8f5e9` sidebar boxes, cleaned unverified `200+` / `100%` / `₹78,000 Direct Subsidy` (including wrong residential subsidy badges on Chakan & Bhosari industrial pages), routed `"solar panel installations in Pune"` callouts to `/solar-panel-pune` + documented project case studies, and upgraded all broken `.faq-question` buttons (which previously matched `main.js`'s white background toggle) to `.dt-faq-list` / `.dt-faq-btn` / `.dt-faq-content`.
8. **QA, Schema Validation & Keyword Map Update:** `[x] Completed`
   - Validated all 52 HTML files and 48 `sitemap.xml` URLs, generated `SEO_KEYWORD_MAP_2026-12-03.csv`, and verified live rendering on `http://localhost:5000`.

---

## Part 2: Following Weeks Playbook (Weeks 3–8+ — Deployment, GSC, GBP & Off-Page)

> **Important:** The items below require live Vercel deployment, external Google Search Console / Google Business Profile access, or client-verified real-world assets/permissions and cannot be fabricated in code alone.

### Week 3 — Production Deployment & Indexing Submission
- [ ] Add remaining Open Graph (`og:*`) meta tags and clean legacy `#e8f5e9` sidebars + `.faq-card` accordions on secondary maintenance/blog pages flagged during the Dec 3 audit:
  - `#e8f5e9` sidebar boxes: `solar-amc-pune.html`, `solar-inverter-repair-pune.html`, `solar-panel-cleaning-pune.html`
  - Legacy `.faq-card` accordions: those 3 + `solar-plant-revamping-repowering.html`, `solar-repair-maintenance-pune.html`, and 6 older blog posts (`bifacial-solar-panels-pune`, `dcr-solar-panels-pune`, `enphase-microinverter-installers-pune`, `hybrid-solar-system-lithium-battery-pune`, `mono-perc-vs-topcon-solar-pune`, `on-grid-solar-inverter-dealers-pune`)
  - Add `og:title` / `og:description` / `og:url` / `og:image` on priority pages still missing OG tags (`/solar-panel-pune`, `/residential-solar`, `/solar-net-meter-msedcl-pune`, `/blog/housing-society-solar-pune-rules-subsidy`, remaining 5 locality pages)
- [ ] Review `git diff`, commit, and push verified changes to `origin/main` so Vercel publishes all updated pages, unified `/api/leads` endpoints, `/journey`, and updated `sitemap.xml`.
- [ ] Verify live `https://www.egreensolution.in/` responses (HTTP 200 on `/journey`, `/services`, `/blog/housing-society-solar-pune-rules-subsidy`; permanent HTTP 308 from `egreensolution.in` → `www.egreensolution.in`; clean `robots.txt` and `sitemap.xml`).
- [ ] Reconnect Google Search Console (`sc-domain:egreensolution.in`), resubmit `https://www.egreensolution.in/sitemap.xml`, and inspect/request indexing for:
  - `/services` (clear "Discovered – currently not indexed")
  - `/solar-panel-pune`, `/residential-solar`, `/commercial-solar-pune`, `/industrial-solar`
  - `/solar-net-meter-msedcl-pune`
  - `/blog/housing-society-solar-pune-rules-subsidy`
  - `/solar-panel-pimpri-chinchwad`, `/solar-panel-baner-bavdhan`
- [ ] Validate live URLs using Google Rich Results Test and Schema Markup Validator.

### Week 4 — Local Authority (NAP, Google Business Profile & Core Web Vitals)
- [ ] Reconcile exact legal business address, phone (`+91 72491 87969`), and website URL (`https://www.egreensolution.in/`) across Google Business Profile, Justdial, and any secondary listings (resolve Dhankawadi Plot No. 12 vs. Plot No. 4 / `egreensolution.co.in` ambiguity documented in `SEO_AUDIT_2026-11-12.md`).
- [ ] Run Google PageSpeed Insights (mobile & desktop) on `/`, `/solar-panel-pune`, `/residential-solar`, `/services`, `/blog/housing-society-solar-pune-rules-subsidy`, and `/solar-panel-pimpri-chinchwad`; capture baseline LCP, INP, CLS, and image-payload bottlenecks.
- [ ] Verify GA4 events (`lead_form_success`, `contact_phone_click`, `contact_whatsapp_click`) are recording in GA4 (`G-6RB8MHEG1S`) and match qualified inquiries in `/admin/dashboard`.

### Weeks 5–6 — Real First-Hand Project Proof & Case Studies
- [ ] Collect client-approved photographs, commissioning dates, system specs, and (where permitted) before/after MSEDCL bill comparisons for:
  - **Konark A Plus CHS (Sopan Baug):** replace placeholder/generic images with verified on-site photos and expand documented performance details.
  - **Wadgaon Budruk Society (35 kW):** publish a dedicated standalone case study page if full specs/photos are approved.
  - **Bhagawati Industries & Kotling Enterprises:** collect capacities, locations, and commissioning details to build dedicated industrial/commercial case study pages and support `/solar-panel-chakan` / `/solar-panel-bhosari-pcmc`.
- [ ] Publish verified team/engineer credentials and manufacturer authorization documentation on `/about` (or a dedicated credentials section).
- [ ] Launch a post-commissioning Google review SOP (asking completed customers for honest reviews on the single canonical Google Business Profile).

### Weeks 7–8+ — Search Console Query Iteration & Controlled Expansion
- [ ] Run a 28-day & 56-day Before/After GSC comparison (after deployment date):
  - Check whether apex canonicals have fully consolidated to `www.egreensolution.in`.
  - Check `/services` index status and impressions/clicks on `/solar-panel-pune`, `/residential-solar`, `/industrial-solar`, `/solar-net-meter-msedcl-pune`, and `/blog/housing-society-solar-pune-rules-subsidy`.
  - Monitor queries containing `housing society` across both apex and `www` to confirm whether impressions/CTR recover after adding Pune context, eligibility, costs, and `/services` links.
  - Monitor query overlap/cannibalization between `/areas` vs. `/solar-panel-pune` and between `/blog/housing-society-solar-pune-rules-subsidy` vs. `/projects/konark-a-plus-100kw-housing-society-solar-pune`.
- [ ] Only after existing locality pages perform cleanly and real local proof exists, evaluate creating conditional new locality pages from the re-audit map (`/solar-panel-wakad-hinjewadi`, `/solar-panel-kharadi-hadapsar`, `/solar-panel-kothrud`, `/solar-panel-talegaon-midc`, `/solar-panel-ranjangaon-midc`) and additional problem-solving guides (`how to compare solar quotations in Pune`, `solar subsidy documents checklist`).
