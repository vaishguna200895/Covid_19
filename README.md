# COVID-19 Data Analysis Dashboard

## Project Overview

This project analyzes global COVID-19 data using Python and visualizes key insights through charts and statistical analysis. The objective is to identify trends, recovery rates, mortality rates, and regional impacts of COVID-19.

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Jupyter Notebook

## Dataset

The dataset contains country-wise COVID-19 statistics including:

* Confirmed Cases
* Deaths
* Recovered Cases
* Active Cases
* WHO Region
* Weekly Changes

## Key Insights

* The dataset contains **187 countries** affected by COVID-19.

* A total of **15,575,481 confirmed cases** were reported globally.

* A total of **635,463 deaths** were recorded worldwide.

* A total of **9,241,458 recovered cases** were reported globally.

* A total of **5,698,560 active cases** remained under treatment or observation.

* The **Global Recovery Rate** was **59.33%**, indicating that more than half of the confirmed cases had recovered.

* The **Global Mortality Rate** was **4.08%**, showing the percentage of confirmed cases that resulted in death.

* The **United States** had the highest number of confirmed COVID-19 cases among all countries.

* The country with the **highest mortality rate** was identified through mortality rate analysis using the formula:
  Mortality Rate = (Deaths / Confirmed Cases) × 100.

* The **Americas region** contributed the largest share of global confirmed cases compared to other WHO regions.

* Strong positive correlations were observed between Confirmed, Deaths, Recovered, and Active cases, indicating that countries with higher confirmed cases generally reported higher deaths and recoveries.

* Weekly trend analysis highlighted countries experiencing the fastest increase in confirmed cases during the observed period.

* Mortality and recovery rates varied significantly across WHO regions, demonstrating regional differences in pandemic impact and healthcare outcomes.


## Visualizations

1. Confirmed Cases by WHO Region
2. Top 10 Countries by Active Cases
3. Confirmed Case Distribution by Region (Pie Chart)
4. Confirmed Cases vs Deaths (Scatter Plot)
5. Recovery Rate Distribution (Histogram)
6. Mortality Rate by WHO Region (Box Plot)
7. Correlation Heatmap
8. Deaths per 100 Cases by Region
9. Weekly Change in Confirmed Cases
10. Mortality Rate by Region (Violin Plot)

## Key Insights

* Identified countries with the highest confirmed cases.
* Calculated global recovery and mortality rates.
* Compared COVID-19 impact across WHO regions.
* Analyzed relationships between confirmed, recovered, active, and death cases.

## Project Structure

├── covid_dashboard.ipynb
├── country_wise_latest.csv
├── README.md

## Conclusion

This project demonstrates data cleaning, exploratory data analysis (EDA), KPI generation, and data visualization using Python. It highlights practical skills in Pandas, Matplotlib, Seaborn, Plotly, and dashboard development.
