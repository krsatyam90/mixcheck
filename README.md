# Mixcheck

Mixcheck separates changes in activation within signup groups from changes in who signed up. It runs locally in a browser and exports a short report with the input counts.

## Why the headline can mislead

In this synthetic example, activation means creating a first project within seven days.

| Signup route | Before | After | Change |
| --- | ---: | ---: | ---: |
| Invited teammates | 160 / 200 | 525 / 700 | 80% → 75% |
| Self-serve | 240 / 800 | 75 / 300 | 30% → 25% |
| Overall | 400 / 1,000 | 600 / 1,000 | 40% → 60% |

Invited teammates grew from 20% to 70% of signups. Using the original shares, the new activation rate is **35%**. Changes within groups account for −5 percentage points. The shift in signup mix accounts for +25 points at the new rates.

I’d check whether both cohorts had seven full days to activate before expanding the rollout. This comparison alone cannot establish what caused the change.

## Try it

[Download Mixcheck](https://github.com/krsatyam90/mixcheck/archive/refs/heads/main.zip), extract it and open `index.html`. Select **Edit or import CSV**. Change the last count from 75 to 90 and run the comparison. At the original mix, activation is now 39%. Choose **Export brief** to save the report.

## CSV format

```csv
segment,before_users,before_activated,after_users,after_activated
Invited teammates,200,160,700,525
Self-serve signups,800,240,300,75
```

Use mutually exclusive segments with users in both periods. The tool rejects missing denominators instead of silently dropping new channels. Use plain UTF-8 labels without quoting or embedded commas, up to 200 rows and 64 KB. Data stays in the tab until you reload. The exported file contains your counts.

## Verification

From this directory, run `node --test test.cjs` with Node 20 or newer. For the browser checks, install Python Playwright and Chromium, then run `python browser_test.py`. The tests cover narrow and wide screens, CSV import, invalid input, export and refresh.
