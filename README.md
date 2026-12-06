# A/B Test Results Analysis

## Project Overview

This project investigates whether a redesigned webpage leads to a higher user conversion rate than the existing webpage. An A/B test is used to compare the control group (old page) with the treatment group (new page).

The analysis was completed as part of a data analysis project and is preserved in the HTML notebook included in this repository.

## Business Question

**Does the new webpage increase the proportion of users who make a purchase compared with the old webpage?**

In the dataset:
- `control` represents users assigned to the old page.
- `treatment` represents users assigned to the new page.
- `converted = 1` means the user converted (made a purchase).
- `converted = 0` means the user did not convert.

## Analysis Workflow

1. **Data exploration:** inspected the dataset structure, columns, and summary statistics.
2. **Data cleaning:** identified records where the assigned experiment group did not match the landing page and removed those inconsistent records.
3. **Duplicate check:** checked repeated user IDs before deciding how to handle them.
4. **Exploratory analysis:** calculated and compared conversion rates for the control and treatment groups.
5. **Hypothesis testing:** used a two-proportion z-test to evaluate the difference in conversion rates.
6. **Logistic regression:** fitted a logistic regression model to examine whether the page assignment was associated with conversion.

## Key Results

The HTML analysis reports the following counts after the group/page consistency checks:

| Metric | Control (old page) | Treatment (new page) |
|---|---:|---:|
| Users | 145,274 | 145,311 |
| Conversions | 17,489 | 17,264 |
| Conversion rate | 12.04% | 11.88% |

The treatment group's observed conversion rate was approximately **0.16 percentage points lower** than the control group's rate.

The logistic regression output reports a p-value of approximately **0.190** for the page-assignment variable. At the 5% significance level, this result is not statistically significant.

### Conclusion

The analysis does not provide sufficient statistical evidence that the new webpage improves the conversion rate. In this sample, the old page had a slightly higher observed conversion rate, but the difference was not statistically significant in the logistic regression model.

## Tools and Libraries

- Python
- pandas
- NumPy
- Matplotlib
- statsmodels
- Jupyter Notebook

## Repository Contents

- `Analyze_ab_test_results_notebook (2).html` — rendered HTML version of the original analysis.

**Note:** The original editable Jupyter Notebook (`.ipynb`) and the raw dataset are not currently included in this repository. The HTML report is retained as the available project record; the missing source files should only be added if they can be recovered and verified.

## How to View the Analysis

Open [the HTML notebook](./Analyze_ab_test_results_notebook%20(2).html) to review the original code cells, outputs, visualizations, and written interpretations.
