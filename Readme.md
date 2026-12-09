<div align="center">

<!-- Header Banner / Title -->
# 🌊 Flood Susceptibility & Risk Mapping
### **District Upper Chitral, Khyber Pakhtunkhwa, Pakistan**

<!-- Aesthetic Shields.io Badges -->
[![Methodology](https://img.shields.io/badge/Methodology-AHP--MCDA-2b5876?style=for-the-badge&logo=diagramsdotnet&logoColor=white)](#-methodology--workflow)
[![GIS & Remote Sensing](https://img.shields.io/badge/Tools-GIS_%26_Remote_Sensing-11998e?style=for-the-badge&logo=qgis&logoColor=white)](#-conditioning-factors)
[![Study Area](https://img.shields.io/badge/Analyzed_Area-3%2C014.8_km²-4e4376?style=for-the-badge&logo=googleearth&logoColor=white)](#-key-findings--risk-statistics)
[![Status](https://img.shields.io/badge/Validation-Historical_Overlay-e65c00?style=for-the-badge&logo=checkmarx&logoColor=white)](#-methodology--workflow)

*A multi-criteria spatial decision analysis integrating hydrological, topographical, and environmental remote sensing parameters to delineate flood-prone zones in the Hindu Kush mountain range.*

---

[Overview](#-project-overview) • [Risk Statistics](#-key-findings--risk-statistics) • [Methodology](#-methodology--workflow) • [Conditioning Factors](#-conditioning-factors) • [Repository Structure](#-repository-structure)

</div>

<br>

## 📌 Project Overview

> **Background:** High-mountain valleys in **District Upper Chitral** face severe vulnerability to flash floods and Glacial Lake Outburst Floods (GLOFs) driven by steep terrain, intense summer precipitation, and rapid snow/glacial melt.

This project leverages **Geographic Information Systems (GIS)** and **Multi-Criteria Decision Analysis (MCDA)** powered by the **Analytical Hierarchy Process (AHP)** to evaluate and map spatial flood susceptibility. By synthesizing **nine key geo-environmental conditioning factors**, the resulting susceptibility model provides actionable spatial intelligence for disaster risk reduction, infrastructure resilience, and regional land-use planning.

<br>

## 🗺️ Final Flood Risk Map

<div align="center">
  <img src="Flood%20Risk%20Map.jpg" alt="Flood Risk Map of District Upper Chitral" width="90%" style="border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">
  <p><em>Spatial distribution of flood susceptibility across District Upper Chitral (Mastuj, Booni, Reshun, Kosht, and surrounding valleys).</em></p>
</div>

<br>

## 📊 Key Findings & Risk Statistics

The spatial assessment covers **$3,014.8\text{ km}^2$** across the river corridors and populated valleys of Upper Chitral (excluding permanent high-altitude glaciated zones).

| Risk Classification | Visual Indicator | Area ($\text{km}^2$) | Area Share ($\%$) | Spatial Distribution & Exposure |
| :--- | :---: | :---: | :---: | :--- |
| **Very Low** | 🟣 | $453.8$ | $15\%$ | Upper valley margins & elevated stable terraces |
| **Low** | 🟡 | $1,385.4$ | $46\%$ | Moderately sloped terrain away from primary channels |
| **Moderate** | 🟢 | $950.4$ | $32\%$ | Transitional alluvial slopes & mid-elevation valleys |
| **High** | 🔴 | $187.5$ | $6\%$ | Low-lying floodplains, alluvial fans & agricultural terraces |
| **Very High** | 🔵 | $37.7$ | $1\%$ | Active riverbanks, channel confluences & dense settlements |
| **Total Analyzed** | — | **$3,014.8$** | **$100\%$** | **Complete non-glaciated valley corridor** |

> 💡 **Key Takeaway:** While **$61\%$** of the analyzed region falls within *Very Low* to *Low* susceptibility, **$7\%$ ($225.2\text{ km}^2$)** is exposed to *High* and *Very High* flood risk—concentrated directly along the Chitral/Mastuj River corridors where major settlements and critical infrastructure are located.

<br>

## ⚙️ Methodology & Workflow

<div align="center">
  <img src="AHP%20CHART.png" alt="AHP-MCDA Methodological Flowchart" width="85%" style="border-radius: 8px;">
  <p><em>End-to-end GIS and Analytical Hierarchy Process (AHP) modeling framework.</em></p>
</div>

1. **📥 Spatial Data Acquisition:** Multi-source satellite imagery (`SRTM DEM`, `ALOS PALSAR HRDEM`, `Sentinel-2`) and thematic layers (`Geology`, `Soil`, `Precipitation`) were compiled and harmonized to a consistent coordinate reference system and spatial resolution.
2. **🧮 Thematic Layer Derivation:** Nine flood-contributing parameters were extracted and reclassified onto a standardized susceptibility scale.
3. **⚖️ AHP Weighting:** Pairwise comparison matrices were constructed to determine relative factor weights based on hydrological dominance, with **Rainfall** and **Distance to River** serving as primary drivers.
4. **🗺️ Weighted Overlay & Validation:** Layers were integrated via Weighted Linear Combination in GIS and validated using a **Flood Inventory Map** and **Historical Flood Event Overlay Model**.

<br>

## 🌐 Conditioning Factors

<div align="center">
  <img src="Factors.jpg" alt="Nine Flood Conditioning Factors" width="90%" style="border-radius: 8px;">
  <p><em>Spatial layers of the nine geo-environmental parameters integrated into the AHP model.</em></p>
</div>

<details>
<summary><b>🔍 Click to expand detailed breakdown of the 9 Conditioning Factors</b></summary>
<br>

| # | Conditioning Factor | Data Source / Range | Hydrological Role in Flood Genesis |
| :-: | :--- | :--- | :--- |
| **1** | **Distance from River** | Euclidean Buffers ($100\text{m} - 2,000\text{m}$) | Proximity to active drainage channels directly controls overbank inundation frequency. |
| **2** | **Elevation** | SRTM / ALOS PALSAR ($1,767\text{m} - 3,945\text{m}$) | Lower elevations act as gravitational sinks collecting runoff from steep surrounding catchments. |
| **3** | **Slope** | Derived from DEM ($0^\circ - 78^\circ$) | Gentle valley gradients decelerate surface flow velocity, promoting water accumulation. |
| **4** | **Curvature** | Derived from DEM ($-316$ to $353$) | Concave profiles concentrate overland flow, whereas convex profiles disperse runoff. |
| **5** | **Geomorphon Landform** | Terrain Classification (10 classes) | Valleys, pits, and footslopes function as natural convergence zones for floodwaters. |
| **6** | **Land Use / Land Cover** | Sentinel-2 Multispectral Imagery | Built-up areas and barren surfaces reduce infiltration and accelerate peak runoff. |
| **7** | **Precipitation (2024)** | Summer Avg: Jun–Aug ($31 - 42\text{ mm}$) | Intense seasonal rainfall acts as the primary meteorological trigger for flash floods. |
| **8** | **Geology** | Precambrian to Triassic Formations | Governs bedrock permeability, weathering susceptibility, and debris-flow sediment supply. |
| **9** | **Soil Type** | Lithosols & Glaciated Surfaces | Shallow, rocky lithosols possess minimal water-holding capacity, generating rapid runoff. |

</details>

<br>

## 📁 Repository Structure

```text
Upper-Chitral-Flood-Susceptibility-AHP-GIS/
├── 📂 Data/                    # Processed rasters, DEM derivatives & vector boundaries
├── 📂 Maps/                    # High-resolution cartographic outputs
│   ├── 🖼️ Flood Risk Map.jpg   # Final classified flood susceptibility map
│   ├── 🖼️ Factors.jpg          # 9-panel conditioning factors layout
│   └── 🖼️ AHP CHART.png        # Methodological workflow diagram
├── 📂 Tables/                  # AHP pairwise matrices & zonal area statistics
└── 📄 README.md                # Project documentation
```

<br>

<div align="center">

### 🤝 Collaboration & Citation
*Open to collaborations on hydrological modeling, GIS automation, and GLOF hazard assessment in the Hindu Kush-Karakoram-Himalaya (HKH) region.*

**If you find this work helpful, consider giving the repository a ⭐!**

</div>