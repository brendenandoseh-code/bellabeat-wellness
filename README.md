# Bellabeat Case Study: How Can a Wellness Technology Company Play It Smart?

**Author:** Brenden Andoseh · [LinkedIn](https://www.linkedin.com/in/brenden-andoseh-189484177/)
**Stack:** Python (pandas) · Jupyter
**Data:** [Fitbit Fitness Tracker](https://www.kaggle.com/datasets/arashnic/fitbit) (33 users · 31 days · 2016 · US, CC0) + [LifeSnaps](https://www.nature.com/articles/s41597-022-01643-5) (71 users · 4 months · 2021–22 · EU)

> My Google Data Analytics certificate capstone. The Fitbit dataset this case study usually relies on is small (33 users) and nearly ten years old, so instead of trusting it alone I re-ran the key questions on a second, independent dataset (LifeSnaps: 71 European users, 2021–22). The findings that showed up in both are the ones I felt comfortable building recommendations on.

---

## Business problem
Bellabeat makes health-focused smart products for women. To sharpen marketing, how are people *actually* using smart fitness devices day to day — across the market, not just Bellabeat's own — and what should that change about the message?

## The data
Two independent, real-world datasets, analyzed with the **same CDC-aligned activity thresholds** so they're comparable:
- **Fitbit** — 33 users, 31 days (Apr–May 2016), 18 Fitabase CSVs, US, no demographics.
- **LifeSnaps** — 71 users, ~4 months (2021–22), Fitbit Sense + surveys, Greece/Cyprus/Italy/Sweden, *with* age/gender/BMI.

## Method
Standard clean → validate → analyze workflow on each dataset, then a cross-dataset comparison:
- **Validate** — removed duplicate sleep records, dropped zero-step days as likely non-wear, flagged sparse fields (only 24/33 Fitbit users logged sleep, 8 logged weight; LifeSnaps mood/stress were 69%+ missing and excluded).
- **Clean & enrich** — added `DayOfWeek`, `TotalActiveMinutes`, `SleepEfficiency`, and CDC activity tiers; merged activity + sleep per user-day.
- **Analyze** — activity-tier distribution, the sitting↔sleep relationship, and weekly routine patterns.
- **Guard against pseudoreplication** — headline correlations are recomputed **per-user** (one row per person's average), not on pooled user-days, so heavy loggers don't dominate.

## Key findings *(consistent across both datasets)*
1. **People sit far more than they move.** Users were sedentary roughly **14–16 hours/day**; in the Fitbit set **100% (33/33)** averaged over 10 sedentary hours. Average steps (**~8,300/day**) fell short of the 10,000 benchmark.
2. **The more people sit, the less they sleep.** Sedentary time had a strong *negative* association with sleep in both datasets — and it **strengthened** when measured per-user (habitual behavior), while **step count barely related to sleep at all**. The lever for better sleep is *less sitting*, not just more steps.
3. **Movement is routine-driven, not intentional.** Activity rose midweek and dipped on specific days — schedule, not deliberate exercise.
4. **Women were slightly more active** (in the one dataset with gender) — more steps, active minutes, and sleep.

## Recommendations
- **Set targets from each user's baseline** rather than a flat 10,000-step goal. Most users in both datasets sat well below that, so a fixed target reads as discouraging more than motivating.
- **Build messaging around sitting, not just steps.** Reduced sitting was the pattern most consistently tied to better sleep across both datasets, and it's a lower bar to act on than "exercise more." I'd weight it more heavily than the step-count angle, which barely moved with sleep.
- Where a claim gets used in marketing, it's worth noting it **held across two independent datasets** (different years, countries, devices) — that replication is the main reason I'd stand behind these three points and not the noisier mood/stress fields I had to drop.

## Honest notes (data caveats)
- Treat as **directional insights**, not definitive conclusions. Fitbit data is 10+ years old, 33 self-selected/compensated users, 31 days, no demographics, no wear-time indicator.
- LifeSnaps is larger but a convenience sample (university mailing lists), skews male (≈59%), entirely European; some BMI values are stored as ranges (self-reported brackets).
- **Compositional bound:** within a day, minutes sum to ~1440, so sleep and sedentary time are *partly* negative by construction — the per-user, between-person analysis sidesteps this, and the association still holds.
- Raw data files are **not committed** here; download from the source links above to reproduce.

## How I used AI

I used an AI assistant for three things here: drafting and debugging the Python, learning methods I hadn't used before, and editing the prose in this README.

I did not use it to decide what to analyze or to interpret the results. The questions, the analytic choices, and every finding and recommendation above are mine. I can walk through any number on this page and explain why it's there.

## Reproduce it
```powershell
# Place the Fitbit (Fitabase CSVs) and LifeSnaps data alongside the notebook, then:
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=python3 "Bellabeat Data Analysis.ipynb"
```

## Files
```
bellabeat-wellness/
├─ README.md                    ← this file
└─ Bellabeat Data Analysis.ipynb ← full capstone (two datasets, clean → analyze → recommend)
```
