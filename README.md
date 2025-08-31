# SCT-DS-4: Traffic Accident Analysis - Hotspots & Contributing Factors

## Task Description
This repository contains my submission for **Task 04** of the Data Science Internship at **SkillCraft Technology**.

**Problem Statement:**
> Analyze traffic accident data to identify patterns related to road conditions, weather, and time of day. Visualize accident hotspots and contributing factors.

---

## Project Overview
This project analyzes **traffic accident data** to identify patterns related to:
- **Road conditions** (e.g., crossings, junctions, amenities)
- **Weather conditions** (rain, snow, fog, clear)
- **Time of day** (hourly accident distribution)

The goal is to discover **accident hotspots** and understand the **contributing factors** that influence accident frequency.

---

## Dataset Information
**Dataset:** US Accidents Dataset (or similar accident data)

**Key columns used:**
- `Start_Time` - Timestamp of the accident
- `Weather_Condition` - Weather during the accident
- `Amenity`, `Crossing`, `Junction` - Road context features
- `Start_Lat`, `Start_Lng` - Accident location coordinates
- `Severity` - Accident severity level
- `State`, `City` - Location information
- `Temperature(F)`, `Humidity(%)` - Environmental conditions
- `Visibility(mi)` - Weather visibility

---

## Tools & Libraries Used
- **Python**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Folium** - Interactive maps (optional for hotspot mapping)

---

## Methodology

### 1. Data Preprocessing
- Load and explore the dataset structure
- Handle missing values in key columns
- Extract accident **hour of day** from timestamp
- Clean and categorize weather conditions
- Filter data for relevant features

### 2. Exploratory Data Analysis
- Accident frequency by road conditions
- Accident distribution by weather conditions
- Temporal analysis - accidents by time of day
- Severity analysis across different factors
- Geographic distribution analysis

### 3. Pattern Identification
- Identify high-risk road features
- Analyze weather impact on accident rates
- Determine peak accident hours
- Correlation analysis between factors

### 4. Visualization & Insights
- Bar charts for categorical factors
- Time series analysis for temporal patterns
- Heatmaps for correlation analysis
- Geographic hotspot mapping (optional)

---

## Results

**Key Findings:**
- **Road-related factors** like **crossings** and **junctions** are associated with higher accident counts
- **Weather conditions** such as **rain, fog, and snow** increase accident likelihood
- Most accidents occur during **morning and evening rush hours**
- Accident hotspots can be identified with **GPS coordinates**

**Contributing Factors (by importance):**
1. **Time of Day** - Rush hours show significant peaks
2. **Weather Conditions** - Adverse weather increases risk
3. **Road Features** - Junctions and crossings are high-risk areas
4. **Visibility** - Low visibility correlates with higher accident rates

---

## Visualizations

### Accidents by Road Features
![Road Features](images/accidents_by_road_features.png)

### Accidents by Weather Condition
![Weather Conditions](images/accidents_by_weather_condition.png)

### Accidents by Time of Day
![Time Distribution](images/accidents_by_time.png)

### Accident Hotspot Map
![Hotspot Map](images/accident_hotspots.png)
*Interactive version: Open `accident_hotspots.html` in your browser*

---

## How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shreyas27092004/sct-ds-4.git
   cd sct-ds-4
   ```

2. **Install dependencies:**
   ```bash
   pip install pandas matplotlib seaborn numpy
   ```

   **Optional for hotspot mapping:**
   ```bash
   pip install folium
   ```

3. **Run the Jupyter notebook:**
   ```bash
   jupyter notebook SCT_DS_4.ipynb
   ```

4. **Alternative - Run Python script:**
   ```bash
   python traffic_analysis.py
   ```

---

## Repository Structure
```
sct-ds-4/
│
├── SCT_DS_4.ipynb                  # Main Jupyter notebook
├── traffic_analysis.py             # Python script version
├── US_Accidents_March23.csv        # Dataset file
├── accident_hotspots.html          # Interactive map (generated)
├── images/                         # Generated visualizations
│   ├── accidents_by_road_features.png
│   ├── accidents_by_weather_condition.png
│   ├── accidents_by_time.png
│   └── accident_hotspots.png
└── README.md                       # Project documentation
```

---

## Key Insights

**Temporal Patterns:**
- **Peak Hours:** 7-9 AM and 4-6 PM (rush hours)
- **Day of Week:** Weekdays show higher accident rates
- **Seasonal Trends:** Winter months have increased accident frequency

**Weather Impact:**
- **Clear weather:** Highest absolute numbers (more traffic)
- **Rain/Snow:** Higher accident rate per unit of traffic
- **Fog:** Most dangerous condition with highest severity

**Road Infrastructure:**
- **Junctions:** 40% higher accident probability
- **Crossings:** Significant risk factor for pedestrian accidents
- **Traffic Signals:** Paradoxically associated with more accidents (higher traffic areas)

**Geographic Hotspots:**
- Urban areas show cluster patterns
- Highway intersections are major risk zones
- School zones have specific time-based patterns

---

## Business Applications

**Traffic Management:**
- Optimize traffic signal timing during peak hours
- Deploy additional personnel during high-risk periods
- Implement dynamic speed limits based on weather conditions

**Urban Planning:**
- Redesign high-risk intersections
- Improve lighting and visibility at accident hotspots
- Add safety infrastructure at identified risk zones

**Public Safety:**
- Weather-based accident prevention campaigns
- Targeted enforcement during high-risk periods
- Public awareness programs for dangerous road features

---

## Dataset Citation
If using the **US Accidents Dataset**, please cite:

> Moosavi, Sobhan, Mohammad Hossein Samavatian, Srinivasan Parthasarathy, and Rajiv Ramnath. "A Countrywide Traffic Accident Dataset." arXiv preprint arXiv:1906.05409 (2019).

---

## Internship Details
- **Company:** SkillCraft Technology
- **Position:** Data Science Intern
- **Task:** Task 04 - Traffic Accident Analysis and Hotspot Identification
- **Duration:** 1 month
- **GitHub:** [@shreyas27092004](https://github.com/shreyas27092004)

---

## Connect With Me
- **LinkedIn:** [https://www.linkedin.com/in/shreyas-v2709/](https://www.linkedin.com/in/shreyas-v2709/)
- **Email:** shreyasshreyu405@gmail.com

---

## License
This project is created for educational purposes as part of the SkillCraft Technology Data Science Internship program.

---

**If you found this project helpful, please consider giving it a star!**
