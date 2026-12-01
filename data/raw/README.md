# University Examination Data Analysis Dataset

**Project:** University Examination Data Analysis — Results Validation, Evaluation Insights and Scheduling

All records are synthetic and generated for educational/project analysis. They do not represent real students or a real university.

## Dataset scale
- 5,000 students
- 10 programmes across 5 departments
- 3 study years
- 150 courses (5 courses for each programme/year cohort)
- 25,000 student-course enrolments and clean result records
- 12 examination venues
- 150 scheduled examination sessions

## Files
| File | Purpose |
|---|---|
| `students.csv` | Student, programme, department, year and cohort details |
| `courses.csv` | Course catalogue and credit values |
| `enrolments.csv` | Student-course registration relationships |
| `venues.csv` | Examination venue capacities and campuses |
| `examination_results_raw.csv` | Raw results with deliberately injected quality issues and duplicate rows |
| `examination_results_clean.csv` | Validated results; duplicates removed, verified synthetic values restored, unresolved missing marks retained as Pending |
| `exam_schedule_raw.csv` | Schedule with deliberately injected venue conflicts |
| `exam_schedule.csv` | Clean schedule |
| `results_validation_issues.csv` | Row-level log of result data-quality issues |
| `schedule_validation_issues.csv` | Log of deliberately injected scheduling issues |
| `data_dictionary.json` | Key field descriptions |

## Validation rules
- Valid marks are between 0 and 100 inclusive.
- Grade bands: A = 70–100; B = 60–69.9; C = 50–59.9; D = 40–49.9; F = below 40.
- Pass mark is 40.
- `AB` indicates an absent candidate in the generated baseline.
- `Pending` indicates a missing mark requiring confirmation from the authoritative source.
- A result should have a unique `Result_ID`.
- An exam venue must not be double-booked in the same date/time slot.
- Venue capacity must be at least the expected candidate count.

## Suggested analysis
1. **Results validation:** missing marks, duplicate IDs, out-of-range marks, grade/mark mismatches and status consistency.
2. **Evaluation insights:** average marks, pass rates, grade distributions by course/programme/department/year.
3. **Scheduling:** room capacity checks, venue double-bookings, exam counts by date/time, candidate load by venue/campus.
4. **Relational analysis:** join results to students using `Student_ID`, to courses using `Course_ID`, and schedules to venues using `Venue_ID`.

## Important
The missing marks in the clean dataset are deliberately left as `Pending`, rather than statistically imputed. A missing examination mark should be confirmed from the official record.
