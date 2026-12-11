# Sensitivity Analysis

This directory contains Python implementations of the sensitivity analyses conducted for the Operations Research I project.

The analyses examine how changes in selected model parameters affect the optimization results.

## Included Analyses

### 1. Company Model: Cost and Income Sensitivity

**File:** `company-cost-and-income-sensitivity.py`

This analysis investigates the impact of changes in applicants' expected monthly income (`n_i`) and fixed costs (`C_i`) on the company's optimal profit.

### 2. Applicants' Model: Requested Compensation Sensitivity

**File:** `applicants-compensation-sensitivity.py`

This analysis examines how changes in applicants' requested compensation from the main company (`X`) and the competitor (`Y`) affect the optimal objective value of the applicants' model.

Both implementations use the PuLP optimization library and NumPy for parameter variation, with Matplotlib for plotting the results.
