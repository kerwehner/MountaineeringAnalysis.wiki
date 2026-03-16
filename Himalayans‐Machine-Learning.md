## Himalayan Mountain Fatality Analysis
---
### Overview

This section expands the analysis beyond Everest to examine fatalities across major Himalayan peaks:

Broad Peak, Lhotse, Kangchenjunga, Cho Oyu, Manaslu, Dhaulagiri I, Everest, K2, Nanga Parbat, Gasherbrum II, Gasherbrum I, Shishapangma, Annapurna I, and Makalu.

Using historical expedition records, this analysis explores long-term trends in mountaineering fatalities using **trend analysis, regression models, and machine learning techniques**.

The goal is to understand whether fatalities are increasing over time and identify the factors most associated with fatal incidents.

---

### Trend Analysis

#### Fatalities Over Time

<p align="center">
  <img src="images/linearregression_all_mountains.png" width="700">
</p>

A linear regression trend was fitted to yearly fatalities across all major Himalayan peaks.

**Trend:**  
- Deaths increase by **0.22 per year**
- **R² = 0.418**

**Projection**

| Year | Projected Deaths |
|-----|-----|
| 2027 | 24.1 |

The model explains roughly 41.8% of the variation in yearly fatalities, suggesting a moderate long-term upward trend.

---

#### Polynomial Trend Model

<p align="center">
  <img src="images/polynomialregressionmodel_allmountains.png" width="700">
</p>

A polynomial regression model was also fitted to capture potential nonlinear patterns in fatalities.

This model captures fluctuations that linear regression cannot, reflecting how mountaineering fatalities can vary significantly depending on expedition popularity, weather patterns, and climbing seasons.

---

#### Moving Average Trend

<p align="center">
  <img src="images/movingaverage_allmountains.png" width="700">
</p>

A **5-year moving average** was used to map yearly fatality data.
This visualization highlights long-term changes in climbing risk by reducing short-term variability from individual disasters or expedition spikes.

---

#### Causes of Death Over Time

<p align="center">
  <img src="images/lrmcauseovertime_allmountains.png" width="700">
</p>

Linear regression was applied to analyze how different causes of death change over time.

Key causes analyzed include:

- Avalanches
- Falls
- Disappearances
- Altitude sickness

**Trend:**  
- Increase of **0.03 deaths per year**

**Projection**

| Year | Projected Deaths |
|-----|-----|
| 2027 | 3.2 |

---

### Regression Modeling

#### Model Comparison

<p align="center">
  <img src="images/lrmvprm_allmountains.png" width="700">
</p>

Multiple regression models were compared to determine which best explains fatality trends.

| Model | R² |
|------|------|
| Linear Regression | 0.4179 |
| Polynomial (degree 2) | 0.4285 |
| Polynomial (degree 3) | 0.4981 |

The **degree-3 polynomial model performs best**, explaining roughly 49.8% of the variance in yearly fatalities.

---

#### Future Projection Comparison

<p align="center">
  <img src="images/deg2vdeg3_allmountains.png" width="700">
</p>

Future fatality projections differ depending on the regression model used.

| Year | Polynomial Deg 2 | Polynomial Deg 3 |
|------|------|------|
| 2023 | 25.1 | 19.1 |
| 2027 | 26.5 | 17.8 |
| 2032 | 28.2 | 15.5 |

The divergence between models highlights the **uncertainty of long-term forecasting**, particularly in systems influenced by tourism, regulation, and environmental change.

---

#### Mountain-Specific Regression Analysis

A regression analysis was also performed for each individual mountain.

