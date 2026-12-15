# College-town home sales report

An interactive report exploring 35,442 completed home sales across 18 cities and 11 university campus areas.

## Live site

[Open the College-town home sales report](https://czamo-rgb.github.io/final_on_home_sales_copilot/)

## What the site answers

The report presents ten questions about sale prices, campus areas, and home sales:

1. Which city has the highest median sale price?
2. Where is the mean sale price furthest above the median, and what explains the gap?
3. Which cities change rank when mean sale prices use valid prices instead of all rows?
4. How did campus-area median sale prices change from 2024 to 2025?
5. What is the median days on market for each campus area?
6. How does annual property tax compare with sale price by campus area?
7. For an exact bedroom count, which city has the lowest median sale price?
8. For a selected price range, which city has the shortest median days on market?
9. How many sales closed in each month for a selected city and year?
10. For selected campus, budget, and bedroom filters, what is the median distance to campus?

An interactive explorer complements the questions with filters for campus or city, sale year, bedrooms, sale-price range, living area, garage, basement, and fireplace. Its city map uses each city's median recorded sale coordinates. The explorer also shows matching-sale metrics, compares two cities, and provides a sortable results table. Filter choices are saved in the page URL so the view can be shared.

## Data and methods

The site reads [`data/college_town_home_sales.csv`](data/college_town_home_sales.csv) in the browser. The explorer uses sale prices from $10,000 to $5,000,000 inclusive by default. Individual questions follow the price and grouping rules stated in their sections; questions that explicitly use all rows retain implausible prices rather than silently filtering them.

Days on market is the number of days from `list_date` to `contract_date`; records missing either date are excluded, not treated as zero. The city map plots median `latitude` and `longitude` for each city's sales because the dataset does not contain campus coordinates. Blank home-feature values are treated as unknown, not as “No”; records with missing living area do not match an active living-area range.

See the [data description sheet](docs/data_description_sheet.md) for column definitions, data quality notes, and source details. Displayed statistics are calculated from the source CSV; no dataset files are modified.

## How it was built

I built the report iteratively with the GitHub Copilot coding agent, directing the analyses and reviewing the results. It uses plain HTML, CSS, and JavaScript with no build step or charting library. The page calculates summaries from the CSV in the browser and draws charts with SVG and CSS. Google Fonts supplies DM Sans and DM Serif Display. GitHub Actions publishes the repository root to GitHub Pages.

The page was checked in a browser with the dataset, including filter changes, map selection, URL restoration, table sorting, theme switching, and mobile layouts.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
