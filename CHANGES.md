# eICU cleaning notebooks: `Cleaning/` on branch `eicu`

**Never merge `eicu` into `main`.** On this branch the notebooks in `Cleaning/` are the eICU-CRD version;
they replace the MIMIC-IV notebooks, which stay unchanged on `main`. `Analysis/` is untouched.

## What changed, cell by cell
The first commit only removes MIMIC-IV results from `Cleaning/` (notebook outputs, `validation_outputs/`, the
two PDFs, `archive_5_organize.ipynb`, `.ipynb_checkpoints/`). The code changes follow, one commit per item, and
leave the notebooks without outputs. To see only the code changes, notebook cell by notebook cell (the
MIMIC-IV notebooks without outputs against the eICU notebooks without outputs):

https://github.com/GeorgiosMavrakis/Organizing-pipeline/compare/00934f8ff094645a0f26b5360dc752722b69a9f3...464d8cff064cd20e5614ec74eea25d5a1b6d811f

or locally: `git diff 00934f8ff094645a0f26b5360dc752722b69a9f3 464d8cff064cd20e5614ec74eea25d5a1b6d811f -- Cleaning/`. The bedside-monitor
fallback and the batches of stays came later, in their own commits (the last two code commits). The outputs of a run, if present, are in a separate
commit on top of the code commits.

## How to run
1. Run BlendedICU branch `eicu` up to `episodes_eicu.py` (its `CHANGES.md`). It writes the inputs to
   `Dataset/eicu/from_pipeline/` (the per-unit-stay versions are kept in `from_pipeline/unit_stays/`).
2. From `Cleaning/`, run `1_organize`, `3_organize`, `4_organize`, `5_organize`, `6_validate` in that order
   (`2_organize` only makes a 5,000-stay subsample and is not needed by the others), e.g.
   ```
   jupyter nbconvert --to notebook --execute --inplace 1_organize.ipynb
   ```
   The parquet files go to `Dataset/eicu/from_pipeline/` (gitignored); `6_validate` writes its reports to
   `Cleaning/validation_outputs/` and `4_organize` the plots `numericals.pdf` and `categoricals.pdf` to
   `Cleaning/`, as on `main`.
   **Full cohort: run `1_organize` and `3_organize` in batches of stays.** With the bedside-monitor values the
   long table has about 680 million rows; in one go the two notebooks need about 250 and 380 GB of memory. Set
   `ORGANIZE_BATCH="i/N"` and run both notebooks for i = 1 ... N in order (the stay ids sorted and split into N
   parts); the last batch joins the N results into `ltm_clipped_grided.parquet`, then `4_organize`, `5_organize`
   and `6_validate` run once, with `ORGANIZE_BATCH` unset. `2_organize` reads the whole `ltm.parquet`, which a batch
   run does not write: skip it. Each step works stay by stay, so the result equals one run (checked on a
   5,000-hospitalisation sample with 3 and 7 batches: identical tables, reports and plots).
   ```
   for i in $(seq 1 10); do
     ORGANIZE_BATCH=$i/10 jupyter nbconvert --to notebook --execute --inplace 1_organize.ipynb
     ORGANIZE_BATCH=$i/10 jupyter nbconvert --to notebook --execute --inplace 3_organize.ipynb
   done
   ```
3. Set `NUMEXPR_MAX_THREADS=1`. On Windows, multithreaded runs of `3_organize` once skipped a clip bound
   silently and once wrote every last-value column empty; single-threaded runs have been clean since. The two
   `eicu-assert-*` cells stop the run if it happens again.
4. The follow-up horizon is set in `Cleaning/study_parameters.json` (`horizon_days`: **7** on this branch; the
   notebooks on `main` use 30). Follow-up ends at K = intime + 12 h + `horizon_days` days; an episode still in the
   ICU then is administratively censored (A 0, D 0, Y 0), and Z counts deaths after ICU discharge up to K.
   `5_organize` and `6_validate` read the same file, so change the value only there.

