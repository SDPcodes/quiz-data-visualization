# CS5805 Information Visualization – Class Project (Group G)

Source code for our report **"Class Project Report – Analysis of Online Quiz
Attempt Data"**.

| Name | Index number |
|---|---|
| Prematunga S.D. | 268382R |
| Wijerathna G.G.K.K. | 268427L |
| Mathanraj M. | 268372L |
| Senanayaka S.M.R.M. | 268400A |
| Rizwan M.F. | 258419F |

The code cleans the attempt records of three quizzes (32,596 attempts by
6,656 students) and draws the charts used to check the ten hypotheses in the
report: five given hypotheses (Task 1, H1–H5) and five of our own (Task 2,
H6–H10).

## Contents

```
CS5805_Group_G_Source_Code/
├── README.md            this file
├── requirements.txt     Python packages needed
├── run_all.py           runs everything: cleaning -> charts -> numbers
├── dataset/             the three quiz files we were given (not changed)
│   ├── quiz1/quiz1_marks.csv
│   ├── quiz2/quiz2_marks.csv
│   └── quiz3/quiz3_marks.csv
├── src/
│   ├── config.py        file paths, cleaning rules and chart colours
│   ├── data_prep.py     loads and cleans the data, adds attempt numbers and student tiers
│   ├── stats_utils.py   confidence intervals and simple statistical tests
│   ├── style.py         common chart style (fonts, grid, log scale for time)
│   ├── eda.py           dataset overview chart (Figure 1) and summary tables
│   ├── task1.py         charts and numbers for H1–H5 (Figures 2–6)
│   └── task2.py         charts and numbers for H6–H10 (Figures 7–11)
├── tests/
│   └── test_data_prep.py   checks for the cleaning code
└── outputs/             results from our run (made by run_all.py)
    ├── figures/         the 11 charts in the report (PDF and PNG)
    ├── tables/          cleaning log and dataset summary
    └── results.json     every number quoted in the report
```

## How to run

Needs Python 3.9 or newer.

```bash
pip install -r requirements.txt
python run_all.py          # takes about 10 seconds
python -m pytest -q        # optional: run the checks
```

The `outputs/` folder already has the charts and numbers from our run, so
they can be checked without running anything. Running `run_all.py` creates
them again (same results every time) and also saves the cleaned data as
`outputs/cleaned_attempts.csv` and `outputs/students.csv`.

Each part can also be run on its own, for example `python -m src.task1`.

## Data cleaning (src/data_prep.py)

1. Join the three files and add a quiz number.
2. Remove the 189 "In progress" attempts, because they have no marks.
3. Change "Time taken" text (for example "7 mins 25 secs" or "1 day 1 hour")
   into minutes.
4. Treat "-" in a question column as a blank answer (0 marks) and keep a flag
   for it. The total grade always equals the sum of the question marks.
5. Order each student's attempts by start time and add the attempt number,
   previous grade and waiting time since the last attempt.
6. Mark attempts longer than 60 minutes as "left open". They are used for
   mark analyses but not for time analyses.
7. Put each student in a tier using the average of their first-attempt grades:
   Low below 4, Medium 4 to below 6, High 6 or more.

## Figures and hypotheses

| Figure (in outputs/figures) | Script | Hypothesis | Decision |
|---|---|---|---|
| fig01_dataset_overview | eda.py | Dataset overview | – |
| fig02_h1_time_vs_score | task1.py | H1: Students who take longer score higher | Partly accepted |
| fig03_h2_question_difficulty | task1.py | H2: Some questions are consistently harder | Accepted |
| fig04_h3_progress_by_tier | task1.py | H3: High performers improve steadily, low performers are erratic | Rejected |
| fig05_h4_difficulty_speed | task1.py | H4: Hard questions take longer, strong students answer faster | Rejected |
| fig06_h5_optimal_time | task1.py | H5: There is an optimal time range | Partly accepted |
| fig07_h6_pass_mark | task2.py | H6: Students re-attempt to pass, not to get full marks | Accepted |
| fig08_h7_retake_delay | task2.py | H7: Instant re-attempts reuse the feedback | Accepted |
| fig09_h8_carry_over | task2.py | H8: Students who do well in Quiz 1 also do well later | Partly accepted |
| fig10_h9_cohort_trend | task2.py | H9: Later groups of students score higher | Partly accepted |
| fig11_h10_blank_answers | task2.py | H10: Leaving a question blank is a sign of low effort | Accepted |

## Notes

- The bootstrap uses a fixed random seed (`RANDOM_SEED` in `src/config.py`),
  so every run gives the same numbers.
- The original CSV files are never changed; everything the code makes goes
  into `outputs/`.
