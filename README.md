# Predicting US Work Visa Decisions

I used 25,480 past applications to predict whether a US work visa is certified or denied, and to see what the certified ones have in common.

This is a shorter version of a course project from my Post Graduate Program in Artificial Intelligence and Machine Learning.

## What I found

- **The model was right in 74% of cases:** always guessing "certified" would be right in 67%.
- **Denied cases are hard to find:** it found 83% of the certified cases, but only 55% of the denied ones.
- **Education matters:** 87% of applicants with a doctorate were certified, against 34% with only high school.
- **Job experience matters:** 74% were certified with experience, against 56% without.

![Share of certified applications by education](education.png)

## What I recommend

1. Use the model to sort applications, not to decide them.
2. Check education and job experience early.

**Limit:** the patterns come from past decisions. They do not show that a decision was fair or correct.

## Files

| File | What is inside |
|---|---|
| `visa_prediction.ipynb` | The full analysis, with code and results |
| `education.png` | The chart shown above |

The data belongs to the course, so it is not included here.

## Made with

Python, pandas, scikit-learn, XGBoost, imbalanced-learn and Matplotlib
