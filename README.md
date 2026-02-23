# Power BI Sales Analytics Portfolio

Recruiter-ready Power BI project showcasing end-to-end analytics delivery: data cleaning, modeling, DAX, and interactive dashboard design.

## Project Snapshot

- Project type: Data Visualization and BI Engineering
- Tooling: Power BI Desktop, Power Query (M), DAX
- Scope: Multi-country sales analytics, drilldowns, scenario simulation, and customer analysis
- Deliverables: `.pbix` file, presentation deck, static dashboard PNGs, extracted Power Query and DAX documentation

## Business Context

This project migrates reporting from a legacy system to a modern Power BI stack for a global business with three subsidiaries (Canada, France, Germany) and split CRM sources.

Core objectives:

- Reproduce and improve baseline executive reporting
- Enable country and product-level drillthrough analysis
- Add a what-if simulation report for quota/target planning
- Introduce a customer behavior view for segmentation-ready insights

## Dashboard Pages

### 1) Executive Overview

![Executive Overview](docs/screenshots/a3-slide-07.png)

### 2) Year Drilldown

![Year Drilldown](docs/screenshots/a3-slide-08.png)

### 3) Country Drilldown

![Country Drilldown](docs/screenshots/a3-slide-09.png)

### 4) Product View

![Product View](docs/screenshots/a3-slide-10.png)

### 5) What-if Simulation

![Simulation](docs/screenshots/a3-slide-11.png)

### 6) Customer Analysis

![Customer Analysis](docs/screenshots/a3-slide-16.png)

Full image gallery: [`docs/dashboard-gallery.md`](docs/dashboard-gallery.md)

## Data Engineering and Modeling Highlights

- Built/cleaned a category hierarchy with explicit `Other` handling and governance-ready structure
- Standardized keys across category, subcategory, product, customer, city, and country tables
- Corrected and normalized date fields to support reliable time intelligence
- Encoded and merged binary country flags for report visuals
- Implemented model relationships for country, product, customer, and time drill paths

Power Query extraction:

- [`docs/power-query/A2_power_query_steps.md`](docs/power-query/A2_power_query_steps.md)
- [`docs/power-query/A2_power_query_raw.csv`](docs/power-query/A2_power_query_raw.csv)

DAX/model extraction:

- [`docs/dax/A2_dax_measures.md`](docs/dax/A2_dax_measures.md)
- [`docs/dax/A2_dax_measures.csv`](docs/dax/A2_dax_measures.csv)
- [`docs/dax/A2_relationships.csv`](docs/dax/A2_relationships.csv)

## Portfolio Value

This project demonstrates:

- BI problem framing and KPI design
- Data transformation quality in Power Query (M)
- Semantic modeling and DAX measure design
- Executive storytelling through dashboard UX
- Scenario analysis with parameter-driven simulation

## Repository Contents

- Power BI file: [`powerbi/A2.pbix`](powerbi/A2.pbix)
- Presentation: [`docs/presentation/A3-Group-2-Presentation.pdf`](docs/presentation/A3-Group-2-Presentation.pdf)
- Insights summary: [`docs/insights.md`](docs/insights.md)
- Dashboard screenshots: [`docs/screenshots/`](docs/screenshots/)

## How to Review Quickly

1. Open [`README.md`](README.md) for project context and featured visuals.
2. Scan [`docs/insights.md`](docs/insights.md) for business takeaways and implementation notes.
3. Open [`powerbi/A2.pbix`](powerbi/A2.pbix) in Power BI Desktop for full interactivity.

## Notes

- This repository intentionally uses static images for public portfolio viewing (no live embed link).
- Some data source paths in the PBIX may reference private course storage and may not refresh externally.
