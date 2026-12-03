# Data-Driven Disaster Preparedness: Predicting Rain and Storm Events Across CALABARZON Cities Using Machine Learning

## Project Overview
This project develops an end-to-end supervised, unsupervised, and multi-year forecasting pipeline to classify and project rain and thunderstorm events across **18 cities in Region IV-A (CALABARZON)**, including Batangas City, Lipa City, Bacoor, Imus, Dasmariñas, Calamba, Antipolo, and Lucena. Following all 10 stages of the Machine Learning Life Cycle in Python (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`), we evaluate **Logistic Regression** (`92.65%` accuracy) and **Random Forest Classifier** (`93.56%` baseline accuracy; `93.33%` tuned accuracy with `class_weight='balanced'` and `200` trees, nearly doubling rain recall from `0.23` to `0.44` and F1-score to `0.50`) on a leak-free 80/20 stratified split (`196,884` cleaned records spanning 2023–2026), alongside **K-Means Clustering** ($k = 3$) for operational weather risk profiling and a **2026–2030 Multi-Year Seasonal Risk Forecast**.

---

## Group Members & Assigned Roles
* **Ruben M. Luvedeces** — *Data Engineer* (2023–2026 multi-year CSV merging, CALABARZON regional filtering, median imputation, and timestamp conversion)
* **Jonalyn C. Carandang** — *Data Analyst* (Exploratory data analysis, 5 statistical visualizations, and meteorological interpretations)
* **Trishia Mae Mahusay** — *Machine Learning Engineer* (Feature engineering, 80/20 stratified split, model training, GridSearchCV tuning, error analysis, K-Means clustering, and 2026–2030 forecasting)
* **Aireen Librea** — *Project & Documentation Lead* (Repository management, IEEE technical paper in Overleaf, deployment/ethics plan, and defense coordination)

---

## Dataset Sourcing & Documentation
* **Dataset Name:** Philippine Major Cities Weather Data (2023–2024, 2025, and 2026 Sequels — Filtered to Region IV-A / CALABARZON)
* **Source Repositories:** [Philippine Major Cities Weather Data (2023–2024)](https://kaggle.com), [2025 Dataset](https://kaggle.com-2025), and [2026 Dataset](https://kaggle.com-2026) on Kaggle
* **License:** Open Public Research / Educational Use
* **Date Updated:** December 3, 2026
* **Dimensions:** `196,902` raw / `196,884` cleaned three-hour weather observations (rows) × `18` retained features (columns) spanning November 2023 through 2026 across 18 CALABARZON cities.

### Data Dictionary

| Variable | Data Type | Role | Description & Units |
| :--- | :--- | :--- | :--- |
| **`city_name`** | Categorical (`string`) | Input Feature | Monitored CALABARZON city (18 cities), encoded via One-Hot Encoding. |
| **`datetime`** | Datetime (`Asia/Manila`) | Transformed | Local Philippine observation timestamp used to extract `Month`, `Hour`, and `Is_Wet_Season`. |
| **`main.temp`** | Numerical (`float`) | Input Feature | Ambient air temperature in degrees Celsius (`°C`). |
| **`main.feels_like`** | Numerical (`float`) | Input Feature | Heat-index adjusted temperature (`°C`). |
| **`main.pressure`** | Numerical (`float`) | Input Feature | Atmospheric sea-level pressure in hectopascals (`hPa`). |
| **`main.humidity`** | Numerical (`float`) | Input Feature | Relative air humidity percentage (`%`). |
| **`wind.speed`** | Numerical (`float`) | Input Feature | Sustained wind speed in meters per second (`m/s`). |
| **`wind.gust`** | Numerical (`float`) | Input Feature | Peak wind gust speed (`m/s`), missing values imputed with median (`4.09 m/s`). |
| **`clouds.all`** | Numerical (`integer`) | Input Feature | Total sky cloud cover percentage (`%`). |
| **`visibility`** | Numerical (`float`) | Input Feature | Horizontal visibility distance in meters (`m`), imputed with median (`10,000 m`). |
| **`Month / Hour`** | Numerical (`integer`) | Engineered | Extracted calendar month (`1–12`) and local hour (`0–23`). |
| **`Is_Wet_Season`** | Binary (`integer`) | Engineered | Philippine monsoon indicator (`1` = June–November, `0` = December–May). |
| **`Is_Rain_Storm`** | Binary (`integer`) | **Target Variable** | Binary weather target (`1` = Rain or Thunderstorm, `0` = Non-Rain). |

---

## Repository Structure
* `project_code.ipynb` — Complete 10-stage Machine Learning Life Cycle Jupyter Notebook (including 2026–2030 multi-year forecasting).
* `calabarzon_weather_2023_2026.csv` — Consolidated multi-year CALABARZON dataset (`196,902` raw / `196,884` cleaned rows across 18 cities).
* `Technical_Paper.pdf` — Revised two-column IEEE conference paper.
* `Dataset_Documentation.md` — Metadata, cleaning log, and data dictionary.
* `README.md` — Project overview, team roles, dataset documentation, and experimental findings.

---

## Exploratory Data Analysis (EDA) & Multi-Year Forecasting Key Findings
* **Multi-Year Class Imbalance:** Out of `196,884` cleaned CALABARZON weather observations (2023–2026), `92.23%` (`181,590`) are non-rain hours and `7.77%` (`15,294`) are rain/thunderstorm events, requiring stratified splitting and F1-score/Recall optimization.
* **Regional Exposure:** Rain and storm events occur consistently across monitored Cavite, Laguna, Batangas, Rizal, and Quezon urban centers.
* **Atmospheric Drivers:** Relative humidity (`main.humidity`) and cloud cover (`clouds.all`) show the strongest positive correlation with rain/storms, clustering sharply when humidity exceeds **80%** and atmospheric pressure drops below **1010 hPa**.
* **K-Means Weather Regimes (`k = 3`, Silhouette = `0.257`):** Segments telemetry into Cluster 0 (Clear High-Pressure Safe Weather: `1.0%` rain rate), Cluster 1 (Humid Overcast Storm Regime: `12.0%` rain rate, `88.50%` humidity, `93.80%` clouds), and Cluster 2 (Warm Daytime Watch: `4.0%` rain rate).
* **Multi-Year Forecast (2026–2030):** Scenario-based monthly projections across all 18 CALABARZON cities highlight peak rain/storm risk between June and September across 2026–2030 (`29.75%–30.61%` wet-season average vs. `10.05%–10.43%` dry-season average).
