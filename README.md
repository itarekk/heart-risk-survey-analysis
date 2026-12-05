# Heart Risk Survey Dashboard

A Power BI dashboard built from a 693-response health survey of students and staff at a university in Egypt. It compares self-reported habits (sleep, exercise, daily steps, water and salt intake, energy drinks, smoking attitudes) and family medical history with self-reported heart problems, and highlights the patterns worth a closer look.

**Open the live dashboard:** [app.powerbi.com/view](https://app.powerbi.com/view?r=eyJrIjoiYzAzNjlhNjgtMWNlNC00MWRhLThlMjItMmUxN2RjMmVmODhkIiwidCI6IjJmOTRmZmFhLWE0NGUtNGZkNC1iNzIwLWQwMDRlYjY3YWE5NCJ9)

## Data, privacy and permission

- **No identifying information.** The survey did not collect names, contact details, ID numbers or submission timestamps, so no response can be traced back to a person.
- **Aggregated only.** Everything published here is a group result: counts, percentages and averages. No respondent-level rows are shown.
- **Raw data is not included.** The raw survey file, the cleaned working file and the Power BI file are not in this repository, and were never committed to its history.
- **Published with the data owner's permission.** The analysis was delivered as a client project and is published here with their agreement.
- The survey includes respondents under 18, which is the main reason the underlying data stays private.

## What's in this repository

| File | What it holds |
|---|---|
| `README.md` | This page |
| `Data_Cleaning.md` | How the raw responses were prepared, step by step |
| `Data_Model.md` | The star schema and the tables |
| `DAX_Measures.md` | Every measure and calculated column, with the DAX |

There is no data file and no `.pbix` here. If you want to see the logic, read the three documents; they contain the whole method.

## The dashboard

1. **Cover**: what the survey covers and the sample size.
2. **Headline findings**: the gender comparison across exercise, sleep, steps, family history and heart problems.
3. **KPIs, exercise type and age**: heart-problem rate, heart cases, respondent count, high-risk share, and the breakdown by exercise type and age group.
4. **Sleep by energy-drink intake**: the cross-tab that carries most of the story, plus weight group and gender share.
5. **Blood pressure, smoking belief, steps and water**: the remaining habits, one chart each.

## Data model

One fact table, `DATA TEST` (693 rows), and four dimension tables (`Dim_Gender`, `Dim_Job`, `Dim_Smoking`, `Dim_Steps`), joined on `ID` with single-direction filters. Each dimension holds one row per respondent, so the joins are one-to-one and the counts stay correct. A calculated column, `Heart_Risk_Level`, groups each respondent as Low, Medium or High on an exploratory six-flag index.

Full schema: [Data_Model.md](Data_Model.md).

## DAX

17 measures plus the calculated columns: totals, heart cases, the self-reported heart-problem rate, high-risk share, the habit percentages, averages, and the HTML measures behind the custom KPI cards.

Full code: [DAX_Measures.md](DAX_Measures.md).

## Key findings

- **Family history:** 28 of 165 respondents with a family history of heart disease (17.0%) reported a heart problem, against 24 of 421 without (5.7%).
- **Energy drinks:** 7 of 24 respondents drinking three or more a day (29.2%) reported one, against 30 of 458 drinking none (6.6%).
- **Sleep:** 18 of 114 respondents sleeping under six hours (15.8%) reported one, against 32 of 512 sleeping six to eight hours (6.2%).
- **Overall:** 55 of 693 respondents (7.9%) reported a heart problem.

These are associations in one sample, not proof of cause.

## Method notes

- 729 responses were received; 36 were removed for errors in age and weight, leaving 693 in the model. The per-reason split is not recorded.
- Unanswered water intake (158 respondents) is kept as `Unknown` and is not counted as low intake.
- The risk level is an exploratory index, not a medical score. It is not used to predict anything, and the self-reported heart answer is deliberately left out of it.

## Limitations

- Every answer is self-reported, including the heart-problem question. This is not a medical diagnosis, and nothing here assesses clinical risk.
- Associations only. Nothing here establishes causation.
- One university sample, mostly aged 18-24. Results describe this sample and do not generalise.
- Some subgroups are small (24 respondents drink three or more energy drinks a day), so their percentages are unstable.

## Tools

Power BI: Power Query for the cleaning, DAX for the measures, and the HTML Content visual for the KPI cards.
