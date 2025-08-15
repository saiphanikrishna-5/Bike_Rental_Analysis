# 🚴‍♂️ Seoul Bike Rentals Analysis

## 📌 Project Overview
This project analyzes the **Seoul Bike Sharing** dataset to understand rental patterns and trends.  
The analysis includes:
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Data visualization using Matplotlib and Seaborn
- Insights and trends in bike rentals

---

## 📂 Dataset
**Source:** Public bike-sharing dataset (Seoul)  
**File:** `seoul_bike_data.csv`  
**Key Columns:**
- `Date` → Date of record (DD/MM/YYYY)
- `Rented Bike Count` → Number of bikes rented
- `Hour` → Hour of the day (0–23)
- `Temperature(°C)` → Temperature in Celsius
- `Humidity(%)` → Humidity percentage
- `Windspeed(m/s)` → Wind speed in m/s
- `Visibility(10m)` → Visibility in meters
- `Dew point temperature(°C)`
- `Solar Radiation (MJ/m2)`
- `Rainfall(mm)`
- `Snowfall (cm)`
- `Seasons`
- `Holiday` (Yes/No)
- `Functioning Day` (Yes/No)

---

## 📊 Visualizations Included
1. **LinePlots** 
→ **Overall Trend** → Rented Bike Count vs. Date
  **Hourly Rentals by Season** → Rentals by Hour, Split by Season
  **Rolling Average Trend** → 7-Day Smoothed Rentals Over Time
2. **Histogram** → Rentals by hour
3. **Violin Plot** → Bike Count on Holidays Vs Non-Holidays
4. **Scatter Plot** → Temperature vs. Rentals
5. **Heatmap** → Correlation between numerical features
6. **Pair Plot** → Rentals vs. temperature, humidity, windspeed
7. **Grouped Bar Plot** → Rentals by weekday, split by season

---

## 🛠 Tools & Libraries
- Python 3.x
- Pandas
- Matplotlib
- Seaborn

---

## 🚀 How to Run
1. Clone this project or download the files.
2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn
