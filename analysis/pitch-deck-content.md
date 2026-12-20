# Pasada Pitch Deck — Content & Evidence Map

**Project Title:** Development of a Web and Android-based Privacy-Preserving Crowdsourced Bus Sighting Platform using Next.js, React, TypeScript, Tailwind CSS, and Supabase for Sogod–Ormoc Metro Bus Commuters  
**Code Name:** Pasada (`PS`)  
**Team / Company:** Astrolab  
**Academic Period:** 2627S1 (2026-08-10 to 2026-12-21)  
**Editable Deck File:** `Pitch Deck.pptx` (16:9 widescreen, 7 slides)

---

## Typography & Design System (CSci 135 LE 3 Compliant)

- **Primary Font (Sans-Serif):** `Segoe UI` — clean geometric sans-serif preinstalled on Windows/PowerPoint for titles, headings, KPI callouts, and large key points.
- **Secondary Font (Serif):** `Georgia` — high-contrast editorial serif preinstalled on Windows/PowerPoint for taglines and source footnotes.
- **Type Scale (Strict LE 3 Rules 2b–2e):**
  - Slide Title: **32–40 pt Bold** (`Segoe UI`)
  - Tagline / Subtitle: **18–24 pt** (`Georgia` italic / `Segoe UI`)
  - Section / Card Headings & Display Metrics: **24–32 pt Bold** (`Segoe UI`)
  - Body / Large Key Points: **18–24 pt** (`Segoe UI`, strictly ≥ 18 pt; zero bullet characters `•` and zero multi-sentence paragraphs)
  - Footnotes / Kickers / Slide Numbers: **10–12 pt** (`Georgia` / `Segoe UI`; zero intermediate 13–17 pt runs)
- **Color Palette:** Deep Slate Navy (`#0F2942`), Pure White (`#FFFFFF`), Teal Accent (`#0D9488`), Soft Slate Surface (`#F1F5F9`), Dark Ink (`#111827`), Muted Slate (`#475569`).

---

## Slide-by-Slide Content

### Slide 1 — Project Name, Tagline & Team Contact
- **Project Name:** **PASADA**
- **Tagline:** *Know Before You Wait: Privacy-Preserving Crowdsourced Bus Sightings for Sogod–Ormoc Commuters*
- **Corridor Banner:** Sogod ◄── Phase 1 Metro Bus Pilot ──► Ormoc
- **Key Pillars (Right Panel):** Web & Android (`Next.js · React · TypeScript · Tailwind CSS · Supabase`), Hardware-Free (`Zero onboard GPS needed · 150 m foreground check`), RA 10173 Native (`No raw GPS stored · 5-min automated purge`).
- **Team & Contact:** **Team Astrolab** · Norman John N. Bandibas · `24-1-00505@vsu.edu.ph` · `github.com/eNJay143/pasada-specs`
- **Supporting Artifacts:** Business Logic v1.0 & v1.1, Business Requirements, Manuscript Draft (front matter).
- **Missing Evidence Flag:** Co-founder's full name and secondary team contact email are not yet documented in `*-specs/` (add manually before presenting if presenting as a multi-member team).

---

### Slide 2 — The Problem
- **Headline:** Commuters Wait Blind on Provincial Bus Corridors
- **Four Visual Evidence Cards (with Minimal Vector Badges, All Verified from Approved Sense-Making):**
  1. **73 vs. 60 — Peak Crowding & 2× Wait Penalty:** Peak PH buses exceed 60-seat capacity; riders weigh waits ~2× riding *(Ollero et al., 2024; Yap et al., 2025)*.
  2. **0.5–1.2 m — Severe Weather Disruptions:** Agaton flooding, Agas-Agas landslides & 17 rainy days in December *(NDRRMC, 2022; Municipality of Sogod, 2025; PAGASA, n.d.)*.
  3. **~30% Offline — High Mobile Data Cost Barrier:** 69.9% PH internet use; mobile broadband costs 1.5× ASEAN average *(ITU, 2025; World Bank, 2024)*.
  4. **95% Exposed — Location Tracking Privacy Risk:** 4 time-location points identify 95% of traces—strict RA 10173 risk *(de Montjoye et al., 2013; Data Privacy Act of 2012)*.
