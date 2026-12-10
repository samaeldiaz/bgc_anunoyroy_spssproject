# EduShield: Early Warning System for Identifying Academically At-Risk Students

## Project Overview

**EduShield** combines student demographics, semester-wise attendance records, and LMS engagement logs to predict which students are likely to drop out or fail before final exams. Built as an end-to-end **IBM SPSS Modeler** workflow following the **CRISP-DM** methodology, it cleans raw academic records, engineers performance metrics, trains a decision-tree classifier (C5.0 / CHAID), and outputs a confidence-ranked intervention list for faculty mentors.

## Business Problem & Objective

Educational institutions often identify struggling students only after final examination results are released—when it is too late for effective intervention. **EduShield** shifts this from reactive to proactive by:

1. Integrating fragmented institutional datasets into a single student-level master table.
2. Training a predictive classification model on **550 historical students** with known outcomes.
3. Scoring **50 active (current) students** to generate a prioritized Excel outreach list of high-risk students.

## Repository Structure

```text
bgc_anunoyroy_spssproject/
├── data/
│   ├── students.xlsx                              # Student demographics & target label (610 rows)
│   ├── sem1_scores.csv                            # Semester 1 attendance, marks & assignments (600 rows)
│   ├── sem2_scores.csv                            # Semester 2 scores with mismatched column name (600 rows)
│   └── lms_activities.txt                         # Tab-delimited transactional LMS logs (1,294 rows)
├── stream/
│   └── EduShield_Stream.str                       # Complete IBM SPSS Modeler stream file
├── output/
│   └── EduShield_At_Risk_Intervention_List.xlsx   # Final confidence-ranked faculty intervention list
├── docs/
│   ├── EduShield_Problem_Statement.pdf            # Formal 1-page Problem Statement
│   └── EduShield_Step_by_Step_Documentation.pdf   # 13-step node-by-node guide with screenshots
└── README.md
```

## Datasets & Built-In Data Quality Challenges

The pipeline ingests **4 raw files across 3 formats** (`.xlsx`, `.csv`, `.txt`), intentionally designed to reflect real-world data preparation challenges:

| File | Rows | Unit of Analysis | Real-World Flaws Handled in Stream |
| :--- | :--- | :--- | :--- |
| `students.xlsx` (`Students`) | 610 | 1 row per student (post-cleaning) | 10 duplicate rows (600 unique), 12 invalid ages (`-1`), 6 mixed-case `gender` spellings, numeric `department_code` (`1–4`), constant `campus` column, 550 `Historical` vs. 50 `Current` students. |
| `sem1_scores.csv` | 600 | 1 row per student (Sem 1) | Stores `attendance_pct`, `internal_marks`, and `assignments_submitted`. |
| `sem2_scores.csv` | 600 | 1 row per student (Sem 2) | Uses `attend_pct` instead of `attendance_pct` (standardized via **Filter** before **Append**). |
| `lms_activities.txt` | 1,294 | Transactional (1 row per activity) | Tab-delimited logs (`Quiz`, `Video_Lecture`, `Discussion_Forum`, `Practice_Lab`) covering only 510 students (90 students have 0 logs). |

## SPSS Modeler Stream Architecture (CRISP-DM)

### Stage 1: Ingestion, Auditing & Unit of Analysis
* **Branch A (Demographics):** `Excel` → `Data Audit` → `Distinct` (removes 10 duplicates) → `Reclassify` (standardizes 6 `gender` spellings to `Male`/`Female`) → `Type` (sets `department_code` to **Nominal**, defines `age = -1` as **Blank**, sets `student_id`, `campus`, `batch_type` to **None**).
* **Branch B (Semester Scores):** `2× Var. File` → `Filter` (renames `attend_pct` → `attendance_pct`) → `Append` (stacks 1,200 rows) → `Aggregate` (calculates mean attendance, internal marks, and assignments per `student_id`).
* **Branch C (LMS Logs):** `Var. File` (Tab-delimited) → `SetToFlag` (pivots `activity_type` into 4 `T`/`F` columns with **Aggregate keys** = `student_id`).