## The commits
| Commit | What |
|---|---|
| MIMIC-IV outputs and files removed | notebook outputs and execution counts cleared (code unchanged); `validation_outputs/`, the two PDFs, `archive_5_organize.ipynb`, `.ipynb_checkpoints/` removed |
| Paths; gridding fix | `../Dataset/eicu/` instead of `../Dataset/mimic-iv/`; the dropped-stays print counts from the labels instead of the MIMIC-IV cohort size; the gridding baseline (below) |
| GCS total; stop a bad run | `glasgow_coma_score` = the charted total, else the component sum; a note on the GCS exception to the same-time mean; cells `eicu-assert-clip`, `eicu-assert-last` |
| Ventilation classes | `vent_mode_map.json` + ventilator 301 / spontaneous 302; `4_organize` keeps both classes |
| Clip limits; bilirubin and platelets | `CLIP_RULES` paCO2 ≤ 120 mmHg, RR ≤ 60 /min (the 6_validate G5 limits; were 150 and 80); bilirubin and platelets kept as commented-out entries, out of the study for now |
| `sf_eicudata` | `5_organize`'s table renamed from `sf_mimicdata` |
| Inspection cells | the cells that showed fixed MIMIC-IV stay ids show stays picked from the data (the first stay of the table, the first with a ventilation class, the first with Z = 1); a commented-out CSV export of one MIMIC-IV stay removed |
| Ventilation maps | `vent_mode_map.json` and `4_organize`'s mode → class table hold only the eICU codes and classes |
| Comments | MIMIC-IV notes on `outtime` replaced by the eICU fact (an ICU death's time is the unit discharge, `outtime`) |
| `6_validate` | G1 labelled "within plausible bands" (bands unchanged); the closing review of the MIMIC-IV report removed |
| Follow-up horizon | `study_parameters.json` `{"horizon_days": 7}`, read by `5_organize` and `6_validate` (30 was typed in three places); the last decision `T_MAX = 2 * horizon_days - 1` (13; was 59) and the values in labels and comments are derived from it; names without the horizon: `mortality_after_discharge` (was `mortality_after_discharge_30d`), `truncate_followup_t`, `sf_eicudata_fu` |
| Bedside monitor as a fallback | `3_organize`, new cells `eicu-monitor-md` / `eicu-monitor-combine` right after the pivot: for 10 vital-sign variables, at each timestamp the nurse-charted value when there is one (also when the monitor has a value then), else the `<variable>_monitor` value from BlendedICU; the monitor columns are then dropped, and Combine ABP, O2 saturation, clipping and gridding run unchanged (MAP: each of its six inputs is nurse, else monitor) |
| Batches of stays (last commit) | `1_organize` / `3_organize`: optional environment variable `ORGANIZE_BATCH="i/N"`; `1_organize` reads batch i of the stays and writes `ltm_part<i>.parquet`, `3_organize` writes `ltm_clipped_grided_part<i>.parquet` and its last batch joins the parts into `ltm_clipped_grided.parquet`; unset = one run, as before (cells `fa88549e`, `e89258e5`, `7f9b6dc5`, `f02a3c74`) |

## Also relevant to the MIMIC-IV notebooks on `main`
- **Gridding baseline bug.** In `3_organize`'s gridding cell the baseline columns (intime, outtime, los,
  icu_mortality, ...) were taken from the observations left after the `k <= k_max` filter. A stay whose
  observations all fall after its last full window then gets grid rows with an empty baseline (`6_validate` B3
  crashes, A3/A7 fail). This branch takes the baseline from `ltm_wide_confounders`; baselines are constant per
  stay, so no other stay changes. 7 stays in a 5,000-hospitalisation eICU sample; the MIMIC-IV run had none,
  but `main` has the same code.
- **Clip limits.** `CLIP_RULES` allowed paCO2 up to 150 and RR up to 80, while `6_validate` G5 flags means above
  120 and 60. This branch uses the stricter limits; `main` is unchanged.
- **GCS.** For MIMIC-IV the total is still the component sum.
- **6_validate D2.** Its label says admin-censored stays have "los >= 725h", but the test flags only
  `los <= 713` (`(T_MAX + 1) * 12 - 12 + 5`). Both pass on the data (the shortest admin-censored stay is 737.9 h
  at 30 days, 185 h at 7 days); this branch keeps both values as they were, derived from the horizon.

## Result on a 50,000-hospitalisation eICU sample
Before the bedside-monitor fallback. (With it, on a 5,000-hospitalisation sample: windows without a value, heart
rate 9.8 → 0.5%, respiratory rate 12.2 → 1.7%, O2 saturation 18.4 → 0.9%, MAP 9.2 → 0.5%, temperature 8.7 → 6.9%;
one episode joins the cohort, the rest of the table is unchanged apart from these five covariates and
`n_obs_in_window`.) With the 7-day horizon: 44,879 ICU episodes in the analysis table (216,782 rows; at most 14 per episode); outcome
sums A 38,745, D 1,983, Z 609, Y 2,592, and 4,151 episodes administratively censored; vent mode per window:
ventilator 13.5%, spontaneous 30.0%, unknown 56.5%. `6_validate` 44/46: G4 fails (covariates more than 50%
missing) and **G1** fails, by design: its plausible bands describe a 30-day follow-up. At 7 days the
admin-censoring rate is 9.25% (band 0-5%; 0.38% at 30 days), because every episode still in the ICU at intime +
7.5 days is censored, and post-discharge mortality among the discharged is 1.57% (band 2-20%; 2.87% at 30 days),
because a death after K counts as Z = 0. The bands are left unchanged. (At 30 days the same sample gives 266,832
rows, A 42,235, D 2,474, Z 1,214, Y 3,688, and `6_validate` 45/46.)
