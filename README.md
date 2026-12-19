# Global Unicorn Landscape Dashboard

## Live Dashboard
View the published Power BI dashboard here: [Click Here](https://app.powerbi.com/view?r=eyJrIjoiMzQzNjdiYzItZjg1MC00YjkzLTk1NDktMTBlOTQ2NjZhZTAzIiwidCI6IjZjNzQ3Mzg1LTUyNTktNDcwMS05MTkzLTc5ZTkxNWNlYjA3ZSJ9)

## Dashboard Preview
![Dashboard](dashboard.PNG)

## Project Brief
**Title:** The Billion Dollar Club
**Audience:** Senior Partners & Venture Capitalists (VCs)
**Objective:** Build an interactive dashboard to analyze the global unicorn landscape and answer:
1. How fast is the unicorn market growing?
2. Which industries hold the highest valuation?
3. Which countries dominate unicorn valuation?
4. Does more funding raised lead to a higher valuation?

## Dataset
**Source file:** Unicorn_Companies.csv
**Total records:** 1,074 unicorn companies

![Data Preview](data_preview.PNG)

| Column | Description |
| --- | --- |
| Company | Name of the unicorn company |
| Valuation | Company valuation, e.g. $180B for ByteDance |
| Date Joined | Date the company reached $1B valuation |
| Industry | Sector, e.g. Fintech, Artificial Intelligence, E-commerce |
| City | Headquarters city |
| Country | Headquarters country |
| Continent | Continent of headquarters |
| Year Founded | Year the company was founded |
| Funding | Total funding raised, e.g. $8B |
| Select Investors | Key investors in the company |

## Data Transformation
Done in Power Query before building visuals:

![Data Transformation](data_transformation.PNG)

1. *Valuation cleaned:* Converted text like $180B to a currency number, $180,000,000,000, so Power BI could sum it for Total Market Cap
2. *Funding cleaned:* Converted text like $8B and $476M to currency numbers, for example $8,000,000,000 and $476,000,000
3. *Year Joined created:* Extracted the year from Date Joined for the trend line chart
4. *Data types checked:* Valuation and Funding as currency, Date Joined as date, Year Joined and Year Founded as whole numbers, Industry/Country/Continent as text

## KPI Cards
| KPI | Value | Meaning |
| --- | --- | --- |
| Total Market Cap | $3.71T | Combined valuation of all 1,074 unicorns |
| Unicorn Count | 1,074 | Total number of unicorn companies |
| Average Valuation | $3.46bn | Mean valuation per company |
| Average Years to Unicorn | 7 years | Average time from founding to $1B valuation |

## Dashboard Visuals

### 1. New Unicorns by Year
Line chart showing unicorn creation over time. Growth was slow before 2014, increased steadily, and peaked sharply around 2021 with about 500 new unicorns, before dropping in 2022.

### 2. Valuation by Industry
Bar chart of the Top 4 industries by total valuation:
1. Fintech - highest valuation, over $1.0T
2. Internet Software & Services
3. E-commerce & Direct-to-Consumer
4. Artificial Intelligence

### 3. Funding Raised vs. Valuation
Scatter plot with Funding on the x-axis and Valuation on the y-axis. Most companies cluster at low funding and low valuation, with a few major outliers like ByteDance at $180B valuation.

### 4. Valuation by Country
Map visual showing valuation by country. The United States has the largest share, followed by China and India.

## Filters / Slicers
- **Industry:** Filter all visuals by sector
- **Continent:** Filter all visuals by continent

All KPI cards and charts update automatically when a slicer is selected.

## Key Insights
1. The unicorn market is worth $3.71 trillion across 1,074 companies
2. Fintech is the most valuable unicorn industry globally
3. 2021 was the peak year for new unicorn creation
4. The average company takes 7 years to reach unicorn status
5. The United States dominates global unicorn valuation
6. Higher funding does not always guarantee the highest valuation, as shown by outliers in the scatter plot

## Tools Used
- Microsoft Power BI Desktop
- Power Query Editor for transformation
- DAX for KPI measures
- Power BI Service for publishing

## Files in This Repository
- `Global_Unicorn_Landscape_Dashboard.pbix` - Power BI file
- `dashboard.png` - Dashboard screenshot
- `dataset.png` - Dataset preview screenshot
- `transformation.png` - Power Query transformation screenshot
- `Unicorn_Companies.csv` - Source dataset

## Author
Madumere Amaka Queenet


