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

1. *Valuation cleaned:* Converted text like $20B and  $180B to currency numbers, $20,000,000,000 and $180,000,000,000, so Power BI could sum it for Total Market Cap
2. *Funding cleaned:* Converted text like $8B and $450M to currency numbers, for example $8,000,000,000 and $450,000,000
3. *Year Joined created:* Extracted the year from Date Joined for the trend line chart
4. *Data types checked:* Valuation and Funding as currency, Date Joined as date, Year Joined and Year Founded as whole numbers, Industry/Country/Continent as text