### Stage 2: Integration & Null Handling
* **Merge Node:** Joins all 3 branches on `student_id` using a **Partial Outer Join** (keeping Branch A) so the 90 students with zero LMS activity are retained rather than dropped.
* **Filler Node:** Replaces `$null$` values in the 4 LMS flag columns with `'F'` for inactive students.

### Stage 3: Feature Engineering (CLEM) & Exploration
Three chained **Derive** nodes create domain-specific features:

1. **`Engagement_Score` (Formula, 0–4):**
   ```clem
   (if activity_type_Quiz = 'T' then 1 else 0 endif) + (if activity_type_Video_Lecture = 'T' then 1 else 0 endif) + (if activity_type_Discussion_Forum = 'T' then 1 else 0 endif) + (if activity_type_Practice_Lab = 'T' then 1 else 0 endif)
   ```
2. **`Academic_Index` (Formula):**
   ```clem
   (attendance_pct_Mean * 0.4) + (internal_marks_Mean * 0.6)
   ```
3. **`Risk_Flag` (Flag):** `attendance_pct_Mean < 70 or internal_marks_Mean < 55`
4. **Graphs:** `Distribution` (`at_risk`) and `Histogram` (`Academic_Index` overlaid by `at_risk`).

### Stage 4: Modeling, Evaluation & Deployment
* **Training Branch:** `Select` (`batch_type = 'Historical'`, 550 rows) → `Type` (`at_risk` = **Target**) → `C5.0` / `CHAID` → **Yellow Model Nugget** → `Analysis` (with **Coincidence Matrices**, achieving ~88–92% accuracy).
* **Scoring & Export Branch:** `Select` (`batch_type = 'Current'`, 50 rows) → **Yellow Model Nugget** → `Select` (`'$C-at_risk' = "Yes"` or `'$R-at_risk' = "Yes"`) → `Sort` (by confidence descending) → `Filter` (clean mentor columns) → `Type` (`Read Values` for export instantiation) → **Excel Export** (`EduShield_At_Risk_Intervention_List.xlsx`).

## Documentation

* **Problem Statement:** `docs/EduShield_Problem_Statement.pdf` — Outlines the higher-education retention challenge, data gaps, and predictive solution.
* **Step-by-Step Implementation Guide:** `docs/EduShield_Step_by_Step_Documentation.pdf` — Complete 13-step walkthrough with node configurations, screenshots, and outputs.
* **Partner & Viva Guide:** `docs/EduShield_Stream_Documentation_Guide.docx` — Quick reference for stream logic and key technical decisions.

## How to Run This Project

1. Clone this repository:
   ```bash
   git clone https://github.com/samaeldiaz/bgc_anunoyroy_spssproject.git
   ```
2. Open **IBM SPSS Modeler** and load `stream/EduShield_Stream.str`.
3. Update the file paths in the 4 **Source Nodes** (`students.xlsx`, `sem1_scores.csv`, `sem2_scores.csv`, `lms_activities.txt`) to point to your local `data/` folder.
4. Click **Run** on the **Analysis** node to view model accuracy and the coincidence matrix.
5. Click **Run** on the **Excel Export** node to generate `EduShield_At_Risk_Intervention_List.xlsx`.

## Key Outcomes

* **Automated Data Hygiene:** Eliminated duplicates, standardized text anomalies, handled missing placeholders without data loss, and unified 3 different units of analysis.
* **Actionable Deployment:** Delivered a prioritized, confidence-ranked Excel intervention list enabling faculty mentors to proactively support at-risk students before final exams.

## Author

* **Anunoy Roy** — BBA General, Bhawanipur Global Campus
* **Repository:** [github.com/samaeldiaz/bgc_anunoyroy_spssproject](https://github.com/samaeldiaz/bgc_anunoyroy_spssproject)
