# Healthcare AI Adoption Map

A dataset of where AI is actually deployed across U.S. healthcare: which payers and providers use which AI products, for which use cases, and how far along each deployment is. It's the first slice of a broader **AI Industry Map** project, which builds visualizations and a reference repository to understand how the AI industry is set up.

The guiding question is practical: *who is using what, for what, and is it real?* For example, which payers have member-facing virtual assistants and what those assistants can answer, or which health systems use ambient scribes and from which vendor.

**Status:** v1. 155 adoption records across 12 use cases, a sweep of 32 Blue Cross Blue Shield plans, and coverage lists for the top 50 health systems and top 50 payers. Collected December 8, 2026; three records corrected December 23, 2026; 91 records added December 28, 2026.

---

## What's in this folder

```
healthcare-ai-adoption/
  README.md
  data/
    adoptions.csv        # The core dataset: one row per adoption
    use_cases.csv        # The use-case taxonomy and collection status for each
    blues_coverage.csv   # Plan-by-plan results of the BCBS sweep, including where nothing was found
    health_systems_coverage.csv  # Top 50 health systems by revenue, and what was found for each
    payers_coverage.csv  # Top 50 payers by premiums, and what was found for each
```

### `data/adoptions.csv` (155 rows)

The unit of analysis is an **adoption**: one organization using one AI product for one use case. An organization that uses two vendors, or one vendor for two use cases, gets two rows.

| Column | Meaning |
| --- | --- |
| Use case | Category from `use_cases.csv`. Every row has exactly one. |
| Organization | The adopting payer, provider, or government body. |
| Org type | Payer, Health system, Integrated (payer + provider), Government, or Payer-adjacent. |
| Vendor | Who supplies the AI product. `In-house` if built internally; `Undisclosed` if no source says. |
| Product | Product or feature name as publicly described. |
| Stage | Deployment maturity (see below). |
| Scale / reach | Free text: members, clinicians, hospitals, call volumes, adoption rates. |
| What it does / can answer | Capabilities as described in the source. For member assistants, this answers "what can it answer?" |
| Built on | Underlying model or platform (e.g. OpenAI, Gemini, Microsoft Dragon), when disclosed. Usually blank. |
| First public | When the deployment was first announced or reported. Month and year where known, year only otherwise. |
| Confidence | How much to trust the row (see below). |
| Source | URL of the primary source used for the row. |

**Stage definitions**

| Stage | Meaning |
| --- | --- |
| Announced | A partnership or plan has been announced, but there's no evidence it's live. |
| Pilot | Live with a limited group: a pilot cohort, one site, or one department. |
| Rolling out | An enterprise rollout is under way or phased, but not yet complete. |
| Production | Live for its intended population, with no reported scale figures beyond that. |
| Scaled | Live broadly, with reported large-scale reach (e.g. millions of members or thousands of clinicians). |

**Confidence definitions**

