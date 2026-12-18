# Quarto website files for uda-dsny-311

## Files

1. ### _quarto.yml

````yaml
project:
  type: website
  output-dir: docs
  render:
    - index.qmd
    - map.qmd
    - UDA_Final_DSNY_311_Clean.ipynb
  resources:
    - dirty_condition_heatmap.html
    - images/

website:
  title: "DSNY 311 Requests, 2025"
  description: "When, where and why New Yorkers report sanitation problems: 326,780 DSNY 311 requests in 2025."
  site-url: "https://YOUR-USERNAME.github.io/uda-dsny-311/"
  repo-url: "https://github.com/YOUR-USERNAME/uda-dsny-311"
  page-navigation: true
  back-to-top-navigation: true
  navbar:
    background: primary
    left:
      - href: index.qmd
        text: '<i class="bi bi-house-door-fill"></i> Home'
      - href: map.qmd
        text: '<i class="bi bi-map-fill"></i> Map'
      - href: UDA_Final_DSNY_311_Clean.ipynb
        text: '<i class="bi bi-journal-code"></i> Notebook'
    right:
      - icon: github
        href: "https://github.com/YOUR-USERNAME/uda-dsny-311"
        aria-label: "GitHub repository"
  page-footer:
    left: |
      Data: [311 Service Requests, 2020 to Present](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9) (NYC Open Data) ·
      NYC Census Tracts 2016–2020 joined with ACS 5-year estimates (U.S. Census Bureau)
    right: |
      © 2026 Feigele Lechtchiner · Built with [Quarto](https://quarto.org/)

format:
  html:
    theme:
      light: [flatly, styles.scss]
      dark: [darkly, styles.scss]
    toc: true
    smooth-scroll: true
    link-external-newwindow: true
    code-copy: true
````

2. ### index.qmd

````markdown
---
pagetitle: "DSNY 311 Service Requests in New York City, 2025"
toc: false
page-layout: full
---

```{=html}
<section class="hero">
  <div class="hero-inner">
    <p class="hero-kicker"><i class="bi bi-trash3-fill"></i> Urban Data Analytics · Final Project</p>
    <h1 class="hero-title">DSNY 311 Service Requests in New York City, 2025</h1>
    <p class="hero-lead">
      This project looks at every 311 service request routed to the NYC Department of Sanitation (DSNY)
      in 2025 (<strong>326,780 requests</strong>) and asks when New Yorkers report sanitation problems,
      where those reports concentrate, and whether the number of requests in a census tract is related
      to median household income, housing density and borough once the tract's population is taken into account.
    </p>
    <div class="hero-buttons">
      <a class="btn btn-hero-primary btn-lg" href="map.html"><i class="bi bi-map-fill"></i> Open the map</a>
      <a class="btn btn-hero-outline btn-lg" href="UDA_Final_DSNY_311_Clean.html"><i class="bi bi-journal-code"></i> Read the notebook</a>
    </div>
    <p class="hero-byline">by Feigele Lechtchiner</p>
  </div>
</section>

<div class="feature-grid">
  <div class="feature-card">
    <div class="feature-icon"><i class="bi bi-clock-history"></i></div>
    <h3>When</h3>
    <p>Monthly, hourly and weekday patterns of the top complaint types. Dirty Condition reports peak in summer and on weekday mornings.</p>
  </div>
  <div class="feature-card">
    <div class="feature-icon"><i class="bi bi-geo-alt-fill"></i></div>
    <h3>Where</h3>
    <p>Requests joined to 2,324 census tracts and shown on interactive Folium maps: a heat map, tract choropleths and a bivariate map.</p>
  </div>
  <div class="feature-card">
    <div class="feature-icon"><i class="bi bi-bar-chart-line-fill"></i></div>
    <h3>Why</h3>
    <p>A log-linear ANCOVA tests income, housing density and borough while controlling for population, with interaction and outlier checks.</p>
  </div>
</div>
```

## <i class="bi bi-image"></i> Preview

<a href="map.html" class="preview-link">
  <img src="images/map_preview.png" class="preview-img" alt="Heat map of Dirty Condition 311 requests in New York City, 2025">
</a>

<p class="preview-caption">Heat map of the 61,047 Dirty Condition requests made in 2025. Click the image to open the interactive map.</p>

## <i class="bi bi-lightbulb-fill"></i> What you will learn

- **When** sanitation problems get reported: seasonal, weekday and hour-of-day patterns for the five largest DSNY complaint types.
- **Where** reports concentrate, from a citywide heat map down to individual census tracts.
- **How income, housing density and borough relate** to the number of requests in a tract once population is accounted for, using ANCOVA.
- **Whether the relationship differs by borough**, tested with interaction terms, and whether outliers change the conclusions.
- **How to build the analysis** in Python with pandas, GeoPandas, statsmodels, Plotly and Folium.

## <i class="bi bi-database-fill"></i> Data

| Dataset | Source | Used for |
|---|---|---|
| 311 Service Requests, 2020 to Present | [NYC Open Data](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9), filtered to Agency = DSNY, created 1 Jan – 31 Dec 2025 | All 326,780 requests: timing, complaint type and location |
| NYC Census Tracts 2016–2020 (shapefile) | U.S. Census Bureau tract boundaries joined with ACS 5-year estimates | Tract population, median household income, housing units, commute mode, race and education |

## <i class="bi bi-terminal-fill"></i> Run it yourself

1. **Clone the repository**

   ```bash
   git clone https://github.com/YOUR-USERNAME/uda-dsny-311.git
   cd uda-dsny-311
   ```

2. **Create an environment and install the packages**

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Download the data** from NYC Open Data (DSNY requests for 2025) and the census tract shapefile, and set the file paths at the top of the notebook.

4. **Run the notebook** in Jupyter or VS Code:

   ```bash
   jupyter lab UDA_Final_DSNY_311_Clean.ipynb
   ```

5. **Rebuild the website** with [Quarto](https://quarto.org/docs/get-started/):

   ```bash
   quarto render
   ```

   The site is written to `docs/`, which GitHub Pages serves.
````

3. ### map.qmd

````markdown
---
title: "Dirty Condition heat map"
pagetitle: "Map"
toc: false
page-layout: full
---

<p class="map-help"><i class="bi bi-info-circle-fill"></i> Drag to pan and scroll (or use the + / − buttons) to zoom: brighter colors mean more Dirty Condition requests.
<a href="dirty_condition_heatmap.html" target="_blank" rel="noopener"><i class="bi bi-box-arrow-up-right"></i> Open the map in a new tab</a></p>

<iframe class="map-frame" src="dirty_condition_heatmap.html" title="Heat map of Dirty Condition 311 requests in New York City, 2025" loading="lazy" allowfullscreen></iframe>
````

4. ### styles.scss

````scss
/*-- scss:defaults --*/
// Sanitation palette: DSNY-style deep green with a safety-orange accent
$dsny-green:  #0b5d43;
$dsny-teal:   #13866a;
$dsny-orange: #f28c28;
$dsny-ink:    #10231c;

$primary:   $dsny-green !default;
$secondary: $dsny-orange !default;
$link-color: $dsny-teal !default;
$font-family-sans-serif: "Inter", "Segoe UI", system-ui, -apple-system, Roboto, "Helvetica Neue", Arial, sans-serif !default;

/*-- scss:rules --*/

// ---------- Hero ----------
.hero {
  position: relative;
  margin: 0 0 2.5rem;
  padding: 4.5rem 2rem 4rem;
  border-radius: 1.25rem;
  color: #fff;
  text-align: center;
  background:
    radial-gradient(circle at 15% 20%, rgba($dsny-orange, 0.35), transparent 45%),
    radial-gradient(circle at 85% 80%, rgba(#8dfae4, 0.18), transparent 50%),
    linear-gradient(135deg, $dsny-ink 0%, $dsny-green 55%, $dsny-teal 100%);
  box-shadow: 0 18px 40px rgba($dsny-ink, 0.25);
  overflow: hidden;
}
.hero-inner { max-width: 880px; margin: 0 auto; }
.hero-kicker {
  display: inline-block;
  padding: 0.3rem 0.9rem;
  margin-bottom: 1.2rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  font-size: 0.85rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}
.hero-title {
  font-weight: 800;
  font-size: clamp(2rem, 4.5vw, 3.2rem);
  line-height: 1.15;
  margin: 0 0 1.2rem;
  color: #fff;
  border: none;
}
.hero-lead { font-size: 1.12rem; line-height: 1.65; opacity: 0.92; }
.hero-lead strong { color: $dsny-orange; }
.hero-buttons {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.9rem;
  margin-top: 2rem;
}
.hero-byline { margin: 1.6rem 0 0; font-size: 0.95rem; opacity: 0.75; }

// ---------- Buttons ----------
.btn-hero-primary,
.btn-hero-outline {
  border-radius: 999px;
  padding: 0.75rem 1.6rem;
  font-weight: 600;
  transition: transform 0.15s ease, box-shadow 0.15s ease, background 0.15s ease;
  i { margin-right: 0.4rem; }
  &:hover { transform: translateY(-2px); }
}
.btn-hero-primary {
  background: $dsny-orange;
  border: 2px solid $dsny-orange;
  color: $dsny-ink;
  &:hover { background: lighten($dsny-orange, 8%); color: $dsny-ink; box-shadow: 0 8px 20px rgba($dsny-orange, 0.45); }
}
.btn-hero-outline {
  background: transparent;
  border: 2px solid rgba(255, 255, 255, 0.85);
  color: #fff;
  &:hover { background: #fff; color: $dsny-green; }
}

// ---------- Feature cards ----------
.feature-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
  margin: 0 0 2.5rem;
}
.feature-card {
  padding: 1.8rem 1.5rem;
  border-radius: 1rem;
  background: rgba($dsny-teal, 0.06);
  border: 1px solid rgba($dsny-teal, 0.18);
  border-top: 4px solid $dsny-orange;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  &:hover { transform: translateY(-4px); box-shadow: 0 12px 28px rgba($dsny-ink, 0.15); }
  h3 { margin-top: 0.8rem; font-weight: 700; }
  p { margin-bottom: 0; }
}
.feature-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 3rem;
  height: 3rem;
  border-radius: 0.8rem;
  font-size: 1.4rem;
  color: #fff;
  background: linear-gradient(135deg, $dsny-green, $dsny-teal);
}

// ---------- Section headings and preview ----------
h2 i.bi { color: $dsny-orange; margin-right: 0.35rem; }
.preview-img {
  width: 100%;
  border-radius: 1rem;
  box-shadow: 0 12px 30px rgba($dsny-ink, 0.2);
  transition: transform 0.2s ease;
  &:hover { transform: scale(1.01); }
}
.preview-caption { margin-top: 0.6rem; text-align: center; font-size: 0.9rem; opacity: 0.75; }

// ---------- Map page ----------
.map-help { margin-bottom: 0.8rem; i { color: $dsny-orange; } a { margin-left: 0.5rem; font-weight: 600; } }
.map-frame {
  display: block;
  width: 100%;
  height: calc(100vh - 220px);
  min-height: 480px;
  border: 0;
  border-radius: 0.75rem;
  box-shadow: 0 10px 28px rgba($dsny-ink, 0.2);
}

// ---------- Navbar and footer ----------
.navbar-nav .nav-link i.bi { margin-right: 0.3rem; }
.nav-footer { font-size: 0.85rem; }

// ---------- Dark mode tweaks ----------
.quarto-dark {
  .feature-card { background: rgba(255, 255, 255, 0.04); border-color: rgba(255, 255, 255, 0.12); border-top-color: $dsny-orange; }
  .hero { box-shadow: 0 18px 40px rgba(0, 0, 0, 0.5); }
}
````

5. ### README.md

````markdown
<div align="center">

# 🗽 DSNY 311 Service Requests in New York City, 2025

**When do New Yorkers report sanitation problems, where do those reports concentrate, and does a tract's income, housing density or borough matter once population is taken into account?**

[![Website](https://img.shields.io/badge/Website-Live-0b5d43?style=for-the-badge&logo=githubpages&logoColor=white)](https://YOUR-USERNAME.github.io/uda-dsny-311/)
[![Map](https://img.shields.io/badge/Interactive-Map-f28c28?style=for-the-badge&logo=leaflet&logoColor=white)](https://YOUR-USERNAME.github.io/uda-dsny-311/map.html)
[![Notebook](https://img.shields.io/badge/Read-Notebook-13866a?style=for-the-badge&logo=jupyter&logoColor=white)](https://YOUR-USERNAME.github.io/uda-dsny-311/UDA_Final_DSNY_311_Clean.html)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Quarto](https://img.shields.io/badge/Built%20with-Quarto-75AADB?logo=quarto&logoColor=white)
![Folium](https://img.shields.io/badge/Maps-Folium-77B829?logo=leaflet&logoColor=white)
![Plotly](https://img.shields.io/badge/Charts-Plotly-3F4F75?logo=plotly&logoColor=white)

<a href="https://YOUR-USERNAME.github.io/uda-dsny-311/map.html">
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
git clone https://github.com/YOUR-USERNAME/uda-dsny-311.git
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
````

6. ### requirements.txt

````text
# Data handling
numpy
pandas

# Spatial data
geopandas
shapely

# Charts
matplotlib
seaborn
plotly

# Interactive maps
folium
xyzservices

# Statistics
statsmodels
scipy

# Running the notebook and rendering with Quarto
jupyter
nbformat
````

7. ### .gitignore

````text
# ---- Quarto ----
/.quarto/
# (docs/ is NOT ignored: GitHub Pages serves the site from it)

# ---- Jupyter ----
.ipynb_checkpoints/
*/.ipynb_checkpoints/*
.jupyter/

# ---- Python ----
__pycache__/
*.py[cod]
*$py.class
.venv/
venv/
env/
.env
*.egg-info/
.pytest_cache/

# ---- OS and editors ----
.DS_Store
._*
Thumbs.db
desktop.ini
.vscode/
.idea/
*.swp

**/*.quarto_ipynb
````

8. ### Raw cell header for the notebook

In Jupyter, add a new cell at the very top, change its type to **Raw**, and paste:

````yaml
---
title: "DSNY 311 Service Requests in New York City, 2025"
subtitle: "Urban events and neighborhood socioeconomic context"
author: "Feigele Lechtchiner"
format:
  html:
    toc: true
    toc-depth: 3
    toc-location: left
    toc-title: "Contents"
    code-fold: true
    code-summary: "Show the code"
    code-tools: true
    page-layout: full
---
````

## Folder tree

```
uda-dsny-311/
├── _quarto.yml
├── index.qmd
├── map.qmd
├── styles.scss
├── README.md
├── requirements.txt
├── .gitignore
├── UDA_Final_DSNY_311_Clean.ipynb
├── dirty_condition_heatmap.html
├── images/
│   └── map_preview.png
└── docs/                          ← created by `quarto render`; commit it
    ├── index.html
    ├── map.html
    ├── UDA_Final_DSNY_311_Clean.html
    ├── dirty_condition_heatmap.html
    ├── images/map_preview.png
    ├── search.json
    └── site_libs/
```

`/.quarto/` is also created by Quarto but is ignored by `.gitignore`.

## Where to replace YOUR-USERNAME (9 places)

| File | Line | What |
|---|---|---|
| `_quarto.yml` | 15 | `site-url` |
| `_quarto.yml` | 16 | `repo-url` |
| `_quarto.yml` | 30 | navbar GitHub icon link |
| `index.qmd` | 73 | `git clone` command |
| `README.md` | 7 | Website badge link |
| `README.md` | 8 | Map badge link |
| `README.md` | 9 | Notebook badge link |
| `README.md` | 16 | preview image link |
| `README.md` | 52 | `git clone` command |

Tip: in VS Code use Find in Files (Ctrl/Cmd + Shift + F), search `YOUR-USERNAME` and Replace All.

## Publish

1. `quarto render`
2. Commit and push everything, including `docs/`.
3. On GitHub: Settings → Pages → Deploy from a branch → `main` → `/docs` → Save.
