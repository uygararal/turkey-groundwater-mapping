# 💧 Spatial Analysis of Groundwater Resources in Turkey (2026)
**Türkiye Yeraltı Suyu Kaynakları, Akifer Havzaları ve Mekânsal Yoğunluk Analizi**

This project maps and analyzes the spatial distribution of natural springs and water wells across Turkey alongside hydrogeological aquifer productivity basins using open-source GIS workflows.

---

## 🗺️ Map Series / Harita Serisi

### 1. Groundwater Basins, Springs & Wells (Akifer Havzaları, Kaynaklar ve Kuyular)
![Groundwater Basins](maps/en/01_turkey_groundwater_aquifer_basins_en.png)

### 2. Spatial Kernel Density Heatmap (Mekânsal Yoğunluk Analizi)
![Spatial Density](maps/en/02_turkey_groundwater_density_en.png)

### 3. Province-Level Choropleth Distribution (İl Bazlı Dağılım)
![By Province](maps/en/03_turkey_groundwater_by_province_en.png)

> 📂 **Full High-Resolution Atlas (300 DPI PDF):**
> - [English Complete Map Series (PDF)](maps/en/00_turkey_groundwater_en_all.pdf)
> - [Türkçe Tam Harita Serisi (PDF)](maps/tr/00_turkiye_yeralti_sulari_tr_all.pdf)

---

## 📁 Repository Structure / Klasör Yapısı

```text
├── data/
│   ├── turkey_aquifer_basins.gpkg          # Clipped WHYMAP aquifer polygons for Turkey
│   ├── turkey_groundwater_by_province.gpkg # Province-level spatial join point counts
│   └── turkey_groundwater_points.gpkg      # Cleaned OSM springs and water wells
├── maps/
│   ├── en/                                 # English 300 DPI PNGs & PDFs
│   └── tr/                                 # Turkish 300 DPI PNGs & PDFs
├── qgis/
│   ├── turkey_dark_theme_template.qpt      # Reusable QGIS dark-theme print layout template
│   └── turkey_groundwater_project.qgz      # QGIS project file
└── README.md
```

---

## 🛠️ Methodology & Data Sources
* **GIS Software:** QGIS 3.44
* **Coordinate Reference System:** EPSG:5254 (TUREF / TM30)
* **Hydrogeological Aquifers:** [WHYMAP / BGR](https://www.whymap.org/) (World-wide Hydrogeological Mapping and Assessment Programme)
* **Groundwater Points:** [OpenStreetMap (2026)](https://www.openstreetmap.org/) (`natural=spring`, `man_made=water_well`)
* **Administrative Boundaries:** [geoBoundaries](https://www.geoboundaries.org/) (ADM1)

*Note: Higher point counts in urban and western regions partially reflect OpenStreetMap volunteer mapping density.*

---

## 👤 Author
**Uygar Aral** — Geomatics Engineering Student, Kocaeli University