- **Supporting Artifacts:** Environmental Scanning (`sense-making.md`, 35 verified STEEPLE findings), Business Logic v1.1.

---

### Slide 3 — The Solution (Pasada MVP & Competitive Advantage)
- **Headline:** Pasada: Corroborated, Privacy-First Bus Sightings
- **Four Competitive Advantage & MVP Key-Point Cards (Left Panel):**
  1. **Free Guest Access + Offline Cache:** Web & Android feed—no login or GPS; serves ~30% offline riders.
  2. **Zero AVL Hardware · 150 m Check:** Foreground sightings: bus (`15m`), seats (`15m`), queues (`20m`); `2-min` cooldown.
  3. **≥ 2-Account Corroboration Rule:** Lone reports hidden; shows Confirmed, Reports disagree, or No report.
  4. **Zero Location Trails (RA 10173):** Raw GPS discarded instantly; unlogged data purged in `5 min`, off backups.
- **Visual (Right Panel):** Concept UI Mockup (`pasada-mvp-mockup.png`) illustrating the Sogod–Ormoc directional feed, stop card statuses, observation ages, and offline-ready design *(explicitly labeled as a Pre-Implementation Concept Mockup)*.
- **Supporting Artifacts:** Business Logic v1.1, Business Requirements (8 MVP URs, 18 FRs), Use Case Model (23 UCs), Database Design Choices & SQL Baseline `v1.0.0`.

---

### Slide 4 — Market Opportunity
- **Headline:** Consolidated Regional Fleets & Mandatory LGU Plans
- **Approved Market Evidence (Left Panel):**
  - **94%+ Consolidated:** 3,480 of 3,692 Eastern Visayas PUVs consolidated under LTFRB-8 *(Gabieta, 2024)*.
  - **Mandatory LPTRPs:** DILG MC 2018-60 mandates route planning *(DILG, 2018)*; NEDA *(2023)* backs transit.
  - **23.8% / 16.6% Poverty:** Leyte / S. Leyte poverty *(PSA VIII, 2024)* & PHP 1,069/mo internet spend *(DICT, 2026)*.
- **Phased Serviceable Obtainable Market (SOM — Right Panel with Visual Progression Arrows, from Feasibility Analysis):**
  - **Phase 1 · Years 1–2 (Sogod–Ormoc):** `2` Metro Bus cooperatives · `4` local corridor sponsors *(corridor onboardings begin Y2+)*
  - **Phase 2 · Years 3–5 (Eastern Visayas):** `6` cooperatives · `3` LGU LPTRP feeds · `10` regional sponsors (Y4+) · `2` setups/yr
  - **Phase 3 · Years 6–10 (Visayas):** `12` cooperatives · `7` LGU LPTRP feeds · `10` regional sponsors · `2` onboardings/yr
- **Supporting Artifacts:** Environmental Scanning (`sense-making.md`), Feasibility Analysis (`feasibility-analysis.md`), Business Logic v1.1.
- **Missing Evidence Flag:** Official Sogod–Ormoc daily commuter ridership census (TAM/SAM passenger headcount) and direct competitor pricing benchmarks are not documented in `*-specs/` and are intentionally omitted rather than invented.

---

### Slide 5 — Business Model
- **Headline:** Free for Commuters, Funded by B2B & Sponsors
- **Value Positioning:** Free for Commuters · **>70% Post-Pilot B2B Inflows**
- **Four Documented Revenue Streams (Left Panel):**
  1. **Operator Dashboards:** `PHP 4,000–6,000/mo` per cooperative (Y1–Y10)
  2. **Corridor Sponsorships:** `PHP 2,500–3,500/mo` local/regional ads (Y1–Y10)
  3. **Corridor Onboarding:** `PHP 25,000` setup per new corridor (Y2–Y10)
  4. **LPTRP Analytics API (Y3+):** `PHP 50,000–65,000/yr` per LGU *(post-RA 10173 privacy review; ≥ 3 distinct contributors per retained measure)*
