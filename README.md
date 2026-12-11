# Flexible Work Arrangements and Employee Compensation Optimization

A group project completed as part of the **Operations Research I** course at **Sharif University of Technology** (Spring 2024), focusing on mathematical optimization of employee recruitment, compensation, and flexible work arrangements.

The project develops two sequential single-level optimization models representing the decision-making processes of a company and its potential applicants.

## Project Overview

### 1. Company Optimization Model

The first model represents the decision-making process of the main company. Its objective is to maximize expected profit by determining which flexible work arrangements to offer, which applicants to recruit, and what compensation to provide.

The model considers:

- Ten candidate work arrangements with different quality levels and fixed implementation costs.
- Four Work-Life Balance (WLB) components and their associated variable costs.
- Expected monthly revenue and fixed costs associated with applicants.
- Applicants' requested compensation.
- Employment allocation and recruitment decisions.
- A minimum workforce requirement equivalent to five full-time employees.

The original mathematical formulation contains products of decision variables and therefore has a nonlinear mixed-integer structure.

### 2. Applicant Optimization Model

The second model represents the decision-making process of potential applicants, using the optimal compensation levels and work-arrangement decisions obtained from the company model as input parameters.

Its objective is to minimize the total difference between applicants' requested compensation and the compensation adjusted by the perceived quality of the selected work arrangements.

The model considers employment allocation across the main company's and its competitor's work arrangements, subject to each applicant's desired full-time employment ratio.

With the company's decisions fixed as input parameters, the applicant model is formulated as a Linear Programming (LP) problem.

## Sensitivity Analysis and Model Extensions

The project includes several computational analyses and extensions:

- Sensitivity analysis of the quality levels of the main company's third through sixth work arrangements.
- Analysis of changes in expected monthly revenue, applicants' fixed costs, and requested compensation.
- Evaluation of the impact of introducing a new work arrangement by the competing company.
- Additional analyses of employment ratios and fixed work-arrangement costs.
- Extension of the models to account for employee training costs.

## Computational Tools

| Tool | Application |
|---|---|
| GAMS | Mathematical optimization and sensitivity analysis |
| Python | Model implementation and computational analysis |

## Repository Structure

```text
operations-research-1-project/
│
├── README.md
│
├── problem-description/
│
├── mathematical-model/
│   ├── company-model/
│   └── applicants-model/
│
├── implementation/
│   ├── GAMS/
│   │   ├── company-model/
│   │   ├── applicants-model/
│   │   └── sensitivity-analysis/
│   │
│   └── Python/
│       ├── company-model/
│       ├── applicants-model/
│       └── sensitivity-analysis/
│
└── reports/
    └── OR1-project-report.pdf
```

## Team Contributions

This project was originally completed as a four-member group assignment.

My contributions, carried out collaboratively with another team member, covered the following project requirements:

- **Mathematical Modeling:** Formulation of the company and applicant optimization models.
- **Software Implementation:** Computational implementation of the optimization models using GAMS and Python.
- **Work Arrangement Quality Sensitivity:** Analysis of changes in the quality levels of selected work arrangements.
- **Parameter Sensitivity:** Analysis of the effects of changes in expected monthly revenue, applicants' fixed costs, and requested compensation.
- **New Competitor Arrangement:** Evaluation of the impact of introducing a new work arrangement by the competing company.

The repository documents the broader group project, while the contribution statement identifies the parts in which I participated.
