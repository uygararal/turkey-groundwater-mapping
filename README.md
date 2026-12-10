# 💧 Spatial Analysis of Groundwater Resources in Turkey (2026) / Türkiye Yeraltı Suyu Kaynaklarının Mekânsal Analizi (2026)

[English](#english) | [Türkçe](#türkçe)

---

## English

A thematic cartography and spatial data visualization series analyzing **groundwater resources, hydrogeological aquifer basins, and point density across Turkey (2026)** using OpenStreetMap, WHYMAP, and QGIS.

### 🗺️ Maps Overview

#### 1. Groundwater Basins, Springs & Wells
Spatial distribution of recorded natural springs and water wells overlaid on hydrogeological aquifer productivity basins.

![Groundwater Basins, Springs & Wells](maps/en/01_turkey_groundwater_aquifer_basins_en.png)

#### 2. Spatial Kernel Density Heatmap
Kernel density estimation highlighting regional clusters and spatial concentration of mapped groundwater points across Turkey.

![Spatial Kernel Density Heatmap](maps/en/02_turkey_groundwater_density_en.png)

#### 3. Province-Level Choropleth Distribution
Total number of recorded springs and water wells per administrative province classified using Natural Breaks (Jenks).

![Province-Level Choropleth Distribution](maps/en/03_turkey_groundwater_by_province_en.png)

> **Complete High-Resolution Atlas (300 DPI PDF):** [Download Full English Map Series (`00_turkey_groundwater_en_all.pdf`)](maps/en/00_turkey_groundwater_en_all.pdf)

### 📁 Repository Structure

```text
turkey-groundwater-mapping/
├── data/
│   ├── turkey_aquifer_basins.gpkg          # Clipped WHYMAP hydrogeological aquifer polygons for Turkey
│   ├── turkey_groundwater_by_province.gpkg # Province-level spatial join point counts (ADM1)
│   └── turkey_groundwater_points.gpkg      # Cleaned OpenStreetMap springs and water wells
├── maps/
│   ├── en/                                 # English 300 DPI exports (PNG, PDF, and combined atlas)
│   └── tr/                                 # Turkish 300 DPI exports (PNG, PDF, and combined atlas)
├── qgis/
│   ├── turkey_dark_theme_template.qpt      # Reusable QGIS dark-theme print layout template
│   └── turkey_groundwater_project.qgz      # QGIS project file
├── LICENSE                                 # MIT License
└── README.md
```

### 🛠️ Data Sources & Methodology

* **Hydrogeological Aquifers:** [WHYMAP / BGR](https://www.whymap.org/) — World-wide Hydrogeological Mapping and Assessment Programme (`whymap_GW_aquifers_v1_poly`).
* **Groundwater Points:** [OpenStreetMap (2026)](https://www.openstreetmap.org/) — Extracted features tagged with `natural=spring` and `man_made=water_well`.
* **Administrative Boundaries:** [geoBoundaries](https://www.geoboundaries.org/) — Turkey Provincial Boundaries (`TUR-ADM1`).
* **Coordinate Reference System:** TUREF / TM30 (**EPSG:5254**) for accurate metric distance and kernel density calculations across Turkey.
* **GIS Software:** [QGIS](https://qgis.org/) (3.44).

*Note: Higher point counts in urban and western regions partially reflect OpenStreetMap volunteer mapping density rather than solely physical hydrogeological abundance.*

---

## Türkçe

OpenStreetMap, WHYMAP ve QGIS kullanılarak **Türkiye genelindeki yeraltı suyu kaynaklarını, hidrojeolojik akifer havzalarını ve mekânsal yoğunluk dağılımını (2026)** inceleyen tematik kartografya ve mekânsal veri görselleştirme serisi.

### 🗺️ Haritalara Genel Bakış

#### 1. Akifer Havzaları, Doğal Kaynaklar ve Su Kuyuları
Hidrojeolojik akifer verimlilik havzaları üzerinde kayıtlı doğal su kaynakları ve su kuyularının mekânsal dağılımı.

![Akifer Havzaları, Kaynaklar ve Kuyular](maps/tr/01_turkiye_yeralti_sulari_akifer_havzalari_tr.png)

#### 2. Mekânsal Yoğunluk Analizi (Isı Haritası)
Türkiye genelinde haritalanmış yeraltı suyu noktalarının bölgesel kümelenmelerini ve yoğunluk odaklarını gösteren çekirdek yoğunluk (kernel density) analizi.

![Mekânsal Yoğunluk Analizi](maps/tr/02_turkiye_yeralti_sulari_yogunluk_tr.png)

#### 3. İl Bazlı Koroplet Dağılımı
İdari il sınırları düzeyinde toplam kayıtlı kaynak ve kuyu sayısının Doğal Kırılmalar (Jenks) yöntemiyle sınıflandırılmış dağılımı.

![İl Bazlı Koroplet Dağılımı](maps/tr/03_turkiye_yeralti_sulari_il_bazli_tr.png)

> **Tam Yüksek Çözünürlüklü Atlas (300 DPI PDF):** [Türkçe Tam Harita Serisini İndir (`00_turkiye_yeralti_sulari_tr_all.pdf`)](maps/tr/00_turkiye_yeralti_sulari_tr_all.pdf)

### 📁 Depo Yapısı

```text
turkey-groundwater-mapping/
├── data/
│   ├── turkey_aquifer_basins.gpkg          # Türkiye sınırlarına göre kırpılmış WHYMAP akifer poligonları
│   ├── turkey_groundwater_by_province.gpkg # İl bazında mekânsal birleştirme ile hesaplanan nokta sayıları
│   └── turkey_groundwater_points.gpkg      # Temizlenmiş OpenStreetMap doğal kaynak ve su kuyusu verileri
├── maps/
│   ├── en/                                 # İngilizce 300 DPI çıktılar (PNG, PDF ve birleştirilmiş atlas)
│   └── tr/                                 # Türkçe 300 DPI çıktılar (PNG, PDF ve birleştirilmiş atlas)
├── qgis/
│   ├── turkey_dark_theme_template.qpt      # Yeniden kullanılabilir QGIS koyu tema çıktı düzeni şablonu
│   └── turkey_groundwater_project.qgz      # QGIS proje dosyası
├── LICENSE                                 # MIT Lisansı
└── README.md
```

### 🛠️ Veri Kaynakları ve Metodoloji

* **Hidrojeolojik Akiferler:** [WHYMAP / BGR](https://www.whymap.org/) — Dünya Çapında Hidrojeolojik Haritalama ve Değerlendirme Programı (`whymap_GW_aquifers_v1_poly`).
* **Yeraltı Suyu Noktaları:** [OpenStreetMap (2026)](https://www.openstreetmap.org/) — `natural=spring` ve `man_made=water_well` etiketleriyle çıkarılan noktalar.
* **İdari Sınırlar:** [geoBoundaries](https://www.geoboundaries.org/) — Türkiye İl İdari Sınırları (`TUR-ADM1`).
* **Koordinat Referans Sistemi:** Türkiye genelinde doğru metrik mesafe ve çekirdek yoğunluk hesaplamaları için TUREF / TM30 (**EPSG:5254**).
* **CBS Yazılımı:** [QGIS](https://qgis.org/) (3.44).

*Not: Kentsel alanlarda ve batı bölgelerinde gözlenen yüksek kayıt sayıları, yalnızca fiziksel yeraltı suyu zenginliğini değil aynı zamanda OpenStreetMap gönüllü haritalama yoğunluğunu da yansıtmaktadır.*

---

## Author / Yazar

**Uygar Aral** — Geomatics Engineering Student, Kocaeli University / Harita Mühendisliği Öğrencisi, Kocaeli Üniversitesi  

* **Portfolio:** [uygararal.github.io](https://uygararal.github.io)
* **Email:** [uygar.aral@proton.me](mailto:uygar.aral@proton.me)
* **Bluesky:** [@uygararal.bsky.social](https://bsky.app/profile/uygararal.bsky.social)
* **Reddit:** [u/Separate_Working5961](https://www.reddit.com/user/Separate_Working5961/)
* **Lemmy:** [@General_Kenobi@lemmy.world](https://lemmy.world/u/General_Kenobi)
