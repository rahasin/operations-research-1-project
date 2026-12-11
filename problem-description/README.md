# Problem Description

## 1. Project Background

This project addresses employee recruitment, compensation, and flexible work arrangement decisions in the context of Work-Life Balance (WLB).

Companies need to determine suitable work arrangements and compensation levels while considering their operational costs and expected revenues from potential employees. At the same time, applicants have individual preferences regarding compensation, work flexibility, and the proportion of full-time employment they are willing to undertake.

The project considers the decision-making processes of a company and its potential applicants, while also accounting for competing work arrangements offered by another company.

## 2. Company and Work-Life Balance Components

The main company can incorporate four Work-Life Balance (WLB) components into its work arrangements.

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

The availability of the four WLB components across the ten work arrangements is specified in the original project data. The variable cost of each arrangement depends on the WLB components included in it.

## 3. Competitor's Work Arrangements

A competing company offers ten work arrangements with different quality levels and monthly full-time compensation levels.

These arrangements are part of the applicants' decision-making environment. Applicants may allocate their employment ratios between the main company and its competitor, subject to their individual employment requirements.

The competitor's work arrangements and their corresponding quality and compensation levels are provided in the original project assignment.

## 4. Potential Applicants

The problem considers twelve potential applicants.

For each applicant, the project specifies:

- Expected monthly revenue generated for the main company.
- Fixed monthly cost incurred by the main company.
- Desired full-time employment ratio.
- Requested compensation for each work arrangement offered by both companies.

The main company must recruit employees while satisfying a minimum workforce requirement equivalent to five full-time employees.

## 5. Main Decision-Making Problems

The project considers two sequential single-level optimization models.

### 5.1 Company Optimization Model

The first model represents the main company's decision-making process.

The objective is to maximize the company's expected profit by determining which work arrangements to offer, which applicants to recruit, and what compensation to provide.

The model considers applicant-related revenues and costs, compensation payments, WLB-related variable costs, fixed work-arrangement costs, and the minimum workforce requirement.

According to the modeling assumptions, the compensation offered by the main company is treated as a decision variable and is not assumed to be competitive.

### 5.2 Applicant Optimization Model

The second model represents the applicants' decision-making process.

Using the optimal compensation levels and selected work arrangements obtained from the company model, applicants determine their employment allocation between the main company and its competitor.

The objective is to minimize the total difference between applicants' requested compensation and the compensation adjusted by the perceived quality of each work arrangement.

Each applicant's total employment allocation across both companies must equal their desired full-time employment ratio.

## 6. Project Requirements

The original assignment specifies the following tasks:

1. **Mathematical Modeling:** Formulate two single-level optimization models for company and applicant decision-making.
2. **Software Implementation:** Implement the optimization models using a suitable optimization software package.
3. **Work Arrangement Quality Sensitivity:** Analyze changes in the quality levels of the company's third through sixth work arrangements, within a range of 20% below to 20% above their original values.
4. **Parameter Sensitivity:** Investigate the effects of changes in expected monthly revenue, monthly fixed costs, and applicants' requested compensation on the objective functions of both models.
5. **Optimal Solution Stability:** Determine the ranges of fixed work-arrangement costs and applicants' desired full-time employment ratios over which the optimal solution remains unchanged.
6. **New Competitor Arrangement:** Evaluate how different quality and compensation levels of a newly introduced competitor work arrangement affect company profit and applicant choices.
7. **Model Linearization:** Determine whether the proposed models are linear or nonlinear, discuss three linearization techniques, and apply one technique if necessary.
8. **Training Cost Extension:** Extend the models to include employee training costs for each work arrangement and report the resulting outcomes.

## 7. Scope of This Repository

This repository documents the mathematical formulations, computational implementations, and analyses associated with the project.

The project was originally completed as a four-member group assignment. My contributions to mathematical modeling, software implementation, and selected sensitivity analyses were carried out collaboratively with another team member, covering project requirements (a), (b), (c), (d), and (f).
