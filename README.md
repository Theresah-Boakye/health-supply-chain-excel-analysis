# Health Supply Chain Delivery Analysis (Excel)

I analysed 10,324 shipment lines of health products sent to 43 countries. **1 in 9 lines arrived late, and 78% of the late lines came through the warehouse route.**

![Dashboard](05_dashboard_screenshots/dashboard_video.gif)
## Project overview

This project looks at how well HIV and malaria medicines and test kits were delivered between 2006 and 2015. I cleaned the data, analysed it and built an interactive dashboard in Microsoft Excel.

## Business problem

When health products arrive late, clinics can run out of medicines and test kits. The supply team needs to know where deliveries are late most often, so they know what to look at first.

## Objectives

1. Find out how many shipment lines arrive late.
2. See how the late rate changed over the years.
3. Compare the two delivery routes and the transport modes.
4. Find the countries and suppliers with the most late deliveries.
5. Recommend what the team should do first.

## Dataset

Supply Chain Shipment Pricing Data, published by USAID. It has 10,324 shipment lines, 33 columns and 43 countries, from May 2006 to September 2015. The source and licence are in [`ABOUT_THIS_DATA.md`](01_raw_data/ABOUT_THIS_DATA.md).

The data has two delivery routes:

- **Direct Drop:** the supplier ships straight to the country.
- **From RDC:** the goods go through a regional warehouse first.

## Tools used

- Microsoft Excel
- Power Query for cleaning
- Formulas such as XLOOKUP, COUNTIFS, IF and FILTER
- PivotTables and PivotCharts
- Slicers, a timeline and a filled map for the dashboard

## Data cleaning process

- Set the date columns to real dates. The file uses US dates (month first).
- Kept the 360 lines with no shipment mode and labelled them "Not recorded".
- Checked for duplicates. I found four possible pairs and kept them, because the data does not prove they are mistakes. They are worth about 0.003% of the total value.
- Added a Region for each country with XLOOKUP.
- Kept all 10,324 lines.

The full list of steps is in [`cleaning_log.csv`](06_documentation/cleaning_log.csv).

## Analysis methodology

- **Days late** = delivered date minus scheduled date.
- **Late** = delivered at least one day after the scheduled date. **Very late** = more than 14 days after.
- **Late rate** = late lines divided by all lines.
- Countries are ranked by late rate only when they have 50 or more lines, so that very small countries do not mislead.

## Key findings

1. **1,186 of 10,324 lines arrived late (11.5%).** Of these, 495 were more than 14 days late.
2. **The warehouse route is late about three times as often:** 17.2%, against 5.3% for direct deliveries.
3. **Trucks from the warehouse have the highest late rate of the main transport modes, at 23.2%.** Direct trucks are late only 1.2% of the time.
4. **The late rate was highest in 2011, at 23.8%.** It was 12.0% in 2015, up to September.
5. **Nigeria has the most late lines (142), but Burundi has the highest late rate (38.8%).**
6. **Three suppliers, Aurobindo, Cipla and Orgenics, make up 83% of late direct lines.**

With **Direct Drop** selected, the late rate falls to 5.3%:

![Dashboard with Direct Drop selected](05_dashboard_screenshots/dashboard_direct_drop.png)

## Business recommendations

1. **Review the warehouse route first,** starting with truck deliveries.
2. **Follow up with Aurobindo, Cipla and Orgenics** about their late direct deliveries.
3. **Support Burundi and DR Congo,** which have the highest late rates.

More detail is in [`findings_and_recommendations.md`](06_documentation/findings_and_recommendations.md).

## Limitations

- The data shows where deliveries are late, not why.
- One row is one shipment line, not one full shipment.
- The data ends in September 2015, so it does not show how deliveries perform today.
- Not every direct delivery does well. Direct ocean deliveries are late 17.8% of the time.

## How to open this project

1. Download `health_supply_chain_analysis.xlsx` from the [`04_workbook`](04_workbook) folder.
2. Open it in Excel on a computer and go to the **Dashboard** sheet.
3. Click the Region, Fulfill Via, Product Group and date filters to explore.

## Author

**Theresah Boakye**, Data Analyst
