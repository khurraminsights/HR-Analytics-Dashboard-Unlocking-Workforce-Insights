# HR Analytics | Workforce Composition and Attrition

**Independent people analytics case study · Dashboard storytelling · Employee segmentation · Retention questions**

![HR analytics dashboard](https://github.com/user-attachments/assets/14861ebd-6d7d-496c-a4d6-1d4b2f1869e1)

## Business objective

A people analytics team needs to understand which parts of its workforce warrant a closer review of employee exits. This work sample frames attrition alongside department, age, tenure, pay, job role and satisfaction. It is not a record of employment at a company or a deployed HR system.

## Analytical questions

| Area | What to compare |
|---|---|
| Attrition | Exits and eligible workforce in the same reporting period |
| Department and role | Exit share within each group, alongside its headcount |
| Tenure | Exits by tenure band and each band's starting population |
| Compensation and satisfaction | Distributions and response counts, not only averages |
| Workforce composition | Group counts and representation within comparable roles |

## Metric design

A useful attrition measure must specify the population and reporting period. For a static snapshot, the share of records flagged as having left is not automatically annual employee turnover. Annual turnover requires a documented denominator such as average headcount for that interval. Estimated replacement costs require transparent assumptions and are not measured costs.

## Reporting workflow

A reproducible version would profile employee identifiers, validate category codes and missing tenure, salary and satisfaction values, create clearly labeled age/tenure bands and reconcile counts before publishing a filtered dashboard. Compare group denominators to prevent a large department's absolute exits being confused with a high exit rate.

## Interpretation and decision support

Use the preview to identify comparisons for further investigation. It cannot establish that compensation, age, job satisfaction or tenure caused an employee to leave. Any retention proposal should be tested with aggregated evidence, appropriate privacy safeguards and the relevant HR context.

## Deliverables and limitations

This repository provides a dashboard preview only; the source records, SQL scripts, Power Query transformations, DAX and report model are not present. Exact headcounts, rates, financial impact and earlier descriptions of specific high-risk departments therefore cannot be independently verified. No measured reduction in turnover or cost is claimed.

**Skills illustrated:** business question design, HR KPI framing, descriptive segmentation, dashboard communication and responsible interpretation.

---
**Khurram Naveed** | Data analytics portfolio  
[Portfolio](https://khurraminsights.github.io/Portfolio-/) · [GitHub](https://github.com/khurraminsights) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/)
