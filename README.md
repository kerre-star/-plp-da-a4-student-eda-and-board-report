# Student Performance EDA and Duka Board Visual Report

**Analyst:** Timothy Kerre | **Cohort:** 1milliondevs 2026 | **Assignment:** PLP Data Analytics A4

This repository holds two engagements: an exploratory analysis of student performance for a county education office, and a one-page visual report and live dashboard for the Duka Electronics board.

## Summary of the two engagements

**Engagement 1: County education office.** The County Director of Education is preparing a budget for a learner-support programme and needs to know which learners are most at risk and what is associated with better results. `student_eda.ipynb` explores 1,200 students in five steps (Structure, Univariate, Bivariate, Multivariate and Hypotheses), creates `average_score` and `performance_band`, tests whether the school-type gap holds across attendance and study-hour groups, fits a trend line of score against study hours, and ends with Findings, Recommendations and Limitations.

**Engagement 2: Duka Electronics board.** The board reads on phones and has limited time, so `board_report.ipynb` plans the story first (audience, decision, Big Idea and the Situation, Complication, Resolution narrative), shows a before-and-after chart makeover, and builds a single-page report with five charts, each with a calculated insight title, labelled units and a source line. A live Looker Studio dashboard is described in `dashboard.md`.

## Five key EDA insights

1. **Study hours are the factor most closely linked to results.** The correlation with average score is 0.70, and the trend line shows **+2.1 points per extra study hour** (R² = 0.50). The link stays at +2.16 points after allowing for attendance and school type.
2. **Attendance matters too, independently of study time.** Students with attendance below 70% are At Risk **24.2%** of the time, against 7.0% at 70-85% and 2.6% above 85%.
3. **A school-type gap of 5.5 points persists in every segment.** Private students average 76.0 against 70.5 for public students, and the gap holds in all 3 attendance bands (5.0 to 6.2 points) and all 4 study-hour quartiles (3.6 to 7.8 points). Public-school students are **94 of the 99** At Risk learners.
4. **At Risk learners are concentrated in an identifiable group.** **86 of the 99 (87%)** study 2.9 hours or less or attend below 70% of the time. That group is 39% of students, and students in both groups are At Risk **60%** of the time.
5. **County and gender do not explain risk.** Nairobi has the highest At Risk share (9.2%), but the range across counties (6.4% to 9.2%) is within chance, and male and female average scores differ by only 0.19 points.

These are associations in a single snapshot, not causal effects (see the Limitations section of the notebook).

## Duka Electronics one-page board report

![Duka Electronics board report](reports/duka_board_report.png)

## Board Summary

Duka Electronics earned KES 71.8 million from 1,000 orders in the first half of 2026. Nairobi is our strongest branch, bringing in 36% of sales, almost twice Mombasa's share. It also handles the most orders, 376 of the 1,000. Laptops are our biggest product: they make up 58% of revenue on their own. The picture is not all positive. Sales peaked in April at KES 13.5 million, and June was 19% below that peak. We recommend three priorities for the second half. First, sell more premium products online in Nairobi and Mombasa, where tablets and laptops already bring in KES 10.2 million, almost half of all online sales. Online customers spend as much per order as shoppers in our stores. Second, keep laptops and tablets well stocked, because together they earn 85% of revenue. Third, find out why sales fell after April, before the second-half budget and targets are fixed.

## Dashboard

See [dashboard.md](dashboard.md) for the public Looker Studio link and screenshots.

## How to run

The raw CSV files are **not** committed. They are recreated from `generate_data.py`, which contains both dataset generators exactly as provided (student performance with seed 55, Duka Electronics with seed 2026).

```bash
git clone https://github.com/kerre-star/plp-da-a4-student-eda-and-board-report.git
cd plp-da-a4-student-eda-and-board-report
pip install -r requirements.txt

python generate_data.py     # writes student_performance.csv and duka_sales.csv
jupyter notebook            # then open and run each notebook with Run All
```

| Notebook | Open in Colab | Writes |
|---|---|---|
| `student_eda.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kerre-star/plp-da-a4-student-eda-and-board-report/blob/main/student_eda.ipynb) | 5 charts in `figures/` |
| `board_report.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kerre-star/plp-da-a4-student-eda-and-board-report/blob/main/board_report.ipynb) | `figures/before.png`, `figures/after.png`, `reports/duka_board_report.png` |

Each notebook's first code cell clones this repository when opened in Colab and runs `generate_data.py` if the data is missing, so **Runtime > Run all** works from a fresh session.

## Repository contents

| Path | Purpose |
|---|---|
| `generate_data.py` | Both dataset generators, unchanged |
| `student_eda.ipynb` | Engagement 1: five EDA steps, Findings, Recommendations, Limitations |
| `board_report.ipynb` | Engagement 2: storyboard, chart makeover, one-page report, Board Summary |
| `figures/` | EDA charts, plus `before.png` and `after.png` from the chart makeover |
| `reports/duka_board_report.png` | The one-page board report |
| `dashboard.md` | Looker Studio link, screenshots and build notes |
| `requirements.txt` | pandas, numpy, matplotlib, seaborn |
