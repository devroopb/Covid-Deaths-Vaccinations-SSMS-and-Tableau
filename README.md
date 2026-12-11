# COVID-19 Data Exploration & Tableau Dashboard

A data exploration and visualisation project analysing global COVID-19 deaths, vaccinations, and infection rates using Microsoft SQL Server and Tableau.

**Tools:** Microsoft SQL Server Management Studio 18 · SQL · Microsoft Excel · Tableau

## Project Overview

This project explores global COVID-19 data using death and vaccination datasets sourced from [Our World in Data](https://ourworldindata.org/covid-deaths).

The project is divided into two stages:

1. **SQL Data Exploration:** Querying and transforming the datasets using Microsoft SQL Server.
2. **Tableau Visualisation:** Using the results of the SQL analysis to build interactive data visualisations.

## Part 1: SQL Data Exploration

The COVID-19 deaths and vaccinations datasets were prepared using Microsoft Excel and imported into SQL Server.

The SQL analysis uses:

- Joins
- Common Table Expressions (CTEs)
- Temporary tables
- Window functions
- Aggregate functions
- Data type conversions
- Views

The queries explore relationships between COVID-19 cases, deaths, vaccinations, and population figures.

The results are organised into four tables for use in Tableau.

## Part 2: Tableau Visualisation

The SQL query results are used to create Tableau visualisations covering:

- Global death percentage.
- Death counts by continent.
- Global infection percentage by country.
- Population infected over time.

**Interactive Dashboard:** [View the COVID-19 Analysis Dashboard on Tableau Public](https://public.tableau.com/app/profile/devroop.banerjee/viz/PortfolioProject-COVIDAnalysis/Dashboard1)

## Technologies

| Technology | Application |
|---|---|
| Microsoft SQL Server Management Studio 18 | SQL development and data exploration |
| SQL | Data querying and transformation |
| Microsoft Excel | Dataset preparation |
| Tableau | Data visualisation and dashboards |

## Repository Contents

| File | Description |
|---|---|
| `CovidDeaths.xlsx` | COVID-19 deaths dataset |
| `CovidVaccinations.xlsx` | COVID-19 vaccinations dataset |
| `CovidDeathsVaccinationsPortfolioProject.sql` | SQL exploration and transformation queries |
| `Tableau Table 1.xlsx` | First Tableau data table |
| `Tableau Table 2.xlsx` | Second Tableau data table |
| `Tableau Table 3.xlsx` | Third Tableau data table |
| `Tableau Table 4.xlsx` | Fourth Tableau data table |
| `TablueaDashboardLink.txt` | Tableau dashboard link |

---

**Author:** Devroop Banerjee

**Repository:** [COVID-19 Data Exploration & Tableau](https://github.com/devroopb/Covid-Deaths-Vaccinations-SSMS-and-Tableau)
