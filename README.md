# AreaGuard

**AI-Based Area-Specific Human & Environmental Threat Prediction and Advisory System**

AreaGuard is a Machine Learning project focused on estimating potential environmental and geographical risks for selected locations using real-world geographical, environmental, and historical data.

The initial research direction focuses on **Kerala landslide susceptibility mapping**, using historical landslide inventory data and geographical terrain information. The project aims to develop a data-driven system that can help identify potentially vulnerable areas and communicate risk insights through an interactive dashboard and area-specific advisories.

> **Current Status:** Data collection, exploratory analysis, interactive dashboard development, and Digital Elevation Model (DEM) coverage validation have been completed. Terrain feature extraction and Machine Learning model development are planned for future development.

---

## Problem Statement

Environmental hazards such as landslides can cause significant damage to human life, infrastructure, and natural resources. Their occurrence is influenced by several geographical and environmental factors that vary across locations.

AreaGuard aims to address the need for localized environmental risk awareness by combining historical hazard records with geographical and environmental datasets. The proposed system will use Machine Learning to estimate area-specific susceptibility and present meaningful insights through an interactive visualization platform.

---

## Project Objectives

- Collect reliable geographical, environmental, and historical datasets.
- Validate and preprocess the collected datasets.
- Perform Exploratory Data Analysis (EDA) to identify meaningful patterns.
- Extract relevant geographical and terrain features.
- Identify and define suitable environmental risk categories.
- Develop and evaluate Machine Learning models.
- Estimate potential risk levels for selected geographical areas.
- Present analytical results through an interactive dashboard.
- Generate understandable, area-specific risk advisories.

---

## Current Research Focus

### Kerala Landslide Susceptibility Mapping

The initial implementation focuses on understanding historical landslide occurrences in Kerala and investigating the geographical and terrain factors associated with them.

### Datasets

**1. Kerala Landslide Inventory 2018**

- Format: Shapefile
- Records: 4,728 landslide locations
- Coordinate Reference System: EPSG:4326
- Attributes: 21 columns
- Purpose: Historical landslide analysis and geographical reference.

**2. Copernicus DEM GLO-90**

- Source: [Copernicus DEM](https://copernicus-dem-90m.s3.eu-central-1.amazonaws.com/)
- Format: GeoTIFF
- Coordinate Reference System: EPSG:4326
- Nominal resolution: Approximately 90 metres
- Tiles acquired: 8
- Validated coverage: 4,728 out of 4,728 landslide locations (100%).

The DEM dataset will support future extraction of terrain features such as elevation, slope, and aspect.

Raw datasets are stored locally and excluded from Git where appropriate due to their size. Dataset source and validation information are documented within the repository.

---

## System Workflow

The proposed AreaGuard workflow consists of:

1. **Data Collection** — Acquire geographical, environmental, and historical datasets.
2. **Data Validation** — Verify data quality, completeness, and consistency.
3. **Data Preprocessing** — Clean and prepare datasets for analysis.
4. **Exploratory Data Analysis** — Identify distributions, relationships, and geographical patterns.
5. **Feature Engineering** — Extract meaningful terrain and environmental features.
6. **Risk Category Definition** — Establish suitable categories based on validated data.
7. **Model Development** — Train and evaluate appropriate Machine Learning algorithms.
8. **Risk Estimation** — Estimate susceptibility for selected geographical areas.
9. **Visualization and Advisory** — Present results through an interactive dashboard and understandable advisories.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | pandas, NumPy |
| Geospatial Processing | GeoPandas, Rasterio |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | scikit-learn |
| Interactive Maps | Leaflet |
| Frontend | HTML, CSS, JavaScript |
| Backend / Dashboard Server | Python |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |
| Documentation | Markdown |

---

## Project Structure

```text
AreaGuard/
│
├── data/
│   ├── raw/
│   │   ├── kerala_landslide_2018/
│   │   └── dem/
│   │       ├── copernicus/
│   │       └── README.md
│   └── processed/
│
├── notebooks/
│
├── src/
│   ├── inspect_dataset.py
│   ├── eda.py
│   ├── extract_terrain_features.py
│   └── dashboard_server.py
│
├── web/
│   ├── index.html
│   ├── styles.css
│   └── app.js
│
├── docs/
│
├── reports/
│   └── figures/
│
├── models/
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
