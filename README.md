# 🌍 GeoAI Land Degradation Early Warning System
### Sahel & East Africa — Multi-Sensor Deep Learning for Proactive Ecosystem Monitoring

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-4285F4?logo=google&logoColor=white)](https://earthengine.google.com/)
[![Sentinel-2](https://img.shields.io/badge/Sentinel--2-ESA%20Copernicus-003247?logoColor=white)](https://sentinel.esa.int/)
[![Folium](https://img.shields.io/badge/Folium-Interactive%20Maps-77B829?logoColor=white)](https://python-visualization.github.io/folium/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status: Active](https://img.shields.io/badge/Status-Active%20Development-brightgreen)]()
[![JupyterLab](https://img.shields.io/badge/JupyterLab-Desktop-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

---

## 🌱 Why This Project Matters

> *"Every year, 12 million hectares of productive land are lost to degradation — equivalent to losing a farm the size of the United Kingdom annually."*
> — UNCCD Global Land Outlook, 2022

Land degradation is one of the most urgent and underreported environmental crises of our time. Across the Sahel and East Africa, the consequences are already devastating and accelerating:

- 🌾 **Food insecurity** — Over **40 million people** in the Sahel face acute food insecurity annually, directly linked to declining soil fertility and vegetation collapse
- 💧 **Water scarcity** — Degraded land loses its capacity to retain rainfall, accelerating desertification and reducing groundwater recharge
- 🐘 **Biodiversity loss** — Habitat fragmentation and ecosystem collapse threaten hundreds of species endemic to savanna and dryland ecosystems
- 🌡️ **Climate feedback loops** — Bare, degraded land reflects more solar radiation, disrupts local rainfall patterns, and releases stored soil carbon — accelerating regional warming
- 👨‍👩‍👧 **Forced displacement** — The UN estimates that **by 2050, up to 216 million people** may be displaced within their own countries due to land degradation and climate stress, with Sub-Saharan Africa most affected
- 💰 **Economic losses** — Land degradation costs the global economy an estimated **$10 trillion per year** in lost ecosystem services

### The Monitoring Gap

Despite the scale of the crisis, monitoring systems remain dangerously inadequate:

- Ground-based field surveys are **too sparse** to capture landscape-scale change
- Traditional satellite analysis is **retrospective** — by the time degradation is detected, recovery is far more costly
- Most existing tools require expensive software licenses or specialised GIS expertise unavailable to frontline conservation agencies
- Early warning systems that could trigger **timely, cost-effective intervention** simply do not exist at scale for most affected communities

### What This Project Does Differently

This system addresses the monitoring gap by providing **proactive, near-real-time degradation detection** using freely available satellite data and open-source deep learning — making continental-scale ecosystem monitoring accessible to researchers, governments, and NGOs across Africa.

By detecting early signs of vegetation stress **months before visible degradation**, the system enables:
- Targeted restoration investment before land becomes unrecoverable
- Evidence-based drought early warning to protect pastoralist livelihoods
- Progress tracking for the African Union Great Green Wall initiative
- Climate adaptation planning grounded in real landscape data

---

## 📌 Project Overview

This project builds a **GeoAI-powered early warning system** that fuses multi-sensor satellite imagery with deep learning to detect emerging vegetation decline and land degradation hotspots in near real-time, at continental scale.

The pipeline integrates four satellite data streams — **Sentinel-2** (vegetation), **CHIRPS** (rainfall), **Sentinel-1 SAR** (soil moisture), and **MODIS** (land cover) — into a unified feature representation that feeds a stacked **LSTM neural network** trained to forecast vegetation anomalies 1–3 months ahead.

The system is designed to directly support landscape restoration initiatives including:
- 🌱 The **African Union Great Green Wall** (11 countries, 8,000 km across the Sahel)
- 🌾 **UNCCD Land Degradation Neutrality** targets (SDG 15.3)
- 🌡️ **National Adaptation Plans** for dryland agriculture across Sub-Saharan Africa
- 🌍 **IPCC AR6** ecosystem monitoring and climate vulnerability assessment frameworks

---

## 🗺️ Study Region

> **Central Sahel — Niger / Burkina Faso border zone**
> Coordinates: `[1.5°E, 12.0°N] → [4.5°E, 15.0°N]`
> Year of analysis: **2023**

The central Sahel sits at the frontline of land degradation globally. It experiences:
- Severe seasonal drought with a single 3–4 month rainy season
- High inter-annual rainfall variability driven by ENSO and Atlantic SST anomalies
- Accelerating land degradation from overgrazing, agricultural expansion, fuelwood harvesting, and climate change
- Active Great Green Wall restoration corridors where monitoring tools are urgently needed

This region serves as the primary testbed, but the framework is designed to be **geographically transferable** to any semi-arid dryland ecosystem.

---

## 🖼️ Visual Outputs

### Satellite Imagery Composites
Sentinel-2 multi-spectral composites over the Sahel study region, rendered via Google Earth Engine.

| True Colour (B4/B3/B2) | False Colour Vegetation (B8/B4/B3) | SWIR Bare Soil (B12/B8/B4) |
|---|---|---|
| Natural colour landscape view | Red = healthy vegetation | Bright orange = bare/degraded land |

### NDVI Vegetation Health Map
Continuous vegetation index (0–1) — dark red = bare soil, dark green = dense vegetation.

![NDVI Health Map](outputs/ndvi_health_map.png)

### NDVI Anomaly Map
Deviation from long-term median using robust z-score (MAD) — blue = above normal, red = stressed vegetation.

![NDVI Anomaly Map](outputs/ndvi_anomaly_map.png)

### Land Degradation Risk Classification
4-tier data-driven risk map with spatial hotspot cluster outlines.

![Risk Classification Map](outputs/risk_classification_map.png)

### Hotspot Detection Map
Spatially clustered high-risk pixels with confidence scoring and cluster boundaries.

![Hotspot Map](outputs/hotspot_map.png)

### LSTM Forecast vs Actual NDVI Anomaly
Time-series comparison of model predictions against observed vegetation stress, with stress event shading.

![Time-Series Forecast](outputs/timeseries_actual_vs_predicted.png)

### Model Training Curves
MSE loss for training and validation sets across epochs, showing convergence and early stopping behaviour.

![Training Curves](outputs/training_curves.png)

### Model Evaluation
Scatter plot and residual analysis of LSTM test-set performance.

![Model Evaluation](outputs/model_evaluation.png)

### Engineered Feature Overview
All 17 input features visualised across the analysis time-series.

![Feature Overview](outputs/feature_overview.png)

### Monitoring Dashboard
Multi-panel overview combining NDVI map, risk classification, and LSTM forecast time-series.

![Monitoring Dashboard](outputs/monitoring_dashboard.png)

### 🌐 Interactive Risk Map
Folium-based HTML map — open `outputs/interactive_risk_map.html` in any browser.

Features:
- Zoomable basemap (CartoDB Positron)
- Colour-coded risk markers (Critical / High Risk / Moderate / Stable)
- Degradation heatmap overlay
- Clickable popups with coordinates and risk tier
- Layer toggle control panel
- Exportable HTML for sharing with field teams and stakeholders

---

## ⚙️ Key Capabilities

| Capability | Method | Data Source |
|---|---|---|
| Vegetation health monitoring | NDVI time-series | Sentinel-2 (10 m, 5-day revisit) |
| Drought stress detection | SPI-3, rainfall deficit | CHIRPS (0.05°, daily) |
| Cloud-independent monitoring | SAR backscatter | Sentinel-1 VV (12-day revisit) |
| Land cover filtering | MODIS MCD12Q1 | MODIS (500 m, annual) |
| Degradation forecasting | Stacked LSTM | All of the above |
| Hotspot identification | Percentile thresholds + spatial clustering | Model predictions |
| Restoration monitoring | VCI trend analysis | Sentinel-2 NDVI |
| Interactive mapping | Folium HTML | Model outputs |
| GeoTIFF export | rasterio | Risk grid + NDVI arrays |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                     DATA INGESTION (GEE)                            │
│                                                                     │
│  Sentinel-2       CHIRPS          Sentinel-1        MODIS           │
│  (NDVI, 10m)   (Rainfall, 0.05°)  (SAR VV, 20m)  (Land Cover)     │
│       │               │                │               │            │
│       └───────────────┴────────────────┴───────────────┘            │
│                               │                                     │
│                     Cloud masking & LC filtering                    │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│                    FEATURE ENGINEERING (NB 02)                      │
│                                                                     │
│  Robust NDVI anomaly    VCI      SPI-3      Lag features            │
│  (median + MAD z-score)       (drought)   (t-1, t-2, t-3)          │
│  Rolling trend slope    Seasonal encoding    Rain deficit           │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│                  LSTM FORECAST MODEL (NB 03)                        │
│                                                                     │
│  Input: 12-month sequences × 17 features                           │
│  Architecture: 2-layer LSTM → LayerNorm → FC head                  │
│  Training: Adam + ReduceLROnPlateau + Early stopping               │
│  Output: Predicted NDVI anomaly (degradation risk score)           │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│               HOTSPOT DETECTION & VISUALISATION (NB 04–05)         │
│                                                                     │
│  4-tier risk map    Spatial clusters    Interactive HTML map        │
│  Confidence scores  GeoTIFF export      Monitoring dashboard        │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📡 Data Sources

### Sentinel-2 MSI (ESA Copernicus)
- **Collection:** `COPERNICUS/S2_SR_HARMONIZED`
- **Resolution:** 10 m (visible/NIR bands), 20 m (SWIR)
- **Revisit:** 5 days (combined Sentinel-2A + 2B)
- **Usage:** NDVI computation after cloud masking via paired `S2_CLOUD_PROBABILITY`
- **Bands used:** B2 (Blue), B3 (Green), B4 (Red), B8 (NIR), B11 (SWIR-1), B12 (SWIR-2)

### CHIRPS v2.0 (UCSB Climate Hazards Group)
- **Collection:** `UCSB-CHG/CHIRPS/DAILY`
- **Resolution:** ~5.5 km (0.05°)
- **Temporal coverage:** 1981–present
- **Usage:** Monthly rainfall totals → SPI-3 drought index, rainfall deficit calculations

### Sentinel-1 SAR GRD (ESA Copernicus)
- **Collection:** `COPERNICUS/S1_GRD`
- **Resolution:** ~10 m (IW mode)
- **Revisit:** 12 days
- **Usage:** VV backscatter as cloud-independent soil-moisture proxy — critical during cloudy rainy seasons when optical sensors are blind

### MODIS MCD12Q1 (NASA LP DAAC)
- **Collection:** `MODIS/061/MCD12Q1`
- **Resolution:** 500 m, annual
- **Usage:** Land-cover mask to exclude water bodies (class 17) and urban areas (class 13) from analysis

---

## 🧠 Model Architecture

### LSTM Vegetation Forecaster

```
Input sequence: (batch, seq_len=12, features=17)
        │
        ▼
┌───────────────────────────────┐
│  LSTM Layer 1  (hidden=64)    │
│  Dropout: 0.3                 │
├───────────────────────────────┤
│  LSTM Layer 2  (hidden=64)    │
└───────────────────────────────┘
        │  (last timestep only)
        ▼
┌───────────────────────────────┐
│  LayerNorm (64)               │
├───────────────────────────────┤
│  Linear (64 → 32) + ReLU     │
│  Dropout: 0.3                 │
├───────────────────────────────┤
│  Linear (32 → 1)             │
└───────────────────────────────┘
        │
        ▼
  Predicted NDVI anomaly (scalar)
```

### Why LSTM?

Vegetation dynamics in semi-arid ecosystems are governed by multi-scale temporal dependencies that simple statistical models cannot capture:

- **Seasonal phenological cycles** — vegetation follows predictable 12-month patterns tied to the rainy season
- **Inter-annual rainfall variability** — ENSO and Atlantic SST anomalies drive multi-year wet/dry cycles
- **Drought legacy effects** — soil moisture deficits and seed bank depletion persist 2–3 seasons after rainfall recovers
- **Compounding stressors** — interactions between rainfall deficit, high temperatures, and overgrazing require multi-feature memory to model accurately

LSTM networks learn long-range dependencies through gated memory cells (input, forget, and output gates), making them the natural choice for capturing these complex environmental dynamics from multi-sensor time-series.

### Feature Set (17 features)

| Feature | Description | Rationale |
|---|---|---|
| `ndvi` | Raw NDVI value | Current vegetation state |
| `ndvi_anomaly` | Robust z-score (median + MAD) | Deviation from long-term baseline |
| `vci` | Vegetation Condition Index (0–100) | Normalised stress indicator independent of biome |
| `spi3` | Standardised Precipitation Index (3-month) | Short-term drought signal |
| `rain_deficit` | Departure from rolling 12-month climatology | Medium-term moisture stress |
| `ndvi_3m_mean` | 3-month rolling NDVI mean | Smoothed vegetation trend |
| `ndvi_6m_mean` | 6-month rolling NDVI mean | Seasonal trend |
| `rain_3m_mean` | 3-month rolling rainfall mean | Lagged moisture availability |
| `ndvi_slope_6m` | Linear trend slope (6-month window) | Direction and rate of change |
| `ndvi_lag1` | NDVI at t–1 month | Short-term autocorrelation |
| `ndvi_lag2` | NDVI at t–2 months | Medium-term autocorrelation |
| `ndvi_lag3` | NDVI at t–3 months | Seasonal autocorrelation |
| `rain_lag1` | Rainfall at t–1 month | Immediate moisture lag |
| `rain_lag2` | Rainfall at t–2 months | Soil moisture carryover |
| `rain_lag3` | Rainfall at t–3 months | Seasonal rainfall memory |
| `month_sin` | Sine of month (cyclical encoding) | Smooth seasonal periodicity |
| `month_cos` | Cosine of month (cyclical encoding) | Smooth seasonal periodicity |

---

## 🚦 Degradation Risk Classification

Risk thresholds are **data-driven** (distribution percentiles), not hard-coded, making the classifier adaptive to regional NDVI baselines across different biomes and seasons.

| Tier | Threshold | Colour | Interpretation | Recommended Action |
|---|---|---|---|---|
| 🔴 **Critical** | ≤ 5th percentile | Dark red `#8B0000` | Severe active degradation | Immediate field assessment; emergency restoration |
| 🟠 **High Risk** | ≤ 15th percentile | Orange-red `#FF4500` | Significant vegetation stress | Targeted monitoring; pre-position restoration resources |
| 🟡 **Moderate** | ≤ 35th percentile | Amber `#FFD700` | Below-normal vegetation | Seasonal monitoring; assess grazing pressure |
| 🟢 **Stable** | > 35th percentile | Forest green `#228B22` | Normal or above-normal vegetation | Routine monitoring; document as reference baseline |

Each pixel receives a **confidence score** (0–1) based on its distance from the nearest tier boundary, enabling prioritisation of field interventions.

---

## 🎯 Project Novelty

Most existing land degradation monitoring tools are either:
- **Retrospective** — detecting change only after it has already occurred
- **Single-sensor** — relying on optical NDVI alone, which fails during cloudy seasons
- **Expert-dependent** — requiring costly GIS software and specialist skills
- **Coarse-resolution** — operating at scales too broad to guide local restoration decisions

This project addresses all four limitations simultaneously by combining:

1. **Multi-sensor fusion** — Sentinel-2 + CHIRPS + Sentinel-1 + MODIS in a unified pipeline
2. **Predictive modelling** — LSTM forecasting detects stress signals before degradation becomes visible
3. **Open-source implementation** — fully reproducible in Google Earth Engine + Python, no proprietary software required
4. **Actionable spatial outputs** — 4-tier risk maps with confidence scores and interactive HTML delivery for non-technical stakeholders

---

## 🌐 Applications & Potential Users

| User | Use Case |
|---|---|
| **Environment Ministries** | National land degradation monitoring; reporting to UNCCD |
| **Great Green Wall agencies** | Tracking restoration progress across 11 countries |
| **Development banks (AfDB, World Bank)** | Investment targeting for land restoration programmes |
| **Humanitarian agencies (WFP, OCHA)** | Drought early warning for food security planning |
| **Conservation NGOs** | Prioritising protected area management interventions |
| **Climate adaptation programmes** | Evidence base for National Adaptation Plans |
| **Agricultural extension services** | Advising farmers on land use in stress-prone areas |
| **Researchers** | Baseline system for testing new architectures or datasets |

---

## 📁 Repository Structure

```
geoai-land-degradation/
│
├── notebooks/
│   ├── 01_data_extraction_gee.ipynb     # GEE data extraction + Windows patches
│   ├── 02_feature_engineering.ipynb     # Feature computation & train/val/test splits
│   ├── 03_model_training.ipynb          # LSTM training, evaluation & checkpointing
│   ├── 04_hotspot_detection.ipynb       # Risk classification & spatial clustering
│   └── 05_visualization.ipynb          # All visualisations, imagery & dashboard
│
├── data/
│   ├── raw/                             # GEE-exported satellite CSVs
│   └── processed/                       # Scaled feature splits (X_train, etc.)
│
├── outputs/
│   ├── ndvi_health_map.png
│   ├── ndvi_anomaly_map.png
│   ├── risk_classification_map.png
│   ├── hotspot_map.png
│   ├── timeseries_actual_vs_predicted.png
│   ├── monitoring_dashboard.png
│   ├── interactive_risk_map.html
│   ├── training_curves.png
│   ├── model_evaluation.png
│   ├── feature_overview.png
│   ├── degradation_timeseries.csv
│   ├── hotspot_classifications.csv
│   ├── risk_tier_summary.csv
│   ├── test_predictions.csv
│   ├── lstm_best.pt
│   └── degradation_risk.tif             # GeoTIFF (optional, requires rasterio)
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🛠️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/geoai-land-degradation.git
cd geoai-land-degradation
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate.bat       # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

**requirements.txt:**
```
earthengine-api>=0.1.370
geemap>=0.30.0
xyzservices>=2023.10.0
bqplot>=0.12.40
folium>=0.15
torch>=2.0.0
numpy>=1.26
pandas>=2.0
scikit-learn>=1.3
scipy>=1.11
matplotlib>=3.8
ipywidgets>=8.0
mlflow>=2.10
rasterio>=1.3         # optional — for GeoTIFF export
```

### 4. Authenticate Google Earth Engine

```bash
earthengine authenticate
```

> Free GEE accounts for research use: [signup.earthengine.google.com](https://signup.earthengine.google.com)

---

## ▶️ Running the Pipeline

Execute the notebooks **in order**:

```
01_data_extraction_gee.ipynb    →  Extract satellite + rainfall data from GEE
02_feature_engineering.ipynb    →  Compute features; create train/val/test splits
03_model_training.ipynb         →  Train LSTM; evaluate on test set
04_hotspot_detection.ipynb      →  Classify risk tiers; detect spatial clusters
05_visualization.ipynb          →  Generate all maps, imagery, and dashboard
```

Each notebook is self-contained with a **synthetic-data fallback** so you can run any notebook in isolation without a GEE account:

```python
USE_REAL_GEE = True   # Uses live Sentinel-2 / CHIRPS / Sentinel-1 data from GEE
USE_REAL_GEE = False  # Uses synthetic imagery — no GEE account needed
```

---

## ⚠️ Known Setup Notes (Windows / JupyterLab Desktop)

If running on **JupyterLab Desktop on Windows**, the following patches are needed due to extended-length path (`\\?\`) conflicts:

| File | Issue | Fix |
|---|---|---|
| `bqplot/marks.py` | `WorldMap.json` path error | Patch `topo_load()` to strip `\\?\` prefix |
| `geemap/examples/__init__.py` | `datasets.txt` path error | Patch `_pkg_dir` to use `os.path.normpath` |
| `geemap/foliumap.py` | `xyz_to_folium()` removed in newer xyzservices | Replace with compatible basemap builder |
| `geemap/foliumap.py` | `ee.data._credentials` removed in newer EE API | Set `ee_initialize=False` as default |
| `geemap/foliumap.py` | `OpenStreetMap` key renamed | Replace with `OpenStreetMap_Mapnik` |

All patches are documented and applied in `01_data_extraction_gee.ipynb`.

---

## 📚 Scientific References

| Reference | Relevance |
|---|---|
| Verbesselt et al. (2016) — *Nature Climate Change* | Detecting vegetation change in satellite time-series |
| Kennedy et al. (2018) — *Remote Sensing of Environment* | LandTrendr spectral change detection methodology |
| Peters et al. (2015) — *Ecological Applications* | VCI and vegetation drought response monitoring |
| Reichstein et al. (2019) — *Nature* | Deep learning applications in Earth system science |
| Zhu et al. (2017) — *IEEE Geoscience & Remote Sensing* | Deep learning in remote sensing: a comprehensive review |
| McKee et al. (1993) — *8th Conf. Applied Climatology* | Original SPI drought index formulation |
| Hochreiter & Schmidhuber (1997) — *Neural Computation* | Foundational LSTM architecture paper |
| UNCCD Global Land Outlook (2022) | Scale and cost of global land degradation |
| African Union Great Green Wall (2021) | Sahel restoration initiative context |

---

## 🗺️ Roadmap

| Milestone | Status |
|---|---|
| Multi-sensor data extraction (S2 + CHIRPS + S1 + MODIS) | ✅ Complete |
| Robust feature engineering (SPI, VCI, lag features) | ✅ Complete |
| LSTM model with early stopping & LR scheduling | ✅ Complete |
| Data-driven hotspot detection with confidence scores | ✅ Complete |
| Satellite imagery visualisation (true/false colour, NDVI) | ✅ Complete |
| Interactive HTML monitoring map (Folium) | ✅ Complete |
| Monitoring dashboard (NDVI + risk + time-series) | ✅ Complete |
| Windows / JupyterLab Desktop compatibility patches | ✅ Complete |
| GeoTIFF export for GIS integration | 🔧 Stub (requires rasterio) |
| Spatiotemporal transformer model | 📋 Planned |
| Foundation model fine-tuning (Prithvi, SatMAE) | 📋 Planned |
| Near-real-time monitoring pipeline (weekly updates) | 📋 Planned |
| Streamlit / Dash interactive dashboard | 📋 Planned |
| Pixel-level uncertainty quantification | 📋 Planned |
| REST API deployment (FastAPI) | 📋 Planned |
| Benchmarking vs Random Forest / XGBoost baselines | 📋 Planned |

---

## 🤝 Contributing

Contributions are welcome, particularly in these areas:

- Additional vegetation indices (EVI, NDWI, LAI, LST)
- Hyperparameter optimisation (Optuna integration)
- Model benchmarking against tree-based baselines
- Transformer or attention-based temporal architectures
- REST API deployment (FastAPI + Docker)
- Field validation data from ground-truth surveys
- Extension to new geographies (Horn of Africa, West Africa, Southern Africa)

Please open an issue before submitting a pull request to discuss scope and approach.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

- **ESA Copernicus Programme** for open Sentinel-2 and Sentinel-1 data
- **UCSB Climate Hazards Group** for the CHIRPS precipitation dataset
- **NASA LP DAAC** for MODIS land cover products
- **Google Earth Engine** for planetary-scale geospatial computing infrastructure
- **African Union Great Green Wall Initiative** for inspiring the applied context of this work

---

*Built to support the African Union Great Green Wall, UNCCD land restoration commitments, and the communities on the frontlines of land degradation across the Sahel and East Africa.*
