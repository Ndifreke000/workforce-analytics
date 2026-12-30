# Workforce Analytics: an HR report in Power BI

A three-page Power BI report for HR and senior managers. It shows who works in a 50-person organisation, how they are rated, and how satisfaction sits next to lateness, absence and engagement.

![First page of the dashboard](images/dashboard-overview.png)

## What it shows

The cards on the first page give exact numbers:

- **50 people** in total.
- **60% are rated as performing badly and 40% as performing well.** That is 30 people against 20.

The pie charts have their labels turned off, so these are read by eye from the picture and are approximate:

- About three quarters are advisors and one quarter are team leaders.
- Part time and full time look like an even split.
- Women are a little over half.
- People who scored their satisfaction 3 or 2 account for over half of all days late. People who scored 1 account for the smallest slice.

The report's own conclusion, on the last page, is that the relationship it looks at is not a straight line, so a regression could mislead.

## Pages

Power BI names the pages Page 2, Page 3 and Page 4. Only Page 2 is in the picture above.

| Page | Visual | Fields or measures |
| --- | --- | --- |
| Page 2, overview | Card | `Total Overall` |
| | Two cards | `% Performance is bad`, `% Performance is good` |
| | Pie, roles | `% Advisor`, `% Team Leader` |
| | Pie, hours | `% Part Time`, `% Full Time` |
| | Pie, gender | `% m`, `% f` |
| | Pie, lateness | Sum of `DaysLateLast30` by `Emp_Satisfaction` |
| Page 3, absence and engagement | Pie | Sum of `Absences` by `Emp_Satisfaction` |
| | Gauge | Sum of `Engagement_Survey` |
| | Pie | Sum of `Emp_Satisfaction` by `SpecialProjects_Count` |
| Page 4, wellbeing | Scatter | Sum of `DaysLateLast30` against `Emp_Satisfaction` |
| | Scatter | `Engagement_Survey` against `Emp_Satisfaction` |

The measures belong to a table called `Assets`. The other fields are columns of a table called `Sheet2`.

## Open it

1. Download `HR-Performance-Dashboard.pbix`.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/), which is free and runs on Windows.

The data is stored inside the file, so there is nothing else to download.

## Limits

- This is a case study for a company called Dover Insurance, not a live HR system.
- With 50 people, one person is 2 percentage points. Small groups can change a lot when one person changes.
- A link is not a cause. The charts cannot say that low satisfaction makes people late, or the other way round.
- Several charts add up scores or days instead of averaging them. A bigger slice can simply mean more people in that group, and the engagement gauge is a total, not an average score.
- Page 4 has headings for correlation and regression, but it holds scatter charts only. No coefficient or fitted model is shown.
- Two headings on Page 3 do not match their charts. "Usage of the wellness app" and "Patterns in time spent viewing non-work content online" sit beside the engagement gauge and the special projects chart. No visual uses wellness app or browsing data.
- The report does not say what rating counts as good or bad performance.

Built in October 2023 and first published in [Portfolio_Projects](https://github.com/Ndifreke000/Portfolio_Projects).
