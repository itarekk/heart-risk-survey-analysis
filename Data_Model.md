# Data model

Star schema: one fact table and four dimension tables.

```mermaid
erDiagram
    Dim_Gender {
        int ID
        string Gender
    }
    Dim_Job {
        int ID
        string Job
    }
    Dim_Smoking {
        int ID
        string Smoking_type
    }
    Dim_Steps {
        int ID
        string Daily_Steps
    }
    DATA_TEST {
        int ID
        string Age
        string Gender
        string Weightkg
        string Heightcm
        string Job
        string Daily_Steps
        string Which_type_of_smoking_is_less_harmful_
        string Do_you_exercise_
        string Energy_drinks_per_day_
        string Sleep_hours
        string Regular_dental_checkups_
        string regular_blood_pressure_check_
        string Family_heart_history_
        string Fammily_blood_pressure_history_
        string Family_diabetes_history_
        string Family_thyroid_history_
        string Heart_problems_
        string AVG_Daily_Salt_intake
        string AVG_Daily_Water_intake
        string Heart_Risk_Level
        string Age_Group
        string Weight_Group
        string Exercise_Flag
        string Sleep_Group
        string Energy_Group
        string AVG_water_intake
        string Weight_Order
    }
    DATA_TEST }o--|| Dim_Gender: "ID = ID"
    DATA_TEST }o--|| Dim_Job: "ID = ID"
    DATA_TEST }o--|| Dim_Steps: "ID = ID"
    DATA_TEST }o--|| Dim_Smoking: "ID = ID"
```

## Relationships

| From | To | Cardinality | Active |
|---|---|---|---|
| DATA TEST[ID] | Dim_Gender[ID] | M:1 | yes |
| DATA TEST[ID] | Dim_Job[ID] | M:1 | yes |
| DATA TEST[ID] | Dim_Steps[ID] | M:1 | yes |
| DATA TEST[ID] | Dim_Smoking[ID] | M:1 | yes |

## Tables

- **DATA TEST**: Age, Gender, Weight(kg), Height(cm), Job, Daily Steps, Which type of smoking is less harmful ?, Do you exercise ?, Energy drinks per day ?, Sleep hours, Regular dental checkups ?, regular blood pressure check ?, Family heart history ?, Fammily blood pressure history ?, Family diabetes history ?, Family thyroid history ?, Heart problems ?, AVG_Daily_Salt_intake, AVG_Daily_Water_intake, Heart_Risk_Level, Age_Group, Weight_Group, ID, Exercise_Flag, Sleep_Group, Energy_Group, AVG_water_intake, Weight_Order
- **Dim_Gender**: ID, Gender
- **Dim_Job**: ID, Job
- **Dim_Smoking**: ID, Which type of smoking is less harmful ?
- **Dim_Steps**: ID, Daily Steps
