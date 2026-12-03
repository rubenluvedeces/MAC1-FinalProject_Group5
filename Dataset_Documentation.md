# Dataset Documentation: CALABARZON Multi-Year Weather Telemetry (2023–2026)

## 1. Dataset Overview
* **File Name:** `calabarzon_weather_2023_2026.csv`
* **Source Repositories:** Compiled from BwandoWando's *Philippine Major Cities Weather Data* (2023–2024) and its official 2025 and 2026 multi-year sequel archives on Kaggle.
* **License:** Open Public License (Kaggle) permitting academic research, educational modeling, and non-commercial analysis with source attribution.
* **Geographic Coverage:** 18 major cities across Region IV-A (CALABARZON), Philippines (*Antipolo, Bacoor, Batangas City, Biñan, Cabuyao, Calamba, Cavite City, Dasmariñas, General Trias, Imus, Lipa City, Lucena, San Pablo, San Pedro, Santa Rosa, Santo Tomas, Tanauan, and Tayabas*).
* **Temporal Coverage:** November 2023 through 2026 (3-hour intervals, converted to `Asia/Manila` local time), extended via scenario-based forecasting through 2030.
* **Record Counts:**
  * **Raw Consolidated CALABARZON Rows:** `196,902` observations (`27` raw columns)
  * **Cleaned Modeling Rows:** `196,884` observations (`18` retained columns; `0` missing values)
  * **Target Class Distribution (`Is_Rain_Storm`):** `181,590` Non-Rain (`92.23%`) vs. `15,294` Rain/Thunderstorm (`7.77%`)

---

## 2. Preprocessing & Cleaning Log
1. **Deduplication & Timestamp Validation:** Confirmed `0` duplicate `(city_name, datetime)` pairs and removed `18` incomplete rows missing `datetime` or `weather.main`.
2. **Leakage & Metadata Removal:** Dropped `rain.1h` (missing in `181,524` dry hours; directly leaks active precipitation) and non-predictive API metadata (`sys.type`, `sys.id`, `weather.icon`, `weather.id`, `extraction_date_time`, `coord.lon`, `coord.lat`, `sys.sunrise`, `sys.sunset`).
3. **Median Imputation:** Imputed missing numeric sensor readings using column medians:
   * `wind.gust` (`33,603` nulls) \(\rightarrow\) `4.09 m/s`
   * `main.sea_level` (`5,145` nulls) \(\rightarrow\) `1010.00 hPa`
   * `main.grnd_level` (`5,145` nulls) \(\rightarrow\) `1000.00 hPa`
   * `visibility` (`217` nulls) \(\rightarrow\) `10,000.00 m`

---

## 3. Data Dictionary

| Feature Name | Data Type | Description | Modeling Role |
| :--- | :--- | :--- | :--- |
| `city_name` | Categorical (Nominal) | Monitored CALABARZON municipality (18 cities) | Input Feature (`OneHotEncoder`) |
| `datetime` | Datetime (`Asia/Manila`) | Local Philippine timestamp of 3-hour reading | Feature Extraction Source |
| `main.temp` | Numeric (Float) | Ambient air temperature (°C) | Input Feature (`StandardScaler`) |
| `main.feels_like` | Numeric (Float) | Heat-index adjusted temperature (°C) | Input Feature (`StandardScaler`) |
| `main.pressure` | Numeric (Float) | Atmospheric barometric pressure (hPa) | Input Feature (`StandardScaler`) |
| `main.humidity` | Numeric (Integer) | Relative air humidity (%) | Input Feature (`StandardScaler`) |
| `wind.speed` | Numeric (Float) | Sustained surface wind speed (m/s) | Input Feature (`StandardScaler`) |
| `wind.gust` | Numeric (Float) | Peak wind gust speed (m/s) | Input Feature (`StandardScaler`) |
| `clouds.all` | Numeric (Integer) | Total sky cloud cover (%) | Input Feature (`StandardScaler`) |
| `visibility` | Numeric (Float) | Horizontal visibility distance (meters) | Input Feature (`StandardScaler`) |
| `Month` | Numeric (Integer) | Calendar month (`1` = Jan to `12` = Dec) | Engineered Feature |
| `Hour` | Numeric (Integer) | Local Philippine hour (`0` to `23`) | Engineered Feature |
| `Is_Wet_Season` | Binary (`0` / `1`) | `1` = Jun–Nov Philippine wet season; `0` = Dec–May | Engineered Feature |
| `Is_Rain_Storm` | Binary (`0` / `1`) | `1` = `Rain` or `Thunderstorm`; `0` = Non-Rain | **Target Label** |
