# Data cleaning

How the survey data was prepared before it entered the model. No respondent-level data is published in this repo.

## Row counts

| Stage | Rows |
|---|---|
| Responses received | 729 |
| Invalid entries removed | 36 |
| Responses analysed | 693 |

The 36 rows were removed before the file was loaded into Power Query. The Power Query steps below do not remove any rows (the two filter steps keep every row), and the model holds 693 rows with IDs 1 to 693.

Reason for removal: invalid entries (errors in age and weight). The count per reason is not recorded.

## Power Query steps (table `DATA TEST`)

1. Load the cleaned worksheet table and set data types (whole numbers for age and height, decimal for weight, text for the rest).
2. Standardise gender values (Arabic answers replaced with Male and Female).
3. Rename the question columns to short English names.
4. Job column: trim spaces, remove non-printing characters, and fix spelling and case variants (for example doctor and Doctor, Dentist student and Dental student, Data analyst and Data Analyst, student business and Business student, Physical Therapy student).
5. Exercise column: trim, clean, fix swimming and Tennise spellings, change to upper case, then merge BASKET BALL into BASKETBALL, VOLLEY BALL into VOLLEYBALL and BICYCLE into CYCLING.
6. Blank out non-answers: "I didn't know it was important" in daily steps and "I don't follow" in water intake. Daily steps blanks are later labelled Unknown.
7. Turn the answer bands for salt and water into one number per band (the middle of the band), then recode the salt and sugar values. The model ends with water values 0.75, 1.5, 2.5 and 3 (blank stays blank) and salt values 0.5, 3, 6 and 7.
8. Remove the original salt, water and sugar band columns and the sugar column. There is no sugar flag in the risk index.
9. Add an ID column (an index from 1 to 693).
10. Add `Exercise_Flag` (NO or YES), `Sleep_Group` (less than 6, 6 to 8, more than 8 hours), `Energy_Group` (none, 1 to 2, 3 or more per day) and `AVG_water_intake` (0.5-1 L, 1-2 L, 2-3 L, 3+ L, Unknown).
11. The four dimension tables (Dim_Gender, Dim_Job, Dim_Steps, Dim_Smoking) are made from `DATA TEST` by keeping the ID column and one answer column.

Notes:
- Water: blank answers are kept as Unknown (158 respondents) and are not counted as low water intake.
- The Power Query steps are described in plain language. The M code itself is not published in this repo.

## Decision on one respondent with 2 hours of sleep

One respondent reported 2 hours of sleep. This row was first removed as missing data. It was then kept after checking that the respondent's other answers were consistent (for example very high energy-drink use).

The overall self-reported heart-problem rate is 7.80% without this respondent and 7.94% with them.
