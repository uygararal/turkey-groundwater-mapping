\# 💧 Spatial Analysis of Groundwater Resources in Turkey (2026)

\*\*Türkiye Yeraltı Suyu Kaynakları, Akifer Havzaları ve Mekânsal Yoğunluk Analizi\*\*



This project maps and analyzes the spatial distribution of natural springs and water wells across Turkey alongside hydrogeological aquifer productivity basins using open-source GIS workflows.



\---



\## 🗺️ Map Series / Harita Serisi



\### 1. Groundwater Basins, Springs \& Wells (Akifer Havzaları, Kaynaklar ve Kuyular)

!\[Groundwater Basins](maps/en/01\_turkey\_groundwater\_aquifer\_basins\_en.png)



\### 2. Spatial Kernel Density Heatmap (Mekânsal Yoğunluk Analizi)

!\[Spatial Density](maps/en/02\_turkey\_groundwater\_density\_en.png)



\### 3. Province-Level Choropleth Distribution (İl Bazlı Dağılım)

!\[By Province](maps/en/03\_turkey\_groundwater\_by\_province\_en.png)



> 📂 \*\*Full High-Resolution Atlas (300 DPI PDF):\*\*

> - \[English Complete Map Series (PDF)](maps/en/00\_turkey\_groundwater\_en\_all.pdf)

> - \[Türkçe Tam Harita Serisi (PDF)](maps/tr/00\_turkiye\_yeralti\_sulari\_tr\_all.pdf)



\---



\## 📁 Repository Structure / Klasör Yapısı



```text

├── data/

│   ├── turkey\_aquifer\_basins.gpkg          # Clipped WHYMAP aquifer polygons for Turkey

│   ├── turkey\_groundwater\_by\_province.gpkg # Province-level spatial join point counts

│   └── turkey\_groundwater\_points.gpkg      # Cleaned OSM springs and water wells

├── maps/

│   ├── en/                                 # English 300 DPI PNGs \& PDFs

│   └── tr/                                 # Turkish 300 DPI PNGs \& PDFs

├── qgis/

│   ├── turkey\_dark\_theme\_template.qpt      # Reusable QGIS dark-theme print layout template

│   └── turkey\_groundwater\_project.qgz      # QGIS project file

└── README.md

```



\---



\## 🛠️ Methodology \& Data Sources

\* \*\*GIS Software:\*\* QGIS 3.44

\* \*\*Coordinate Reference System:\*\* EPSG:5254 (TUREF / TM30)

\* \*\*Hydrogeological Aquifers:\*\* \[WHYMAP / BGR](https://www.whymap.org/) (World-wide Hydrogeological Mapping and Assessment Programme)

\* \*\*Groundwater Points:\*\* \[OpenStreetMap (2026)](https://www.openstreetmap.org/) (`natural=spring`, `man\_made=water\_well`)

\* \*\*Administrative Boundaries:\*\* \[geoBoundaries](https://www.geoboundaries.org/) (ADM1)



\*Note: Higher point counts in urban and western regions partially reflect OpenStreetMap volunteer mapping density.\*



\---



\## 👤 Author

\*\*Uygar Aral\*\* — Geomatics Engineering Student, Kocaeli University

