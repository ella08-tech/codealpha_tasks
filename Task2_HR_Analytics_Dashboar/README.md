# HR Analytics Dashboard (CodeAlpha Power BI Internship, Task 2)

An interactive 4-page Power BI dashboard that analyses employee attrition, key drivers of exits, and recruitment performance for a company of 500 employees.

> The dataset is **synthetic (fictional)** and was created for this portfolio project. It contains no real people.

## Dashboard Pages

| Page | What it shows |
|---|---|
| **Overview** | Total employees, attrition rate, average salary, headcount trend, hires vs exits, and slicers for Department, Gender and Location |
| **Attrition** | Attrition rate by department, job role, tenure band and overtime, plus satisfaction and performance of active vs left employees |
| **Key Drivers** | Key Influencers analysis showing what makes an employee more likely to leave |
| **Recruitment** | Cost per hire by source, days to fill by department, applicants vs interviews, and a 6-month new-hires forecast |

## Dataset

`CodeAlpha_HR_Dataset.xlsx` has three data sheets:

- **Employees:** 500 rows (department, job role, salary, overtime, satisfaction, performance, tenure, attrition status)
- **Recruitment:** 172 hires (source, applicants, interviews, days to fill, cost per hire)
- **Monthly_HR:** 36 months of headcount, hires, exits and turnover rate

## Key Insights

- The company has **500 employees** and an overall attrition rate of **16.8%** (84 leavers).
- **Tenure:** attrition is highest in the first year (about 39%) and falls to about 6% after five years.
- **Overtime:** employees who work overtime leave at about 28%, compared with about 11% for those who don't.
- **Department:** Finance has the highest attrition (about 28%).
- **Satisfaction:** leavers scored lower on satisfaction (about 2.8 vs 3.4 for active staff), while performance was similar.
- **Key driver:** employees with a satisfaction score of 2 or below are about **3.5x more likely to leave**. Short tenure (2.6x), overtime (2.5x) and working in Finance (1.9x) also raise the risk.
- **Recruitment:** agency hires cost more than 2.5x as much as LinkedIn hires, while Referral and Campus are the cheapest. IT takes the longest to fill (about 47 days).
- **Forecast:** about 4 new hires per month over the next 6 months.

## Recommendations

1. Improve onboarding and support for first-year employees.
2. Review overtime workloads, especially in Finance.
3. Run regular satisfaction check-ins and act early on low scores.
4. Shift hiring from agencies to referrals and campus recruitment to cut cost.

## Tools Used

Power BI, DAX, Excel

## Files

- `HR_Analytics_Dashboard.pbix`: the Power BI report (rename to match your file)
- `CodeAlpha_HR_Dataset.xlsx`: the dataset
- `screenshots/`: images of each dashboard page

## Author

**Emmanuella Aina**
GitHub: [Ella08-tech](https://github.com/Ella08-tech)
LinkedIn: [emmanuella-eniola-aina](https://www.linkedin.com/in/emmanuella-eniola-aina-633bb6373)

Built as part of the CodeAlpha Power BI Internship.