| Mountain | Total Deaths | Avg Deaths/Year | Linear R² | Slope |
|------|------|------|------|------|
| Everest | 310 | 5.17 | 0.150 | +0.065 |
| K2 | 92 | 3.07 | 0.007 | +0.014 |
| Manaslu | 86 | 2.69 | 0.031 | -0.041 |
| Nanga Parbat | 85 | 3.04 | 0.106 | -0.042 |
| Dhaulagiri I | 83 | 2.68 | 0.003 | +0.005 |
| Annapurna I | 73 | 2.52 | 0.183 | -0.054 |
| Kangchenjunga | 57 | 2.11 | 0.007 | +0.003 |
| Cho Oyu | 52 | 1.93 | 0.006 | -0.006 |
| Makalu | 40 | 1.38 | 0.069 | +0.012 |
| Broad Peak | 35 | 1.67 | 0.004 | +0.006 |
| Gasherbrum I | 34 | 2.00 | 0.064 | +0.035 |
| Lhotse | 31 | 1.41 | 0.045 | -0.013 |
| Shishapangma | 31 | 1.82 | 0.017 | -0.017 |
| Gasherbrum II | 23 | 1.64 | 0.104 | -0.023 |

#### Observations

Mountains with **increasing fatality trends:**

- Everest
- K2
- Makalu
- Gasherbrum I
- Broad Peak

Mountains with **declining fatality trends:**

- Annapurna I
- Manaslu
- Nanga Parbat
- Shishapangma
- Gasherbrum II

These patterns may reflect improvements in expedition logistics, route fixing, and climbing technology.

---

#### Polynomial Projection for All Mountains

<p align="center">
  <img src="images/prmnext10years_allmountains.png" width="700">
</p>

Using the polynomial regression model, fatalities were predicted for the next decade.

| Year | Projected Deaths |
|-----|-----|
| 2023 | 25.1 |
| 2027 | 26.5 |
| 2032 | 28.2 |

---

#### Everest Specific Projection

<p align="center">
  <img src="images/everest_projection.png" width="700">
</p>

Applying the same model to Everest alone suggests a gradual increase in fatalities over the next decade.

| Year | Projected Deaths |
|-----|-----|
| 2023 | 8.7 |
| 2027 | 9.3 |
| 2032 | 10.2 |

---

### Machine Learning Models

Several machine learning algorithms were tested to predict fatality characteristics across all mountains.

| Model | Train Accuracy | Test Accuracy |
|------|------|------|
| Random Forest | 96.36% | **49.28%** |
| Gradient Boosting | 88.36% | 47.83% |
| Decision Tree | 96.36% | 44.93% |
| K-Nearest Neighbors | 50.66% | 29.95% |
| Support Vector Machine | 27.39% | 28.02% |
| Naive Bayes | 31.27% | 27.53% |
| Logistic Regression | 28.36% | 24.63% |

🏆 
**Best Model:** Random Forest  
**Test Accuracy:** 49.28%

---

#### Random Forest Feature Importance

| Feature | Importance |
|------|------|
| Year | 0.3756 |
| Nationality | 0.2738 |
| Mountain | 0.1938 |
| Month | 0.1568 |

The model indicates that **year and nationality** play the largest role in predicting fatality patterns across mountains.

---

### Changing Fatality Rates Over Time

<p align="center">
  <img src="images/avgdeathsbyperiod_allmountains.png" width="700">
</p>

Fatalities were compared between the early period of expedition (1922-1972) vs the recent period (1973-2022).

| Period | Avg Deaths Per Year |
|------|------|
| Early Period | 10.65 |
| Recent Period | 19.56 |

Despite improvements in climbing technology and forecasting, the average number of yearly fatalities has nearly **doubled**.

This increase is likely driven by the **commercialization of high-altitude mountaineering**, which has dramatically increased the number of climbers attempting major Himalayan peaks.

---

### Key Takeaways

Several patterns emerge from the full Himalayan dataset:

**1. Fatalities show a long-term upward trend**

Linear regression suggests fatalities increase by approximately **0.22 deaths per year**.

**2. Tourism and commercialization likely play a major role**

Average deaths per year have nearly doubled between the early and modern climbing eras.

**3. Predictive models remain limited**

Even advanced machine learning models achieve only moderate accuracy, reflecting the complex and unpredictable nature of mountaineering accidents.

**4. Different mountains show different risk trajectories**

Some mountains such as Everest and Makalu show increasing fatality trends, while others like Annapurna and Manaslu show declining trends.

---
Overall, the data suggests that the growth of high-altitude tourism is likely the largest driver of increasing fatalities rather than changes in environmental risk alone.