<div align="center">

# 🗽 DSNY 311 Service Requests in New York City, 2025

**When do New Yorkers report sanitation problems, where do those reports concentrate, and does a tract's income, housing density or borough matter once population is taken into account?**

[![Website](https://img.shields.io/badge/Website-Live-0b5d43?style=for-the-badge&logo=githubpages&logoColor=white)](https://feigelelechtchiner.github.io/uda-dsny-311/)
[![Map](https://img.shields.io/badge/Interactive-Map-f28c28?style=for-the-badge&logo=leaflet&logoColor=white)](https://feigelelechtchiner.github.io/uda-dsny-311/map.html)
[![Notebook](https://img.shields.io/badge/Read-Notebook-13866a?style=for-the-badge&logo=jupyter&logoColor=white)](https://feigelelechtchiner.github.io/uda-dsny-311/UDA_Final_DSNY_311_Clean.html)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Quarto](https://img.shields.io/badge/Built%20with-Quarto-75AADB?logo=quarto&logoColor=white)
![Folium](https://img.shields.io/badge/Maps-Folium-77B829?logo=leaflet&logoColor=white)
![Plotly](https://img.shields.io/badge/Charts-Plotly-3F4F75?logo=plotly&logoColor=white)

<a href="https://feigelelechtchiner.github.io/uda-dsny-311/map.html">
  <img src="images/map_preview.png" alt="Heat map of Dirty Condition 311 requests in New York City, 2025" width="85%">
</a>

</div>

---

## 📌 About

This project looks at every 311 service request routed to the NYC Department of Sanitation (DSNY) in 2025 (**326,780 requests**) and asks **when** New Yorkers report sanitation problems, **where** those reports concentrate, and whether the number of requests in a census tract is related to **median household income**, **housing density** and **borough** once the tract's **population** is taken into account.

Requests are joined to 2,324 census tracts and analysed with time-series charts (Plotly), a log-linear ANCOVA with interaction tests and outlier checks (statsmodels), and interactive maps (Folium).

## 🗂️ Folder structure

```
uda-dsny-311/
├── _quarto.yml                      # website settings: navbar, themes, footer
├── index.qmd                        # home page
├── map.qmd                          # full-width map page
├── styles.scss                      # custom colors and layout
├── UDA_Final_DSNY_311_Clean.ipynb   # the analysis notebook
├── dirty_condition_heatmap.html     # saved Folium heat map
├── images/
│   └── map_preview.png              # preview image for the home page and README
├── requirements.txt                 # Python packages
├── .gitignore
├── README.md
└── docs/                            # rendered website (served by GitHub Pages)
```

## 🚀 Run it yourself

```bash
# 1. Clone
git clone https://github.com/feigelelechtchiner/uda-dsny-311.git
cd uda-dsny-311

# 2. Install the packages
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Run the notebook (set the data file paths at the top first)
jupyter lab UDA_Final_DSNY_311_Clean.ipynb

# 4. Rebuild the website into docs/
quarto render
```

To publish, push to GitHub, then go to **Settings → Pages** and choose **Deploy from a branch → `main` → `/docs`**.

## 📊 Data sources

| Dataset | Source | Used for |
|---|---|---|
| 311 Service Requests, 2020 to Present | [NYC Open Data](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9), filtered to Agency = DSNY, created 1 Jan – 31 Dec 2025 | All 326,780 requests: timing, complaint type and location |
| NYC Census Tracts 2016–2020 (shapefile) | U.S. Census Bureau tract boundaries joined with ACS 5-year estimates | Population, median household income, housing units, commute mode, race and education |

## 🙏 Credits

- **Author:** Feigele Lechtchiner, Urban Data Analytics final project, Fall 2026
- **Data:** NYC Open Data (NYC 311 / DSNY) and the U.S. Census Bureau American Community Survey
- **Tools:** [pandas](https://pandas.pydata.org/), [GeoPandas](https://geopandas.org/), [statsmodels](https://www.statsmodels.org/), [Plotly](https://plotly.com/python/), [Folium](https://python-visualization.github.io/folium/) and [Quarto](https://quarto.org/)
- **Basemap:** Esri World Gray Canvas
