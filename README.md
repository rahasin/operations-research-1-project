# Flexible Work Arrangements and Employee Compensation Optimization

A group project completed as part of the **Operations Research I** course at **Sharif University of Technology** (Spring 2024), focusing on mathematical optimization of employee recruitment, compensation, and flexible work arrangements.

The project develops two sequential single-level optimization models to represent the decision-making objectives of a company and its potential applicants.

## Project Overview

### 1. Company Optimization Model

The first model represents the company's decision-making process. The objective is to maximize the company's expected profit by determining competitive compensation levels and selecting flexible work arrangements to offer to potential employees.

The model considers:

- Ten candidate work arrangements with different quality levels.
- Fixed and variable costs associated with work arrangements.
- Expected monthly revenue and fixed costs associated with applicants.
- Applicants' requested compensation.
- Minimum full-time employment requirements.

### 2. Applicant Optimization Model

The second model represents the applicants' decision-making process, using the optimal decisions obtained from the company model as input parameters.

The objective is to minimize the gap between applicants' requested compensation and the perceived benefits of their selected work arrangements.

The model considers employment allocation across the company's and its competitor's work arrangements, subject to each applicant's desired full-time employment ratio.

## Sensitivity Analysis and Extensions

The project includes several computational analyses and model extensions:

- Sensitivity analysis of the quality levels of selected work arrangements.
- Analysis of changes in expected monthly revenue, fixed costs, and applicants' requested compensation.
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

This was a collaborative project completed jointly by two team members.

My contributions, carried out in collaboration with my teammate, covered the following parts of the project:

- Mathematical formulation of the company and applicant optimization models.
- Computational implementation of the models using GAMS and Python.
- Sensitivity analysis of work-arrangement quality levels.
- Analysis of the effects of changes in expected revenue, fixed costs, and applicants' requested compensation.
- Evaluation of the impact of introducing a new work arrangement by the competing company.

The project work and results presented in this repository reflect the collaborative efforts of both team members.
