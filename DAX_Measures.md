# DAX Measures

Measures in the report, copied from the Power BI model, followed by the calculated columns. The KPI card measures return HTML for the HTML Content visual.

## High Risk %

```dax
DIVIDE(CALCULATE(COUNTROWS(FILTER('DATA TEST','DATA TEST'[Heart_Risk_Level]="High"))), COUNTROWS('DATA TEST'))
```

## Total Respondents

```dax
COUNTROWS('DATA TEST')
```

## AVG Salt intake

```dax
AVERAGE('DATA TEST'[AVG_Daily_Salt_intake])
```

## Heart_Risk_Score_Measure

```dax
AVERAGEX(
    FILTER('DATA TEST', NOT(ISBLANK('DATA TEST'[Heart_Risk_Level]))),
    SWITCH(
        'DATA TEST'[Heart_Risk_Level],
        "Low", 1,
        "Medium", 2,
        "High", 3,
        BLANK()
    )
)
```

## AVG_Sleep

```dax
AVERAGE('DATA TEST'[Sleep hours])
```

## Average_Age

```dax
AVERAGE('DATA TEST'[Age])
```

## No_Exercise_Percentage

```dax
DIVIDE(
    CALCULATE(COUNTROWS(FILTER('DATA TEST', 'DATA TEST'[Do you exercise ?] = "No"))),
    COUNTROWS('DATA TEST')
)
```

## Family_Heart_History_Percentage

```dax
DIVIDE(
    CALCULATE(COUNTROWS(FILTER('DATA TEST', 'DATA TEST'[Family heart history ?] = "Yes"))),
    COUNTROWS('DATA TEST')
)
```

## Water groups (no longer a measure)

The old `Water_Intake_Category` measure is outdated and is not documented here any more. It had a bug: in DAX, `BLANK() < 1` evaluates to TRUE, so respondents who did not answer the water question were counted as "< 1L".

Water groups are now a column, `AVG_water_intake`, created in Power Query. Groups: 0.5-1 L, 1-2 L, 2-3 L, 3+ L and Unknown. Unanswered water intake stays in Unknown, separate from the real groups. The group counts add up to 693 (117 + 227 + 133 + 58 + 158).

Power Query step (from the model):

```m
each if [AVG_Daily_Water_intake] = null then "Unknown"
else if [AVG_Daily_Water_intake] = 0.75 then "0.5-1 L"
else if [AVG_Daily_Water_intake] = 1.5 then "1-2 L"
else if [AVG_Daily_Water_intake] = 2.5 then "2-3 L"
else if [AVG_Daily_Water_intake] = 3 then "3+ L"
else "Review"
```

`AVG_Daily_Water_intake` holds the midpoint of each answer band (0.75, 1.5, 2.5, 3); a blank answer stays null.

## Heart Cases

```dax
COALESCE (
    CALCULATE ( COUNTROWS ( 'DATA TEST' ), 'DATA TEST'[Heart problems ?] = "Yes" ),
    0
)
```

## Self-reported heart problem

```dax
DIVIDE ( [Heart Cases], [Total Respondents] )
```

## HD % Family History

```dax
CALCULATE ( [Self-reported heart problem], 'DATA TEST'[Family heart history ?] = "Yes" )
```

## HD % Low Sleep

```dax
CALCULATE ( [Self-reported heart problem], 'DATA TEST'[Sleep hours] < 6 )
```

## HD % No Exercise

```dax
CALCULATE ( [Self-reported heart problem], 'DATA TEST'[Exercise_Flag] = "No" )
```

## KPI Card HTML

```dax
"<div style='background:#A42A3A;color:white;padding:16px;border-radius:12px;text-align:center;font-family:Segoe UI'>
<div style='font-size:32px;font-weight:bold'>" & FORMAT([Self-reported heart problem], "0.00%") & "</div>
<div style='font-size:13px'>Heart Disease % (self-reported)</div>
</div>"
```

## KPI Row 3 HTML

```dax
VAR card = "background:#A42A3A;color:white;padding:14px;border-radius:12px;text-align:center;flex:1;font-family:Segoe UI;"
RETURN
"<div style='display:flex;gap:10px'>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Self-reported heart problem], "0.00%") & "</div><div style='font-size:12px'>Self-reported heart problem %</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([HD % Family History], "0.00%") & "</div><div style='font-size:12px'>Heart problem % (Family history)</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([HD % Low Sleep], "0.00%") & "</div><div style='font-size:12px'>Heart problem % (Low sleep)</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([HD % No Exercise], "0.00%") & "</div><div style='font-size:12px'>Heart problem % (No exercise)</div></div>
</div>"
```

