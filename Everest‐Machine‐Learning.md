## Everest Machine Learning Analysis
---
### Overview

This section explores machine learning models built using Mount Everest fatality data from 2015–2022 combined with weather observations.  
The goal was to determine whether weather conditions, location, and climber characteristics could help predict patterns in Everest fatalities.

Because Everest deaths are relatively rare events and the dataset is small, this analysis focuses more on identifying influential factors and patterns rather than building a perfect predictive model.

---

### Death Distribution by Location

To better understand the dataset used in the models, fatalities were grouped into two categories:

- **Below the Death Zone (< 8000m)**
- **Inside the Death Zone (≥ 8000m)**

#### Below the Death Zone

| Location | Deaths | Altitude (m) |
|------|------|------|
| Hospital | 1 | 1400 |
| Base Camp | 19 | 5364 |
| Camp I | 2 | 6065 |
| Western Cwm | 1 | 6200 |
| Camp 2 | 2 | 6400 |
| Lhotse Face | 1 | 7000 |
| Camp 3 | 1 | 7162 |

#### Inside the Death Zone

| Location | Deaths | Altitude (m) |
|------|------|------|
| Camp 4 | 6 | 8000 |
| Death Zone | 2 | 8200 |
| Balcony | 3 | 8400 |
| South Summit | 8 | 8750 |
| Hillary Step | 4 | 8790 |
| Summit | 1 | 8848 |

The dataset shows a clear concentration of fatalities in the upper sections of the mountain, especially near the **South Summit and Hillary Step**, where climbers face extreme altitude, exhaustion, and limited oxygen.

---

### Machine Learning Model: Predicting Climber Experience

Several classification algorithms were tested to predict the experience level of climbers involved in fatal incidents.

🏆 
**Best Model:** Random Forest  
**Test Accuracy:** 23.08%

Although accuracy is low, this is expected given the small sample size and class imbalance.

#### Classification Performance

| Experience Level | Precision | Recall | F1 Score |
|------|------|------|------|
| Experienced | 0.25 | 0.33 | 0.29 |
| Expert | 0.00 | 0.00 | 0.00 |
| Intermediate | 0.00 | 0.00 | 0.00 |
| Novice | 0.25 | 0.33 | 0.29 |
| Sherpa | 0.00 | 0.00 | 0.00 |

Overall accuracy: **23%**

The limited performance reflects the challenge of predicting experience level using the available datapoints.

---

### Feature Importance

The Random Forest model identifies which variables contributed most to predictions.

<p align="center">
  <img src="images/everest_feature_importance_weather.png" width="700">
</p>

| Feature | Importance |
|------|------|
| Expedition Company | 17.1% |
| Age | 13.4% |
| Location in Meters | 10.5% |
| Wind Speed | 10.1% |
| Surface Pressure | 9.6% |
| Location | 6.7% |
| Nationality | 6.2% |
| Snow Depth | 5.8% |
| Temperature | 5.1% |
| Relative Humidity | 5.1% |
| Cause of Death | 4.9% |
| Precipitation | 3.1% |
| Gender | 2.4% |

Interestingly, **expedition company and age** appear more predictive than direct weather variables, suggesting that human and logistical factors may play a larger role than environmental conditions alone.

---

### Predicting Death Zone vs Below Death Zone

A second model attempted a simpler classification problem:

**Can we predict whether a fatality occurs in the Death Zone (≥8000m)?**

### Model Performance

| Metric | Value |
|------|------|
| Train Accuracy | 100% |
| Test Accuracy | 92.31% |

#### Confusion Matrix

| | Predicted Below | Predicted Death Zone |
|------|------|------|
| Actual Below | 6 | 1 |
| Actual Death Zone | 0 | 6 |

The model performs extremely well on this task because **altitude-related variables strongly differentiate the two classes**.

---

### Weather Severity Analysis

A **Weather Severity Score** was created to categorize weather conditions based on combinations of temperature, wind speed, and precipitation.

#### Weather Severity Distribution

| Severity Score | Count |
|------|------|
| 0 (Low) | 226 |
| 1 (Moderate) | 76 |
| 2 (High) | 6 |
| 3 (Extreme) | 2 |

##### Fatalities by Weather Severity

| Severity | Deaths | Avg Temp | Avg Wind | Most Common Cause |
|------|------|------|------|------|
| 0 | 225 | -26°C | 6.7 m/s | Fall |
| 1 | 76 | -23°C | 8.2 m/s | Avalanche |
| 2 | 6 | -38°C | 9.3 m/s | Fall |
| 3 | 2 | -36°C | 13.3 m/s | Disappearance |

Most fatalities occur under **lower weather severity scores**, reinforcing a key observation from earlier analysis: climbers tend to attempt summits during favorable weather windows.

---

### Model Comparison: Weather vs No Weather Data

To evaluate the usefulness of meteorological variables, models were trained **with and without weather data**.

| Model Configuration | Accuracy |
|------|------|
| Without Weather Data | 38.46% |
| With Weather Data | 23.08% |

Weather variables did not improve predictive performance in this case.

This likely reflects the **small Everest-specific dataset (2015–2022)** rather than the absence of real-world weather effects.

---

### Predicting Death Altitude (Regression)

A regression model was also trained to predict the altitude where fatalities occurred.

| Metric | Value |
|------|------|
| Train R² | 0.910 |
| Test R² | 0.716 |
| Mean Absolute Error | 548 meters |

The model explains approximately **71.6% of the variance in death altitude**, suggesting that features such as location, weather, and expedition factors provide meaningful predictive signal.

---

## Key Takeaways

Several insights emerged from the Everest machine learning experiments:

- **Dataset size is the largest limitation**, with relatively few fatalities available for model training.
- **Human factors (age, expedition company)** appear more predictive than weather variables alone.
- Predicting **Death Zone fatalities is relatively straightforward** due to the strong role of altitude.
- Weather conditions appear to influence **when climbers take risks**, but do not strongly improve predictive accuracy in small datasets.
- Regression models show that **fatality altitude can be predicted with reasonable accuracy**, indicating meaningful relationships between environmental and expedition variables.
---
Overall, the machine learning analysis reinforces a broader conclusion of the project:  
Everest fatalities are driven by a complex interaction of altitude, human decision-making, and environmental conditions, rather than weather alone.