- **Visual & Key Financial Metrics (Right Panel — `pasada-financial-chart.png`):**
  - **Year 0 Seed:** **PHP 43.9K** (`PHP 43,900`: permits/BIR, Google Play & domain, 2 Android test phones, corridor field testing, QR posters)
  - **Conv. Tech NPV (10% discount):** **`+PHP 1.11M`** (`+PHP 1,107,760`, Year 3 payback)
  - **Default NPV (10% discount):** **`−PHP 3.7K`** (`−PHP 3,718`, near break-even under full salaries; first positive net cash flow in Year 3, sustained from Year 6)
  - *Note:* The `+PHP 349K` (`+PHP 349,429`) Year 3 net cash-flow point plotted on `pasada-financial-chart.png` is a 5%-compounded model calculation from the approved CSV rows rather than a verbatim header figure in `feasibility-analysis.md`.
- **Supporting Artifacts:** Feasibility Analysis (`feasibility-analysis.md`), Business Logic v1.1.

---

### Slide 6 — Team & Execution Capability
- **Headline:** Lean Two-Founder Team, 100% In-House MVP
- **Documented Organization (`Astrolab` — Conservative 2-Founder Model, Pre-Implementation Role Responsibilities):**
  - **Business Lead (Founder) — Product Strategy & Partnerships:**
    - Sogod–Ormoc pilot & cooperative sales
    - Corridor sponsorships & LGU partnerships
    - RA 10173 privacy & legal governance
  - **Technical Lead (Founder) — Full-Stack & Privacy Engineering:**
    - Web Client: Next.js, React, TS, Tailwind
    - Android Client: Offline SQLite Cache
    - Trusted API & Supabase `pg_cron` Purge
- **Verified Engineering Readiness (`Norman John N. Bandibas · Astrolab`):**
  - **173 UFP** (`IFPUG-FPA Scope`) · **263.2 SFP** (`IFPUG-SFP Check`) · **95 CFP** (`COSMIC 3-Layer`) · **23 UCs · v1.0** (`Modeled + SQL Ready`)
- **Supporting Artifacts:** Feasibility Analysis, Business Logic v1.1, LT4 Estimation Specs (`project-estimation*.md`), SQL Baseline `v1.0.0`.
- **Missing Evidence Flag:** Individual team biographies, academic qualifications, prior project portfolios, and second founder's name are not documented in `*-specs/` (add manually before live pitching).

---

### Slide 7 — Call to Action
- **Headline:** Join the Sogod–Ormoc Corridor Pilot
- **Tagline:** *Two-week field pilot gated by three strict expansion metrics before regional scaling*
- **Three Approved Expansion Gates (Business Logic v1.1):**
  - **≥ 60% — Confirmed Coverage:** Across ≥ 20 sampled stop checks per direction
  - **≥ 70% — Rider Usefulness:** Confirmed sightings that helped riders decide
  - **0 — Privacy Exposures:** Strict RA 10173 & 5-minute purge compliance
- **Partnership Callout:** Partner With Astrolab Today: Metro Bus Operators · Sponsors & Seed Support (`PHP 43,900`) · Commuters
- **Contact:** **Astrolab** · `24-1-00505@vsu.edu.ph` · `github.com/eNJay143/pasada-specs`
- **Supporting Artifacts:** Business Logic v1.1 (Pilot Expansion Criteria), Feasibility Analysis (Year 0 Investment).

---

## Summary of Flagged Missing Evidence (Not Invented)
1. **Team bios, qualifications & co-founder name/email:** Only `Norman John N. Bandibas` (front matter of Manuscript Draft) and the two roles (`Business Lead`, `Technical Lead` in Feasibility Analysis) are documented in `*-specs/`.
2. **Sogod–Ormoc corridor ridership census (TAM/SAM headcount):** Not present in approved sense-making sources; Slide 4 strictly cites verified regional PUV consolidation (`3,480/3,692`), poverty/connectivity data, and the Feasibility Analysis SOM customer ramp.
3. **Competitor matrix:** No competitor study exists in `*-specs/`; differentiation rests strictly on approved findings (zero onboard AVL hardware cost, zero location trails, free guest access & offline cache).
4. **Live application screenshots:** Production code has not been implemented or tested yet; Slide 3 embeds a clearly labeled **Pre-Implementation Concept Mockup** matching `business-logic-v1.1.md`.
