# RAID: Shadow Legends - Player Response to Game Updates (2025-2026)

> **Main question:** Which types of RAID updates (champion rebalances, new game modes,
> monetization offers, bug fixes) cause spikes in negative reviews, and what should
> the team do differently?

## Introduction

RAID: Shadow Legends is a collection RPG developed by **Plarium**, a mobile game
studio based in Herzliya, Israel. The game receives a new update every few weeks
(27 content patches in 23 months), and each update changes something players care about: champion strength,
new bosses and game modes, store offers, or bug fixes.

Some of these updates are followed by a wave of negative reviews in the app stores.
For a Product or LiveOps team, the key question is not *if* players complain, but
**which kind of change** makes them complain, and **why**.

In this project I combine two public data sources:

- **User reviews** from Google Play and the App Store.
- **Official patch notes**, labeled by type of update.

The goal is to measure the impact of each type of update on the probability of a
negative review, find the root causes in the review text, and turn the results into
clear recommendations for the team.

> This is an independent portfolio project built only with public data. It is not
> affiliated with or endorsed by Plarium.

## Scope
- **Study window:** January 2025 to November 2026, store versions `10.10` to `11.95`.
- These 36 store versions map to **27 content patches** (9 versions are technical
  rebuilds of a parent patch, with no patch notes of their own).
- **Data:** 50,000 Google Play reviews and 500 App Store reviews (the App Store feed
  only gives the most recent 500).

## Project phases

### 1. Data ingestion
Two tables:

| Table | Source | Main fields |
|---|---|---|
| Reviews | `google-play-scraper` (Google Play), Apple's public RSS review feed (App Store) | `review_id`, `date`, `stars` (1-5), `text`, `version`, `platform` (+ `title` on iOS) |
| `data/raw/patch_notes.csv` | Official patch notes, and a fan archive that copies them | `version`, `content_patch`, `date_of_launch`, `first_review_date`, `is_rebalance`, `is_new_mode`, `is_monetization`, `is_bugfix`, `notes` |

Patch categories (full rules in [`docs/labeling_rubric.md`](docs/labeling_rubric.md)):
- **Champion rebalance:** nerfs or buffs of champions.
- **New game mode:** new bosses, new towers, PvP modes.
- **Monetization offer:** new battle passes, fragment events, store changes.
- **Major bug fix / hotfix:** hotfix releases, or fixes to critical issues (crashes,
  login, lost progress, payments). Routine "various bug fixes" do not count.

**iOS note:** `app-store-scraper` was tested first, but it breaks `requests` on
Python 3.13. iOS reviews come from Apple's public RSS review feed instead, which
includes the app version but only the most recent ~500 reviews.

### 2. Data cleaning
No rows are dropped in this phase. Problems are flagged and counted.
- **Version standardization:** truncate versions like `11.75.5` to `11.75`
  (`version_mm`). The third digit is a build number, so builds merge into their
  `major.minor` row.
- **Missing values:** reviews with no `version` (6,798) and with no text (3) are
  counted. No-text reviews stay in for Model 1 and are excluded only from TF-IDF.
- **Duplicates:** 0 duplicates on `review_id`. Repeated texts (e.g. "good game") are
  distinct users, so they are kept: dropping them would bias the negativity rate.
- **Edited reviews:** Google Play stores the date of the last edit. Reviews dated more
  than 60 days after their version first appeared are counted as an audit metric only.
  The day 0-14 post-patch window excludes them.
- **Language and noise:** reviews are **not** filtered by language. The scrape already
  uses the English store feed, and `langdetect` misclassifies short English text
  (e.g. "good game" as Somali). For TF-IDF, only reviews with **at least 3 words** are
  used.

### 3. Data preparation (ETL)
- **Update-type encoding:** binary columns `is_rebalance`, `is_new_mode`,
  `is_monetization`, `is_bugfix` (one patch can have several types).
- **Target:** `is_negative = 1` for 1-2 star reviews, `0` for 3-5 stars.
- **Join:** each store version (`version_mm`) is mapped to its parent
  `content_patch` (9 of the 36 store versions are technical rebuilds with no own
  patch notes). Reviews are joined to patches on `content_patch`. Fallback for
  reviews with no version: join by date range (the patch that was live on the
  review date).
- **Post-patch window:** each patch starts at `min(date_of_launch, first_review_date)`,
  because the store release often comes 1-3 days before the patch notes post. A review
  is in the window from day 0 to day +14, or until the next patch starts, whichever
  comes first.
- **Feature engineering:** `days_from_patch`, `is_android` (1 = Android, 0 = iOS),
  `is_date_joined` (1 = review with no version, matched by date), and
  a `tfidf_eligible` flag (at least 3 words). The TF-IDF matrix itself is built in
  Phase 5, because it needs the spike versions found in Phase 4.

### 4. Exploratory data analysis
- **Class distribution** of `stars` and `is_negative` (class imbalance check).
- **Spike detection:** negativity rate and review volume by `content_patch`.
- **Baseline:** the internal historical average negative review rate of RAID: Shadow
  Legends in this sample: all in-window reviews of the study window (Jan 2025 - Nov
  2026). It is **23.3% for All** and **17.5% for Core**. It is not an industry or
  competitor benchmark.
- **All vs. Core:** All = every in-window review. Core = only Android reviews matched
  by version.
- **Spike rule (Core):** a patch is a spike if the lower limit of the 95% Wilson
  confidence interval of its Core rate is above the Core baseline. Core is used
  because iOS reviews appear only from patch `11.60` onward and are much more negative
  (44.1% in window), so the All rate is pushed up in recent patches. Core also leaves
  out date-joined reviews (51.4% negative), so all 27 patches have the same mix.
