# Problem Description

## 1. Project Background

This project addresses employee recruitment and compensation decisions in an environment where flexible work arrangements have become increasingly important.

Companies need to offer competitive salaries and attractive work arrangements to recruit and retain employees. At the same time, applicants have their own preferences regarding compensation, work flexibility, and the proportion of full-time employment they are willing to undertake.

The project considers the interaction between a company and its potential applicants, taking into account the availability of competing work arrangements offered by another company.

## 2. Company and Work-Life Balance Components

The company can incorporate four Work-Life Balance (WLB) components into its work arrangements.

| WLB Component | Cost per Applicant (Million Toman) |
|---|---:|
| Overtime compensation and performance bonuses | 2.5 |
| Welfare benefits (restaurant, cinema, etc.) | 1.0 |
| Additional leave benefits | 1.5 |
| Free training and career development budget | 0.5 |

The company has ten predefined work arrangements, each characterized by a quality level and a fixed implementation cost.

| Work Arrangement | Quality | Fixed Cost (Million Toman) |
|---|---:|---:|
| 1 | 80% | 2.0 |
| 2 | 90% | 2.5 |
| 3 | 80% | 2.0 |
| 4 | 100% | 3.0 |
| 5 | 80% | 2.0 |
| 6 | 70% | 1.5 |
| 7 | 60% | 1.0 |
| 8 | 100% | 3.0 |
| 9 | 60% | 1.0 |
| 10 | 70% | 1.5 |

The availability of the four WLB components across the ten work arrangements is specified in the original project data.

## 3. Competitor's Work Arrangements

A competing company also offers ten work arrangements with different quality levels and monthly full-time salaries.

The competitor's arrangements are part of the applicants' decision-making environment. Applicants may select work arrangements from both companies, subject to their individual employment requirements.

The competitor's work arrangements and their corresponding quality and compensation levels are provided in the original project assignment.

## 4. Potential Applicants

The problem considers twelve potential applicants.

For each applicant, the project specifies:

- Expected monthly revenue for the company.
- Fixed monthly cost incurred by the company.
- Desired full-time employment ratio.
- Requested compensation for each work arrangement offered by both companies.

The company must recruit employees while satisfying the minimum workforce requirement of five full-time equivalents.

## 5. Main Decision-Making Problems

The project considers two sequential single-level optimization models.

### 5.1 Company Optimization Model

The company determines its compensation and work-arrangement decisions with the objective of maximizing expected profit.

The model considers work-arrangement selection, applicant-related revenues and costs, compensation requirements, and the minimum workforce requirement.

### 5.2 Applicant Optimization Model

After obtaining the company's optimal decisions, the applicant model determines the employment allocation across the two companies.

Each applicant seeks to minimize the gap between requested compensation and the perceived benefits of the selected work arrangements.

Applicants may choose arrangements from both companies, provided that their total employment ratio equals their desired full-time employment ratio.

## 6. Project Requirements

The original assignment specifies the following tasks:

1. **Mathematical Modeling:** Formulate two single-level optimization models for company and applicant decision-making.
2. **Software Implementation:** Implement the optimization models using a suitable optimization software package.
3. **Work Arrangement Quality Sensitivity:** Analyze changes in the quality levels of the company's third through sixth work arrangements, within a range of 20% below to 20% above their original values.
4. **Parameter Sensitivity:** Investigate the effects of changes in expected monthly revenue, monthly fixed costs, and applicants' requested compensation on the objective functions of both models.
5. **Optimal Solution Stability:** Determine the ranges of fixed work-arrangement costs and applicants' desired full-time employment ratios over which the optimal solution remains unchanged.
6. **New Competitor Arrangement:** Evaluate how different quality and salary levels of a newly introduced competitor work arrangement affect company profit and applicant choices.
7. **Model Linearization:** Determine whether the proposed models are linear or nonlinear, discuss three linearization techniques, and apply one technique if necessary.
8. **Training Cost Extension:** Extend the models to include employee training costs for each work arrangement and report the resulting outcomes.

## 7. Scope of This Repository

This repository documents the mathematical models, computational implementations, and analyses associated with the project.

The documentation and files focus particularly on the mathematical modeling, implementation, and selected sensitivity analyses carried out collaboratively by the two project team members.
