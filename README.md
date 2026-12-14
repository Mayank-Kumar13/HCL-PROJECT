# HCL Project | Salary and hiring trends by department

> This project is made by **MAYANK KUMAR** from class **CSE-21**, Roll No: **2500320100701**.

**Open [Dashboard.html](Dashboard.html) in your browser.** The file runs offline with the sample data built in. No server, account or software installation is required. If you have the ZIP, extract it before opening the dashboard.

[Project report](output/pdf/HCL-Project-report.pdf) · [50-second captioned demo](demo/HCL-Project-demo.mp4) · [Power BI project](powerbi/HCL-Project.pbip) · [Oracle SQL](sql/run.sql) · [Quality log](data/exceptions.csv)

![Overview with salary bands, monthly hires and department comparison](docs/overview.png)

## Problem

An education company wants to compare salary costs across teams, identify periods of high hiring demand and rank salaries fairly when people earn the same amount. This portfolio project uses a fictional roster of Indian employees as of **31 December 2025**. All employee names, dates and salaries are synthetic. The trends illustrate the generated scenario and should not be used as real market benchmarks.

## Try it

1. In **Overview**, select hire year 2025. The count drops from 1,258 to 519. Click July to explore the 68 employees hired that month. Switch to Quarterly to compare quarters.
2. Reset, then select the ₹6–9 lakh band. It contains 440 employees. Click the same band again to clear it. The distribution keeps all bands in view for comparison.
3. Select the **Academics** row. The drawer shows a monthly chart and the five highest salaries in the selection. Choose **View all 342 employees** to open the directory.
4. Inspect the tie at ₹17.90 lakh. Compare the two rank columns, sort by a heading or search by ID, name or role. Export CSV includes all matching records across pages.
5. **Data quality** covers the entire source file. Export here downloads the exceptions. On phones, swipe wide tables horizontally for additional columns.

## Findings and definitions

- Engineering has the highest mean at **₹14.22 lakh** and accounts for 33.8% of total annual payroll. Academics has the most employees at **342**. Compare job levels and role mix before interpreting differences in departmental pay.
- Hires in the roster rose from 328 in 2023 to 411 in 2024 and 519 in 2025. July was the busiest month in all three years. This sample suggests planning for onboarding before July.
- The mean annual salary is **₹10,12,352.94** and the median is **₹9,10,000**. The sum of annual salaries is ₹1,27,35,40,000. The dashboard abbreviates lakh as L and crore as Cr.
- A hire-year selection filters the current roster by start date. The source has no departures or historical pay changes. It cannot establish retention, historical headcount or amounts actually paid in a particular year.

| Metric | Calculation |
| --- | --- |
| Employees | Distinct retained IDs in the current selection |
| Hires | Employees grouped by their hire month or calendar quarter, including empty months in the range |
| Average salary | Sum of annual salary divided by employee count |
| Median salary | Middle salary after sorting, or the mean of the two central salaries |
| Annual payroll | Sum of annual salary in INR, with no proration |
| Salary bands | Under ₹6L, ₹6L to under ₹9L, ₹9L to under ₹12L, ₹12L to under ₹15L, and ₹15L or more |
| RANK | 1 plus the number of higher-paid employees in the full department |
| DENSE_RANK | 1 plus the number of distinct higher salaries in the full department |

The small lines beside KPIs show the metric for each of the last 12 non-empty hire months in the selection. The hiring chart keeps the time axis visible when a single period is selected. Ranks are fixed for the snapshot. Both expressions order by salary alone, so ties share a position. Employee ID only breaks display-order ties.

## Data quality and reconciliation

The [raw CSV](data/hr_raw.csv) has 1,271 rows. Python cleans whitespace and casing, converts INR salary strings to integers, validates dates and required fields, then keeps the latest valid update per ID. If update dates match, the later CSV line wins. It removes future starts after deduplication. The [exception file](data/exceptions.csv) identifies each source line. Eight duplicates and five future hires were excluded. The [cleaned roster](data/employees.csv) has 1,258 employees in six departments and 307 groups with tied pay. The [PDF](output/pdf/HCL-Project-report.pdf) includes the full data-quality report, KPI definitions and the schema diagram.

| Team | Annual salary total (INR) | People | Total / people (INR) | SQL mean (INR) |
| --- | ---: | ---: | ---: | ---: |
| Academics | 313,640,000 | 342 | 917,076.02 | 917,076.02 |
| Engineering | 430,870,000 | 303 | 1,422,013.20 | 1,422,013.20 |
| Human Resources | 95,440,000 | 101 | 944,950.50 | 944,950.50 |
| Marketing | 114,630,000 | 110 | 1,042,090.91 | 1,042,090.91 |
| Operations | 140,980,000 | 182 | 774,615.38 | 774,615.38 |
| Sales | 177,980,000 | 220 | 809,000.00 | 809,000.00 |

