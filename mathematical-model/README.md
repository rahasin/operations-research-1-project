# Mathematical Modeling

This directory documents the two single-level optimization models developed for the Operations Research I project.

The models represent the decision-making processes of a company and its potential applicants. They are solved sequentially: the optimal decisions obtained from the company model are used as input parameters in the applicant model.

The mathematical formulations documented here are reconstructed from the available GAMS implementations and the final project report, since the original Phase 1 modeling report is not available.

## 1. Company Optimization Model

The first model represents the company's decision-making process.

The objective is to maximize the company's expected profit by determining:

- Which work arrangements should be offered.
- Which applicants should be employed under each arrangement.
- What compensation should be offered to selected applicants.

The model considers applicant-related expected income and fixed costs, work-arrangement costs, and a minimum compensation requirement.

The model is formulated as a Mixed-Integer Programming (MIP) problem, using binary decision variables for work-arrangement selection and applicant assignment.

Detailed documentation is provided in [`company-model/`](company-model/).

## 2. Applicant Optimization Model

The second model represents the applicants' decision-making process.

Using the company's selected work arrangements and compensation levels as input parameters, the model determines how each applicant allocates their desired employment ratio between the company's arrangements and those offered by its competitor.

The objective is to minimize the total weighted gap between applicants' requested compensation and the perceived benefits of their selected work arrangements.

The model is formulated as a Linear Programming (LP) problem, using nonnegative continuous decision variables to represent employment allocation ratios.

Detailed documentation is provided in [`applicants-model/`](applicants-model/).

## 3. Sequential Solution Approach

The two models are solved in the following order:

1. Solve the company optimization model to determine the selected work arrangements, applicant assignments, and compensation levels.
2. Transfer the relevant optimal decisions from the company model to the applicant model as input parameters.
3. Solve the applicant optimization model to determine the employment allocation between the two companies.

Although the project describes the decision-making process as hierarchical, the two models are implemented and solved separately as sequential single-level optimization problems.

## 4. Model Documentation

- [`company-model/`](company-model/) – Mathematical formulation of the company's profit maximization problem.
- [`applicants-model/`](applicants-model/) – Mathematical formulation of the applicants' employment allocation problem.
