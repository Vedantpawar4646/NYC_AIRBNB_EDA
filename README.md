# 🗽 NYC Airbnb Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Library](https://img.shields.io/badge/Seaborn-Visualization-purple)
![Status](https://img.shields.io/badge/Status-Completed-green)

> **Exploratory Data Analysis of the NYC Airbnb market to discover pricing trends, location hotspots, and guest preferences.**

---

## 📌 Objectives
1.  **Pricing Strategy:** Determining appropriate price points for new hosts based on location and room type.
2.  **Location Analysis:** Identifying the most popular and expensive neighborhoods.
3.  **Guest Behavior:** Analyzing how review counts correlate with price and availability.

---

## 🔎 Key Insights Discovered

### 1. Manhattan is the Premium Market
* **Insight:** Manhattan has the highest median price (~$150/night), nearly double that of Queens or the Bronx.
* **Business Value:** Investors looking for high rental yield should focus on Manhattan, but budget travelers should be targeted in Brooklyn/Queens.

### 2. "Entire Home/Apt" vs "Private Room"
* **Insight:** Entire homes command a significantly higher price, but Private Rooms have higher availability (lower occupancy rates).
* **Business Value:** Hosts with private rooms need to price aggressively to compete.

### 3. The "Review-Price" Paradox
* **Insight:** There is a slight *negative* correlation between Price and Number of Reviews.
* **Business Value:** Cheaper listings get more reviews (and likely more bookings) than luxury listings. Volume vs. Margin trade-off.

---

## 📊 Visualizations
*(Add your screenshots here)*

### Price Distribution by Neighborhood
![Boxplot](assets/boxplot_price.png)

### Listings Map
![NYC Map](assets/map_nyc.png)

---

## 🛠️ Tools Used
* **Pandas:** Data manipulation and cleaning.
* **Matplotlib & Seaborn:** Static visualizations (Histograms, Boxplots, Heatmaps).
* **Geospatial Plotting:** Mapping latitude/longitude data.

---

## 🚀 How to Run
1.  Clone the repo.
2.  Install requirements: `pip install pandas seaborn matplotlib`
3.  Run the notebook: `jupyter notebook analysis.ipynb`