## KPI Row HTML

```dax
VAR card = "background:#A42A3A;color:white;padding:14px;border-radius:12px;text-align:center;flex:1;font-family:Segoe UI;"
RETURN
"<div style='display:flex;gap:10px'>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Self-reported heart problem], "0.00%") & "</div><div style='font-size:12px'>Self-reported heart problem %</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Heart Cases], "0") & "</div><div style='font-size:12px'>Heart Cases</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Total Respondents], "0") & "</div><div style='font-size:12px'>Total Respondents</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([High Risk %], "0.00%") & "</div><div style='font-size:12px'>High Risk %</div></div>
</div>"
```

## KPI Row 2 HTML

```dax
VAR card = "background:#A42A3A;color:white;padding:14px;border-radius:12px;text-align:center;flex:1;font-family:Segoe UI;"
RETURN
"<div style='display:flex;gap:10px'>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([AVG_Sleep], "0.00") & "</div><div style='font-size:12px'>AVG Sleep hour</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Average_Age], "0.00") & "</div><div style='font-size:12px'>AVG Age</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([No_Exercise_Percentage], "0.00%") & "</div><div style='font-size:12px'>No Exercise %</div></div>
<div style='" & card & "'><div style='font-size:26px;font-weight:bold'>" & FORMAT([Family_Heart_History_Percentage], "0.00%") & "</div><div style='font-size:12px'>Family heart history %</div></div>
</div>"
```

## Heart_Risk_Level (calculated column)

An exploratory index, not a medical score. It is a column on `DATA TEST` that adds up six yes/no flags for each respondent and turns the total into Low, Medium or High.

```dax
VAR SaltRisk =
    IF('DATA TEST'[AVG_Daily_Salt_intake] > 1.5, 1, 0)
VAR WaterRisk =
    IF(
        NOT ISBLANK('DATA TEST'[AVG_Daily_Water_intake])
            && 'DATA TEST'[AVG_Daily_Water_intake] < 2,
        1, 0
    )
VAR EnergyRisk =
    IF('DATA TEST'[Energy drinks per day ?] > 1, 1, 0)
VAR SleepRisk =
    IF('DATA TEST'[Sleep hours] < 6, 1, 0)
VAR ExerciseRisk =
    IF('DATA TEST'[Do you exercise ?] = "No", 1, 0)
VAR FamilyHistoryRisk =
    IF(
        'DATA TEST'[Family heart history ?] = "Yes"
        || 'DATA TEST'[Fammily blood pressure history ?] = "Yes",
        1,
        0
    )
VAR TotalRisk =
    SaltRisk + WaterRisk + EnergyRisk + SleepRisk +
    ExerciseRisk + FamilyHistoryRisk
RETURN
    SWITCH(
        TRUE(),
        TotalRisk <= 2, "Low",
        TotalRisk <= 4, "Medium",
        "High"
    )
```

Flags (1 point each):

| Flag | Gets a point when |
|---|---|
| Salt | the salt-intake value is above 1.5 (the answer bands are stored as 0.5, 3, 6 and 7, so every band except the lowest scores) |
| Water | water intake is answered and below 2 L (the 0.5-1 L and 1-2 L groups) |
| Energy drinks | more than 1 energy drink per day |
| Sleep | less than 6 hours of sleep |
| Exercise | the respondent does not exercise |
| Family history | a family history of heart disease or of high blood pressure is reported |

Levels: Low = 0-2 points, Medium = 3-4 points, High = 5-6 points.

Design decisions:
- There is no sugar flag. The sugar column was removed.
- The self-reported heart-problem answer is not part of the index, so the index does not use the outcome it is compared with.
- A blank water answer earns no risk point.
- An "I don't know" family-history answer earns no point.

## Other calculated columns

- `Age_Group`: under 18, 18-24, 25-34, 35-44, 45-47 (anything above 47 would be "Unknown").
- `Weight_Group` and `Weight_Order`: Under 60 kg, 60-74 kg, 75-89 kg, 90+ kg, with a sort order 1-4.
