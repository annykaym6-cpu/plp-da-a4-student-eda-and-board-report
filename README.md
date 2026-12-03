# Student Performance EDA and Duka Board Visual Report

**Author:** Anne Mugunye · PLP Data Analytics 1 Million Devs Cohort

## Summary

1. **County education office.** `student_eda.ipynb` explores 1,200 students in five EDA steps (Structure, Univariate, Bivariate, Multivariate, Hypotheses) to show which learners are At Risk and what is associated with better scores.
2. **Duka Electronics board.** `board_report.ipynb` turns 1,000 sales orders into a one-page visual report for non-technical board members, with a storyboard, designed charts and a before-and-after chart makeover. `dashboard.md` links the Looker Studio dashboard.

## How to run

```
pip install -r requirements.txt
python generate_data.py
```

This creates `student_performance.csv` (seed 55) and `duka_sales.csv` (seed 2026), which are not committed. Then open `student_eda.ipynb` and `board_report.ipynb` in Jupyter and choose **Restart and run all**. The charts are saved in `figures/` and `reports/`.

## Five key EDA insights

1. **Study hours matter most:** r = 0.70 with average score; each extra weekly hour is associated with about 2.1 more marks (R² = 0.50).
2. **Risk is concentrated:** 99 learners (8.25%) are At Risk, including 21.2% of the lowest study-hours quartile against 0.3% of the highest.
3. **Attendance matters too:** 23.9% of learners attending under 70% of days are At Risk, against 2.6% above 85%.
4. **Private schools score 5.5 marks higher** (76.0 against 70.5). The gap persists in every attendance band and study quartile, so attendance and study time do not explain it; 10.9% of public-school learners are At Risk against 1.5% in private schools.
5. **Gender and county make little difference:** 72.1 against 71.9 by gender; At Risk shares run from 6.4% (Nakuru) to 9.2% (Nairobi). These are associations, not proof of cause.

## Board report

![Duka board report](reports/duka_board_report.png)

## Board Summary

Duka Electronics earned KES 71.8 million in the first half of 2026. Nairobi is our strongest branch, bringing in 36% of revenue, and Laptops alone make up 58%. Together, Laptops and Tablets account for 85% of everything we sell. The worrying news is in the second quarter. Mombasa and Nakuru each earned about a quarter less than in the first quarter, while Eldoret grew by half. Monthly revenue peaked in April at KES 13.5 million and then slipped, so we should find out why before planning the second half. These figures cover orders up to 29 June, so June is almost complete. Online orders are worth about KES 71,000 each, the same as in-store orders, so growing online sales will not shrink our average sale. We recommend three actions: build a recovery plan for Mombasa and Nakuru, keep Laptops and Tablets well stocked, and copy what is working in Eldoret.

## Files

- `student_eda.ipynb`, `board_report.ipynb`: the two analyses, with outputs.
- `generate_data.py`: both generators, unchanged.
- `figures/`: EDA charts, `before.png` and `after.png`.
- `reports/duka_board_report.png`: the one-page board report.
- `dashboard.md`: Looker Studio link and screenshots.
- `requirements.txt`: pandas, numpy, matplotlib, seaborn.
