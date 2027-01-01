# University Examination Data Analysis

A validation and reporting pipeline for examination data, modelled on my
3 years in a university Controller of Examinations office (Engineering, Law,
Arts, Science and Medicine faculties).

> **Data note:** all data is synthetic (AI-generated) and contains deliberately
> injected errors. Findings describe the pipeline, not a real student population.
> The evaluator and remuneration table is **simulated** by my own code.

## Dataset
5,000 students | 150 courses | 25,000 enrolments | 25,050 raw results |
12 venues | 150 exam sessions

## What I did
1. **Profiled** all files and checked keys and relationships.
2. **Validated results** with my own rules, before looking at the answer key:
   - duplicate records
   - missing marks (excluding legitimate absences)
   - marks outside 0-100
   - grades inconsistent with marks (A>=70, B>=60, C>=50, D>=40, F<40)
3. **Validated the schedule:** venue double-booking and capacity breaches.
4. **Scored my detection** against the supplied answer key.
5. **Built a clean dataset and arrear list.**
6. **Simulated evaluator workloads and remuneration.**

## Key results
| Check | Found |
|---|---|
| Duplicate records | 50 |
| Missing marks (pending) | 150 |
| Marks out of range | 100 |
| Grade inconsistencies | 100 |
| Detection vs answer key (results) | 400/400 caught, 0 false positives |
| Venue double-booking | 1 |
| Capacity breaches | 6 (1 in the key, 5 additional) |

## Findings
- 612 blank marks were legitimate absences (grade AB), not errors. Counting
  them would have produced 612 false positives.
- Five extra capacity breaches (EXM0046-0050: 198 candidates, venue seats 180)
  were not in the answer key.
- `Course_ID` is not unique in `courses.csv` (for example BB101 exists in both
  Business Management and Biological Science). A naive join inflated 24,138
  marked papers to 43,131. I fixed it by joining on the student's department,
  then reconciled totals and confirmed all results match a course in the
  student's programme.
- Result status agreed with marks on every valid row.
- 1,682 students have at least one arrear (Fail or Absent), 1,939 arrears in
  total. Pending results are excluded because they are undecided.
- Overall pass rate is 94.5%. Department rates range from 94.2% to 94.8%;
  this is a feature of the synthetic data, not a real difference.

## Decisions
- Missing marks are kept as **Pending**, not imputed.
- Out-of-range marks are set to Pending until verified at source, so the
  cleaned data has 250 Pending results (150 missing + 100 out of range).
- Grades are recomputed from marks where they disagree.

## Simulated evaluator table
Evaluators, workloads and the rate of EUR 3 per paper are invented. It shows
how I would track paper counts, remuneration and load balance across
58 evaluators: 8 flagged over-assigned, 3 under-assigned. Total 24,138 papers,
EUR 72,414 simulated remuneration.

## Limitations
- Synthetic data, so no real-world conclusions.
- Student-level clashes (same cohort, two exams at once) not yet checked.

## Repository
- `notebooks/` profiling and validation
- `outputs/` cleaned data, arrear list, summaries, chart
- `data/raw/` original synthetic files

**Tools:** Python (pandas, matplotlib), Jupyter, Git

