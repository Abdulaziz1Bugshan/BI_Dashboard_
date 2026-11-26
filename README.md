# US Ozone 2020 – Power BI Dashboard

CCDS 311 Data Visualization course project.
Interactive dashboard analyzing daily ozone readings from US EPA monitoring sites in 2020.

## Questions answered
1. How does average ozone change through the year? (line chart)
2. Which states have the highest average ozone? (bar chart)
3. How are site-days spread across AQI categories? (donut chart)
4. When is AQI above 100 most frequent in hotspot states? (heatmap)
5. Which sites combine high typical ozone with high peaks? (scatter plot)

## Key findings
- Ozone stays high from April to August and peaks in June (44.1 ppb average).
- Arizona has the highest state average (47.9 ppb).
- 90.5% of site-days have Good air quality; 1.34% exceed AQI 100.
- California has the strongest and longest high-AQI season (peaking in September).
- One Arizona site (Fort McDowell/Yuma Frank) is a strong outlier.

## Files
- `Group_project_v3.pbix` – Power BI dashboard (open with Power BI Desktop)
- Presentation (.pptx) – project slides

## Data
EPA AirData, Daily Summary Data, Ozone (44201), 2020: 391,923 rows originally,
381,146 site-days after cleaning (one row per site and date).
The raw file is not included (123 MB); download it from the EPA AirData website.

## Tools
Power BI Desktop, DAX
