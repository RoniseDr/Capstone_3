# Capstone 3 — EmporiUm Sales Analysis with Power BI

## Project Overview

This project was completed as part of the Year Up United Data Analytics program. The objective was to develop an interactive Power BI report analyzing EmporiUm's East Region, consisting of Connecticut and New York, from January 2022 through December 2025.

The analysis incorporates both online and in-store sales to support data-driven business decisions. Online sales are geographically attributed based on shipping destination.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- Power Query M Language
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Git and GitHub
- Power BI Service

## Data Preparation and Modeling

- Profiled, cleaned, and standardized source data.
- Identified and corrected inconsistent state abbreviations.
- Standardized data types and corrected inconsistent book titles.
- Extracted book titles and authors from an external text file.
- Merged and appended datasets to establish a combined sales fact table.
- Created relationships between sales, product, geographic, and calendar tables.
- Developed dynamic DAX calculations.
- Validated record counts and revenue against the original source data.

## Data Validation

During data validation, a fuzzy merge on Store IDs was identified and replaced with an exact-match Left Outer join. Record counts and revenue totals were subsequently reconciled against the original source dataset.

| Table | Validated Record Count |
|---|---:|
| Store Sales | 335,129 |
| Online Sales | 127,965 |
| Combined Sales | 463,094 |

## Report Features

### Regional Sales Performance

- Monthly sales revenue trends
- Sales revenue by product category
- Revenue distribution between Connecticut and New York
- Interactive year slicer
- Customized date and revenue tooltips
- Dynamic regional revenue card

### Bookstore Performance

- Top 10 general-audience books ranked by sales revenue
- Book titles and author information
- Interactive year and month slicers
- Searchable book titles

## Key Findings

### Regional Revenue

Total East Region revenue across both sales channels was **$10,732,402.78**.

| State | In-Store Sales | Online Sales | Total Revenue |
|---|---:|---:|---:|
| New York | $4,330,817.09 | $3,189,734.49 | $7,520,551.58 |
| Connecticut | $2,392,222.44 | $819,628.76 | $3,211,851.20 |
| **Total** | **$6,723,039.53** | **$4,009,363.25** | **$10,732,402.78** |

### Sales Performance

- The highest-performing month was **August 2025**, generating **$607,798.15** in revenue.
- New York contributed approximately **70.1%** of regional revenue.
- Connecticut contributed approximately **29.9%** of regional revenue.
- Technology & Accessories generated approximately **73.5%** of regional revenue.

### Revenue by Product Category

| Product Category | Total Revenue |
|---|---:|
| Technology & Accessories | $7,888,461.52 |
| Textbooks | $1,679,022.14 |
| Apparel and Merchandise | $431,009.87 |
| Art Supplies | $375,790.49 |
| Books (General) | $203,318.94 |
| Stationery and Supplies | $154,799.82 |
| **Total** | **$10,732,402.78** |

### Top 10 General-Audience Books by Revenue

| Rank | Book Title | Sales Revenue |
|---:|---|---:|
| 1 | Meditations | $4,273.28 |
| 2 | Dune | $4,266.08 |
| 3 | Harry Potter and the Sorcerer's Stone | $3,904.20 |
| 4 | A Brief History of Time | $3,792.36 |
| 5 | Black Holes and Baby Universes | $3,765.84 |
| 6 | Man's Search for Meaning | $3,739.12 |
| 7 | Mockingjay | $3,633.20 |
| 8 | The Art of War | $3,616.80 |
| 9 | Of Mice and Men | $3,569.16 |
| 10 | The Power of Habit | $3,481.56 |

## Business Recommendations

- Investigate seasonal sales patterns to improve inventory planning.
- Monitor revenue concentration within Technology & Accessories.
- Evaluate Connecticut's growth opportunities using store-level and channel-level comparisons.
- Utilize historical book sales trends to support inventory and promotional decisions.

## Video Walkthrough

[Watch the Capstone 3 Power BI Walkthrough](https://youtu.be/6dVrv5NVFuE)