For example, 313,640,000 divided by 342 gives 917,076.02 to two decimals. The SQL test used DuckDB. The [department totals](data/departments.csv) and [monthly counts](data/hiring.csv) provide the underlying values.

## Oracle star schema

```mermaid
erDiagram
    DIM_DEPARTMENT ||--o{ FACT_EMPLOYEE : groups
    DIM_MONTH ||--o{ FACT_EMPLOYEE : hired_in
    DIM_BAND ||--o{ FACT_EMPLOYEE : classifies
    DIM_DEPARTMENT {
        number department_id PK
        string department
    }
    DIM_MONTH {
        date month_start PK
        number hire_year
        number hire_quarter
        number month_no
    }
    DIM_BAND {
        number band_id PK
        string salary_band
        number lower_inr
        number upper_inr
    }
    FACT_EMPLOYEE {
        string employee_id PK
        string employee_name
        string job_title
        number department_id FK
        number band_id FK
        date month_start FK
        date hire_date
        number annual_inr
    }
```

Each employee occupies one fact row. The load inserts the cleaned roster directly. The four views calculate department totals, rankings, monthly hiring and salary band counts. Month and band grids preserve groups with zero employees.

In a **new empty Oracle schema**, connect using SQLcl or SQL*Plus from the sql directory and run `@run.sql` once. This creates the tables, loads and commits data, defines views and runs the checks. The file does not drop existing objects. For SQL Developer, use Run Script on the four numbered files in order. The final checks should produce zero band violations and six zero differences. The Oracle scripts have been tested through a DuckDB compatibility check only. Native Oracle remains unverified.

## Power BI Desktop

Keep all items in [powerbi](powerbi/) together. Open [HCL-Project.pbip](powerbi/HCL-Project.pbip) in a recent Power BI Desktop with Power BI projects and enhanced report format enabled. Choose **Refresh** to populate the embedded roster. Select **File → Save As → Power BI file (.pbix)** if you need a single binary file. See [Microsoft’s project documentation](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview).

- **Salary and hiring** contains KPI cards, slicers, monthly trend, salary mix, average pay bars and a table.
- **Salary ranks** provides employee-level salary and rank columns. Sort by Salary rank within a selected department.
- **Hiring detail** provides a year, quarter and month hierarchy. Turn on drill mode in the column chart and select the year, then the quarter.
- The import model contains one denormalized table with six DAX measures. The Power Query payload is a compressed copy of the cleaned CSV and does not require a local path or Oracle connection. Rebuild the project after changing the data.
- Project and report JSON passed Microsoft schema checks. The embedded roster and visual bindings were tested independently. Power BI Desktop was unavailable, so rendering, refresh and PBIX export remain unverified. The browser version has its own layout and an additional audit page.

## Reproduce the sample

Use Python 3.10 or later from the project root. The core workflow uses only the standard library. These commands regenerate project files and overwrite their existing generated versions. Back up changes to any generated files first.

```powershell
# Optional. Recreate the synthetic source file with a fixed seed.
python scripts/sample.py
# Clean the roster, publish the audit CSVs and bundle the browser dashboard.
python scripts/build.py
# Generate Oracle inserts and the Power BI project.
python scripts/load_sql.py
python scripts/powerbi.py
# Check the snapshot and the report bindings.
python tests/check.py
python tests/check_powerbi.py
```

[clean.py](scripts/clean.py) can also run on its own. [web](web/) contains the HTML template, CSS, JavaScript and the Inter font under the included SIL Open Font License. The sample generator, date cutoff, expected totals, department list and report narrative are specific to this case study. Review them before using a different export. The dashboard and Power BI files contain employee-level data. Keep real pay records private.

Optional tests and report generation require additional packages. They are unnecessary for viewing the included deliverables.

```powershell
# With DuckDB available, test the actual inserts, views and queries.
python tests/check_sql.py
# With Playwright and Chrome available, run the UI checks and regenerate docs/overview.png.
python tests/browser.py
# With ReportLab and Windows Segoe UI available, regenerate the four-page PDF.
python scripts/report.py
```

The SQL test adapts Oracle data types and month truncation for DuckDB. The browser test checks nine viewport sizes, cross-filtering, export, pagination, search, tie handling and exclusions. The PDF and demo describe the included sample snapshot.
