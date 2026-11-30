# CLAUDE.md - RAID: Shadow Legends review analysis

Instructions for Claude Code when working in this repository.

## Project in one line
Public-data portfolio project: **Which types of RAID: Shadow Legends updates
(champion rebalances, new game modes, monetization offers, bug fixes) cause spikes in
negative reviews, and what should the team do differently?**
Full plan: `README.md`. Labeling rules: `docs/labeling_rubric.md`.

## How to work
- **Phase by phase.** Never build more than one phase per session or per notebook.
- **Stop at the end of each phase** and show the numbers to audit: row counts, null
  counts, duplicates, date ranges, unique versions. Wait for my OK before moving on.
- **Never drop rows without asking me first** (e.g. reviews with no text).
- One notebook per phase in `notebooks/` (`01_data_ingestion.ipynb`, `02_...`).
- Small, simple functions with a one-line docstring. No complex functions without
  asking me first.
- For each important pattern, explain briefly why you chose it and name the
  alternative I should know.
- Never edit files in `data/raw/` after they are saved. Write cleaned data to
  `data/processed/`.
- Never publish or keep reviewer names or personal data.
- All code, comments and docs in English.
- This is my personal project: docs, notebooks and the report use "I", never "we".

## Libraries
- Allowed: pandas, NumPy, Matplotlib, Seaborn, scikit-learn, statsmodels, langdetect,
  google-play-scraper, app-store-scraper. Plotly only if it really adds value.
- Any other library: ask me first and explain why. Keep `requirements.txt` updated.

## Locked decisions (do not change without asking)
1. **Study window:** store versions `10.10` to `11.95` (Jan 2025 - Nov 2026):
   36 store versions = **27 content patches**.
2. Target: `is_negative = 1` for 1-2 stars, `0` for 3-5 stars.
3. Patch labels: `is_rebalance`, `is_new_mode`, `is_monetization`, `is_bugfix`,
   following `docs/labeling_rubric.md`. `is_bugfix` = major bug fix / hotfix only.
4. Truncate store versions to `major.minor` (e.g. `10.60.5` → `10.60`): third-digit
   builds merge into their `major.minor` row. Map them to `content_patch` with
   `data/raw/patch_notes.csv`, and **join reviews to patches on `content_patch`**
   (9 store versions are rebuilds of a parent patch). Fallback for reviews with no
   version: date-range join (the patch that was live on the review date).
5. Post-patch window: starts at `min(date_of_launch, first_review_date)` and ends at
   day +14, at the next patch or at the last day of data, whichever comes first.
6. **Edited reviews:** reviews dated more than 60 days after their version first
   appeared are only counted in Phase 2 (audit metric). They are not flagged or
   dropped; the day 0-14 window excludes them.
7. **Rows kept for Model 1:** no-text reviews and repeated-text reviews (e.g. "good
   game") stay in. `review_id` has 0 duplicates, so repeated texts are distinct users.
8. **Language:** `langdetect` is not used to filter rows (the scrape already uses the
   English store feed, and `langdetect` misclassifies short English text). The
   `is_english` column from Phase 2 is information only.
9. **Controls in Model 1:** `is_android` (1 = Android, 0 = iOS) and `is_date_joined`
   (1 = review with no version, matched to a patch by date; these are much more
   negative). All in-window reviews stay in the model. Phase 5 also runs two
   sensitivity checks: (a) add a linear time trend (`patch_order`), (b) Core reviews
   only.
10. Model 1: `statsmodels.Logit`, **standard errors clustered by `content_patch`**
    (`cov_type="cluster"`), **no class weighting**. Report odds ratios with 95% CIs.
11. Drop `is_bugfix` from the model if its VIF > 5 (VIF computed with a constant).
12. Model 2: TF-IDF with bigrams/trigrams, only on negative **Core** reviews of spike versions,
    and only on reviews with **at least 3 words**. BERTopic is not used.

## Baseline and spike definition (locked)
13. **Baseline:** the internal historical average negative review rate of RAID: Shadow
    Legends in this sample: all in-window reviews of the study window (Jan 2025 - Nov
    2026). It is **23.3% for All** and **17.5% for Core**. It is not an industry or
    competitor benchmark.
14. **All vs. Core:** All = every in-window review. Core = only Android reviews matched
    by version.
15. **Spike rule (Core):** a patch is a spike if the lower limit of the 95% Wilson
    confidence interval of its Core rate is above the Core baseline. Core is used
    because iOS reviews appear only from patch `11.60` onward and are much more negative
    (44.1% in window), so the All rate is pushed up in recent patches. Core also leaves
    out date-joined reviews (51.4% negative), so all 27 patches have the same mix.
16. **Spike versions:** `10.55`, `11.75`, `11.95`.

## Repository structure
```
RAID_Shadow_Legends/
├── data/raw/          # scraped data, never edited
├── data/processed/    # cleaned and joined tables
├── docs/              # labeling_rubric.md, patch_notes_summary.md
├── notebooks/         # one notebook per phase
├── reports/           # final PDF report and figures
├── README.md
├── CLAUDE.md
└── requirements.txt
```

## Current status
| Phase | Status |
|---|---|
| 1. Data ingestion | Done: 50,000 Google Play + 500 App Store reviews, 36 store versions, patch notes labeled (27 content patches) |
| 2. Data cleaning | Done: `02_data_cleaning.ipynb` → `data/processed/reviews_clean.csv` (50,500 rows, no rows dropped) |
| 3. ETL | Done: `03_etl.ipynb` → `data/processed/reviews_patches.csv` (9,252 in-window reviews, 27 patches) |
| 4. EDA | Done: `04_eda.ipynb` (highest VIF 1.53, Core spikes `10.55`, `11.75`, `11.95`) |
| 5. Modeling | Done: `05_modeling.ipynb` (no significant category effect; time trend OR 1.016 per patch) |
| 6. Visualization and report | Done: `06_visualization_and_report.ipynb`, `reports/final_report.pdf` (source: `reports/final_report.html`) |

## Phase 6 report requirements
- Define **baseline** explicitly (decision 13) and explain the **Core vs. All** spike
  selection method (decisions 14-15).
- If Model 1 finds no significant category coefficients, state that **I found no
  evidence that the generic update category drives negative review spikes**, and that
  the spikes belong to specific patches (`10.55`, `11.75`, `11.95`). Say that this is
  why Model 2 (TF-IDF) is needed: to look for the likely cause of each spike. Do not
  write it as proof that categories have no effect (27 patches give low power), and do
  not present TF-IDF terms as proven causes.
- Chart and table labels: `Negative Review Rate (%)`, `Prevalence (% of reviews)`.

## Known limitations (keep README in sync)
- `10.60.5` (TMNT) and `10.70.2` are merged into `10.60` / `10.70` by truncation.
- `is_rebalance` = 1 in 23 of 27 patches; the 4 zeros are all event patches.
- iOS covers only the most recent 500 reviews (Jun - Nov 2026, Apple RSS feed).
- Google Play stores the date of the last edit, not the first post.
- Google Play times are in local time (Israel), not UTC (`google-play-scraper` behavior);
  App Store times are UTC.
- Patch labels stay as labeled blind (e.g. `11.95` has `is_rebalance = 0`). The Mercurial
  set change announced on 2026-11-19 (for the December update) is qualitative context only.
- Reviews with no version (14% of in-window rows, all Android) are far more negative
  than version-matched ones (51% vs 18% on Android). Controlled with `is_date_joined`.
