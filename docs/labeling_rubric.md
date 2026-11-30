# Patch Notes Labeling Rubric

This rubric defines how each RAID: Shadow Legends patch is labeled. The goal is that
two people (or the same person on two different days) give the same labels to the
same patch notes.

## General rules

1. **Unit of labeling:** one `major.minor` version (e.g. `11.80`). Builds with a third
   digit (e.g. `11.80.1`, `11.75.5`) are merged into their `major.minor` row. Third
   digits differ by platform for the same release (Android `11.75.5`, iOS `11.75.8`),
   so they are build numbers, not separate patches. Everything released inside the
   `11.80` cycle (main patch + any hotfix) is labeled in the `11.80` row.
2. **Study window:** versions first seen between 2025-01-01 and 2026-11-30
   (`10.10` to `11.95`, 36 versions).
3. **Multi-label:** a patch can have several labels at once. Each label is decided
   independently: `1` if the rule is met, `0` if not.
4. **Source:** only the official patch notes (Plarium forum / official news post).
   Fan sites can be used to find the date, but labels come from the official text.
5. **Label what the notes say, not what players felt.** Never look at the reviews
   before labeling a patch. This avoids labeling a patch as "monetization" because
   reviews were angry.
6. **When in doubt, label `0`** and write the reason in the `notes` column.
7. **Date:** `date_of_launch` = the date of the official patch notes post. If the
   post says the update goes live on a different date, use the live date.

## Categories

### `is_rebalance` - Champion rebalance
**Label `1` if** the notes change the stats or skills of at least one **existing**
champion (buff or nerf): damage, cooldowns, skill effects, auras, base stats.

**Label `0` if:**
- Only **new** champions are added (no change to existing ones).
- A champion skill is fixed because it did not work as described (that is a bug fix).
- Only visual changes (animations, models, lore).

**Examples:** "Skartorsis: cooldown reduced from 4 to 3 turns" → `1`.
"New champion added to the Index" → `0`.

### `is_new_mode` - New game mode or content
**Label `1` if** the notes add new **playable content that did not exist before**:
a new boss, a new dungeon, a new tower or area, a new PvP mode, a new permanent or
new-format event mode.

**Label `0` if:**
- Recurring rotations of existing content (e.g. the regular boss rotation in an
  existing tower, a tournament that repeats).
- New difficulty levels or stages inside an existing mode, unless the notes present
  them as a major new feature.
- Quality-of-life changes to an existing mode (new buttons, faster battles).

**Examples:** "Introducing the Hydra Clash for Clans" → `1`.
"Added a Quick Battle button to the Clan Boss" → `0`.

### `is_monetization` - Monetization offer
**Label `1` if** the notes add or change anything that players can **pay for**, or
change how paid items work:
- New or changed battle pass / passes / subscriptions / cards (e.g. "Raid Card").
- New fragment or summon events tied to paid currency or paid packs.
- Changes to the in-game store: new packs, prices, bundles, offers.
- Changes to drop rates, summon rates or pity systems for paid summons.

**Label `0` if:**
- Free rewards only (login rewards, free events with no paid option).
- Changes to free currencies that cannot be bought.

**Examples:** "Platinum Raid Card added" → `1`. "Daily login rewards updated" → `0`.

### `is_bugfix` - Major bug fix / hotfix
**Label `1` if, within that `major.minor` cycle, at least one** of these is true:
- Plarium released an **official hotfix** (a post announced as a hotfix or an urgent
  fix) during the cycle.
- The notes fix a **critical issue**: crashes, login or connection problems, lost
  progress or lost items, payment or purchase problems, or a game mode that could not
  be played.

A third version digit in the store (e.g. `11.75.5`) is **not** enough on its own: it
must be backed by an official hotfix or critical-fix post.

**Label `0` if:**
- Only routine fixes: "various bug fixes", text, visual or translation fixes, minor
  balance-related fixes.

**Examples:** "Fixed an issue where the game crashed on launch on some devices" → `1`.
"Fixed several typos and minor visual issues" → `0`.

## Patch_Notes table template

| Column | Type | Description |
|---|---|---|
| `version` | text | `major.minor` (e.g. `11.80`). Always read as text: as a number, `11.80` becomes `11.8` |
| `date_of_launch` | date | `YYYY-MM-DD`, from the official notes |
| `first_review_date` | date | Pre-filled: earliest review on this version (both stores). Only a reference to find the notes, not the launch date |
| `source_url` | text | Link to the official patch notes |
| `is_rebalance` | 0/1 | See rules above |
| `is_new_mode` | 0/1 | See rules above |
| `is_monetization` | 0/1 | See rules above |
| `is_bugfix` | 0/1 | See rules above |
| `notes` | text | Short reason for any doubtful label |

## Consistency check

After labeling all patches, wait at least one week and label a random 20% of the
patches again **without looking at the first labels**. Compare both rounds with
Cohen's kappa (`sklearn.metrics.cohen_kappa_score`) for each category.

- Kappa ≥ 0.8: labels are reliable.
- Kappa < 0.8: review the rule for that category, fix it, and relabel.

Report the kappa values in the final report (Appendix).