- **Spike versions:** `10.55`, `11.75`, `11.95`.
- **Correlation and multicollinearity:** correlation matrix and VIF of the update-type
  variables, `is_android` and `is_date_joined`, to make sure their effects can be separated.
  `is_bugfix` is dropped from the model if its VIF is above 5.
- **Preliminary time series:** negativity rate over time, with a vertical line for
  each patch release.

### 5. Modeling
Two complementary models:

1. **Inferential logistic regression** (`statsmodels.Logit`): measures the isolated
   effect of each update type on the probability of a negative review, reported as
   odds ratios with 95% confidence intervals and p-values. No class weighting, to keep
   probabilities calibrated and coefficients easy to interpret.
   **Standard errors are clustered by `content_patch`** (`cov_type="cluster"`): all
   reviews of the same patch share the same patch labels, so they are not independent.
   The real sample size for the update effects is the number of patches (27), not the
   number of reviews. Two controls are included: `is_android` (platform) and
   `is_date_joined` (reviews with no version, matched by date, which are much more
   negative). Two sensitivity checks: (a) add a linear time trend (`patch_order`),
   (b) Core reviews only.
2. **Text analysis** (TF-IDF with bigrams and trigrams): applied only to negative
   **Core** reviews with at least 3 words in the three spike patches, to look for the
   likely cause of each spike. A keyword theme count (spending, pop-ups, login / account
   access, nerf / Mercurial) supports it. The samples are small (45-54 reviews per
   spike), so the terms are leads, not proven causes. TF-IDF was chosen over BERTopic
   because it is lighter, transparent, and easy to explain.

### 6. Data visualization and storytelling
A story-style report ([`reports/final_report.pdf`](reports/final_report.pdf), source
`reports/final_report.html` + `report.css`, printed with Google Chrome) with:
- **Time series:** Core negative review rate with the three spike patches.
- **Forest plot of odds ratios:** the four update types, main model vs. Core only.
- **TF-IDF terms and theme heatmap:** main complaints in each spike patch.
- **A "Chart takeaway" box** under every chart.

Notebook 06 prints the PDF with Google Chrome (the path in the notebook is the macOS one).

## Data availability

The review text files are **not** in this repository, because they contain text written by
real players (no names or IDs are kept, but some reviews include personal details):

| File | Recreated by |
|---|---|
| `data/raw/google_play_reviews_raw.csv`, `data/raw/app_store_reviews_raw.csv` | `01_data_ingestion.ipynb` |
| `data/processed/reviews_clean.csv` | `02_data_cleaning.ipynb` |
| `data/processed/reviews_patches.csv` | `03_etl.ipynb` |

The patch labels (`data/raw/patch_notes.csv`) and all summary tables in `data/processed/`
are included. Note that the stores return only the **newest** reviews, so scraping again
gives a different sample and slightly different numbers than in the report.

## Repository structure

```
RAID_Shadow_Legends/
├── data/
│   ├── raw/            # patch labels (review files not published, see above)
│   └── processed/      # summary tables (review tables not published)
├── docs/
│   ├── labeling_rubric.md     # rules to label patch notes
│   └── patch_notes_summary.md # patch summaries and content_patch grouping
├── notebooks/
│   ├── 01_data_ingestion.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_etl.ipynb
│   ├── 04_eda.ipynb
│   ├── 05_modeling.ipynb
│   └── 06_visualization_and_report.ipynb
├── reports/            # final PDF report and figures
├── README.md
├── CLAUDE.md
└── requirements.txt
```

## Status

| Phase | Status |
|---|---|
| 1. Data ingestion | Done |
| 2. Data cleaning | Done |
| 3. ETL | Done |
| 4. EDA | Done |
| 5. Modeling | Done |
| 6. Visualization and report | Done |

## Findings and recommendations
Full report: [`reports/final_report.pdf`](reports/final_report.pdf).

- I found no evidence that the generic update category drives negative review spikes.
  The spikes belong to specific patches: `10.55`, `11.75`, `11.95`.
- The odds of a negative review rise about 1.6% with each patch (OR 1.016, 95% CI
  1.004 - 1.029). This does not prove player fatigue.
- `11.95` reviews react to a Mercurial gear set change announced on 2026-11-19 for the
  December update. `10.55` and `11.75` show mostly general complaints.
- Recommendations: monitor sentiment after every patch and balance announcement, diagnose
  the slow rise with retention and support data, test softer transitions for gear nerfs,
  and check the login issues reported in `11.75`.

## Limitations (recorded so far)
- **Reviewers are not all players.** Results describe what reviewers say. Comparing
  patches with each other reduces this bias, because it is roughly constant across
  releases.
- **Version truncation merges two releases:** `10.60.5` (TMNT collaboration,
  2025-08-21) is merged into `10.60`, and `10.70.2` (2025-09-04) into `10.70`. The
  14-day window of 10.60 ends before 2025-08-21, so most TMNT reactions fall outside
  it, but they are not modeled separately.
- **`is_rebalance` has little variation:** it is 1 in 23 of 27 patches. The 4 patches
  with no rebalance (11.65, 11.71, 11.85, 11.95) are all event or collaboration
  patches, so its effect cannot be separated from "event patch".
- **Patch summaries come partly from a fan archive** that copies the official notes;
  labels were checked against the official text where available.
- **Reviews with no version are much more negative** (51% vs 18% on Android, 14% of
  in-window reviews). A possible reason is that the player had already uninstalled the
  app, but the data cannot prove it. It is controlled with `is_date_joined`.
- **Time zones differ:** Google Play times are in local time (Israel), App Store times
  in UTC.
- **iOS history is short:** only the most recent 500 App Store reviews (Jun - Nov 2026).
- **Edited reviews:** Google Play keeps the date of the last edit, so a few reviews
  can appear in a later window than when they were first written.