| Confidence | Meaning |
| --- | --- |
| High | The organization's own press release, website, or a peer-reviewed publication. |
| Medium | Trade press (Becker's, Fierce Healthcare, Healthcare Dive, MedCity News, HIT Consultant, etc.), or a vendor's own blog or customer story. |
| Low | Old, indirect, or vague sources: a third-party case study, a 2017 announcement with unknown current status, or a page that doesn't say whether the tool is AI-driven or generative. |

### `data/use_cases.csv` (13 rows)

This is the taxonomy. It covers use cases with data and ones not yet collected, so the gaps are visible.

| Use case | Side | Rows | Status |
| --- | --- | --- | --- |
| Ambient scribe: clinicians | Provider | 60 | v1 collected |
| Clinician and staff assistant | Both | 20 | Started |
| Care management and risk stratification | Payer | 14 | Started |
| Member virtual assistant | Payer | 13 | v1 collected |
| Prior authorization | Both | 11 | Started |
| Member service agent assist | Payer | 10 | v1 collected |
| Patient-facing assistant (provider) | Provider | 8 | Started |
| Ambient scribe: nursing | Provider | 6 | v1 collected |
| Member voice agent | Payer | 5 | Started |
| Inbox and message drafting | Provider | 3 | Started |
| Imaging and diagnostics | Provider | 3 | Started |
| Claims and payment integrity | Payer | 2 | Started |
| Revenue cycle and coding | Provider | 0 | Not started |

Across all rows, stage breaks down as: 63 Production, 38 Rolling out, 19 Announced, 18 Scaled, 17 Pilot. Confidence breaks down as: 39 High, 102 Medium, 14 Low.

### `data/blues_coverage.csv` (32 rows)

This file records every BCBS plan checked during the Blues sweep and what was found, **including null results**. This keeps "we looked and found nothing" separate from "we never looked."

| Result | Plans |
| --- | --- |
| Yes: generative member assistant | Elevance (Anthem), BCBS Michigan, BCBS Minnesota |
| Yes: assistant, but whether it's generative is unclear | Florida Blue, Highmark, Regence |
| Announced | Blue Shield of California |
| Old/unclear | Horizon BCBSNJ |
| None found | 17 plans (many have *other* AI, noted in the file) |
| Not searched | Alabama, Nebraska, North Dakota, Wyoming, Vermont, Rhode Island |
| Excluded | BlueCross BlueShield of Tennessee (on purpose) |

This sweep was about member assistants. Later finds of other AI at the same plans are in `adoptions.csv` and `payers_coverage.csv`; this file was not updated for them.

### `data/health_systems_coverage.csv` (54 rows) and `data/payers_coverage.csv` (51 rows)

These record what was found for each of the largest health systems and payers, **including null results**, checked December 28, 2026.

- **Health systems** are ranked by annual revenue from [Becker's](https://www.beckershospitalreview.com/finance/81-health-systems-ranked-by-annual-revenue/). That list leaves out Penn Medicine, NewYork-Presbyterian, Ochsner Health and Memorial Hermann, so they were added by hand.
- **Payers** are ranked by 2025 direct premiums from the [NAIC](https://content.naic.org/sites/default/files/publication-msr-hb-accident-health.pdf), with subsidiaries rolled up and dental, life and disability insurers dropped. Premiums exclude self-funded plans, so payers that mostly run those (such as Cigna) rank low. The file has 51 rows because BlueCross BlueShield of Tennessee is listed as excluded.

---

## Where the data lives

| Location | Role |
| --- | --- |
| **This folder (`data/*.csv`)** | A version-controlled snapshot collected 2026-12-08, corrected 2026-12-23. The 91 records and two coverage files added 2026-12-28 are here too. Use it for analysis, visualization, and tracking changes over time. |
| **Claude Sheet: "Healthcare AI Adoption Map"** | The working copy where v1 was built. It has the same three tabs (Adoptions, Use cases, Blues coverage), dropdowns for Stage and Confidence, and live COUNTIF formulas on the Use cases tab. It's private to the owner. |

The CSVs and the Sheet matched on December 8, 2026. The Sheet does not have the December 23 corrections (Veterans Affairs, Blue Shield of California, Allegheny Health Network) or the December 28 additions. Going forward, pick one as the source of truth (see Recommendations).

---

## How the data was collected

**Approach:** targeted web research with an AI assistant (Claude), done in two passes on December 8, 2026 and a third on December 28, 2026.

1. **Pass 1: national baseline for two anchor use cases.**
   - *Payer member virtual assistants:* searched for announcements from the large national insurers (UnitedHealthcare, Elevance, Aetna, Cigna, Humana, Oscar) plus a few Blues plans.
   - *Ambient scribes:* searched by vendor (Abridge, Microsoft Dragon Copilot/DAX, Ambience, Epic AI Charting) and by health system, using vendor customer pages, press releases, and trade-press roundups.
   - Adjacent findings (rep-facing agent assist, nursing scribes, Epic's patient-facing "Emmie") were kept as their own use cases rather than thrown away.

2. **Pass 2: Blues plan sweep.**
   - Searched plan by plan (or in small groups of plans) for member-facing AI assistants, generative AI announcements, and AI voice/IVR.
   - Recorded the result for every plan checked in `blues_coverage.csv`, including "None found."
   - Logged incidental findings (prior auth automation, care management AI, agent assist) as rows in their own use cases. That's how prior authorization reached 7 rows before being formally started.

3. **Pass 3: top 50 health systems and payers (December 28, 2026).**
   - Ranked both groups, found which were missing, and searched each missing one by name. Payers with nothing got a second, deeper look, including AI vendors' customer pages.
   - Added one use case, "Clinician and staff assistant", for internal AI that fit none of the others.
   - Details were read from page summaries rather than full pages, so spot-check rows before relying on them. Several payer rows rest on 2019 to 2022 sources and are marked Low.

**Sources used:** organization press releases and newsrooms; organization websites, member pages, and AI-practices notices; vendor press releases, blogs, and customer stories; trade press (Becker's Payer/Hospital Review, Fierce Healthcare, Healthcare Dive, MedCity News, HIT Consultant, TechTarget, Managed Healthcare Executive, Healthcare IT News); peer-reviewed or preprint publications (JAMIA, JMIR Medical Informatics); and AHA market scans.

**Rules applied:**

- **Public sources only.** No internal or confidential information was used. BCBST is excluded on purpose, because the project owner works there. Whether to add BCBST from public sources is an open decision.
- **One source per row.** The source listed is the best single source found, not a full list.
- **Stage was assigned conservatively** from what the source actually says. An announcement is not treated as production.
- **Vendor-reported metrics are kept but flagged** in the text (e.g. "UHC says…", "claims 98.9% accuracy"), with methodology noted as undisclosed where relevant.
- **No paywalled content** was used.

---

## Known limitations

- **Coverage is skewed toward organizations that publicize.** Large national payers and big academic health systems issue press releases; most regional plans and community hospitals don't. Absence from the dataset is not evidence of absence.
- **"None found" is shallow.** Each Blues plan got one or two web searches. Many member assistants live behind a login and are never announced.
- **The underlying model is almost never disclosed.** The "Built on" column is mostly empty, which limits linking this dataset to the broader AI industry (model provider) map.
- **Dates are inconsistent.** Some rows have month and year, some only year, and some nothing. The Sheet stored year-only values as numbers.
- **One source per row** makes rows hard to re-verify and hides conflicting reports.
- **Snapshot, not history.** Stages will change, and nothing in the current structure records when a row moved from Pilot to Production.
- **Vendor marketing bias.** Ambient scribe rows lean on vendor case studies, which select for successful deployments.

---

## Recommendations for future collection

### 1. Finish the open use cases
- **Imaging and diagnostics:** start with the **FDA list of AI-enabled medical devices**, a structured, downloadable public dataset. It's the cheapest high-quality data available and maps devices to manufacturers, though not to deploying sites.
- **Revenue cycle and coding:** search for autonomous coding vendors (e.g. Epic Penny, Ambience coding, CodaMetrix, Fathom) and their named health system customers.
- **Claims and payment integrity:** mine payer 10-K filings and earnings call transcripts, and look at vendors such as Cotiviti, Optum payment integrity, and Lyric.
- **Inbox and message drafting:** check Epic's in-basket drafting rollouts and the published studies from academic medical centers.
- **Prior authorization:** do a deliberate pass on both sides, payer review automation (most Blues plans have something) and provider-side submission (e.g. Humata, Cohere, Rhyme, Availity), including CMS interoperability rule compliance.

### 2. Complete and deepen the Blues sweep
- Search the six unsearched plans: Alabama, Nebraska, North Dakota, Wyoming, Vermont, Rhode Island.
- For "None found" plans, check secondary signals: app store listings and release notes, member FAQ and help pages, job postings (e.g. "conversational AI," "virtual assistant product manager"), conference talks (AHIP, HIMSS, BCBSA events), and BCBSA North Star Award winners.
- Decide whether to include BCBST using public sources only.

### 3. Broaden the payer and provider universe systematically
- **Payers:** add Centene, Molina, Kaiser health plan, CVS/Aetna Medicaid, and the large Medicaid managed care organizations.
- **Providers:** build a seed list (e.g. the top 50–100 health systems by revenue or beds) and record a result for each in a coverage file like `blues_coverage.csv`. Then the provider data has the same "searched, nothing found" rigor as the payer data.
- Track the **EHR vendor** for each health system. EHR is a strong predictor of which ambient scribe and patient AI a system picks, given Epic's native tools.

### 4. Improve the schema
- Add a stable **`adoption_id`** for each row so rows can be referenced and diffed over time.
- Move sources to a separate **`sources.csv`**, linked to adoptions by `adoption_id`, so a row can have several sources (with publisher, date, type, and retrieval date).
- Add **`last_verified`** (ISO date) for each row, and store **`first_public`** as an ISO date with a precision field (day/month/year).
- Split Scale / reach into **numeric fields** where possible (members, clinicians, hospitals), keeping the free-text column.
- Add **`state`/`region`** and an **organization size** (members or beds) to support maps and per-capita views.
- Add **`model_provider`** as a controlled vocabulary (OpenAI, Anthropic, Google, Microsoft, in-house, unknown) so this dataset joins to the broader AI Industry Map.

### 5. Track change over time
- Re-run collection **quarterly**. Append a `stage_history.csv` (adoption_id, date, old_stage, new_stage, source) instead of overwriting the stage.
- Use git commits on the CSVs as the audit trail. One commit per collection pass, with the date in the message.

### 6. Raise verification quality
- Aim to upgrade Medium rows to High by finding the organization's own announcement.
- For any row resting on a vendor claim, try to find a second, independent source.
- Have a second reviewer spot-check a sample of rows (e.g. 10%) each pass.

### 7. Make collection repeatable
- Write down the search queries used for each use case and plan, so a pass can be repeated or handed off.
- Consider a light pipeline: a seed list, then scripted searches, then AI-assisted extraction into the schema, then human review before merge. Keep the human review step, because stage and confidence judgments are where errors creep in.

### 8. Decide the source of truth
- Option A: **the repo CSVs are canonical.** Edits go through commits or pull requests, and the Sheet is regenerated or retired.
- Option B: **the Sheet is canonical.** It's easier to edit by hand, and you export to the repo on a schedule.
- Either works. Pick one, because two copies edited independently will drift.

---

## Ideas for visualizations
- A bipartite **network of adopters and vendors**, colored by use case.
- A **use case × org type heatmap** with cells shaded by maturity.
- An **ambient scribe market map**: health systems grouped by vendor, sized by clinicians.
- A **Blues plan map**: states shaded by what was found for member assistants.
- A **timeline** of first-public dates, showing when adoption picked up for each use case.
