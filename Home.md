# Mountain Deaths Analysis - Full Documentation

Welcome to the complete analysis documentation for the Mountain Deaths Statistical and Machine Learning Study.

## Quick Navigation

📊 **[Statistical Analysis](Statistical-Analysis)** - Regression models, trends, and predictions  
🤖 **[Machine Learning Results](Machine-Learning)** - Classification and prediction models  
🏔️ **[Expedition Company Analysis](Expedition-Analysis)** - Independent vs Commercial comparison  
☁️ **[Weather Analysis](Weather-Analysis)** - Impact of weather on deaths  
📈 **[Visualizations](Visualizations)** - All charts and graphs with detailed explanations  

---

## Project Overview

This project analyzes over 1,500 mountaineering deaths across the world's highest peaks using statistical methods and machine learning.

### Datasets

**1. Historical Deaths (1900s-2022)**
- 1,033 deaths across 14 eight-thousanders
- Variables: Date, nationality, cause of death, mountain, coordinates
- Span: Over 100 years of data

**2. Everest Detailed (2020-2025)**  
- 500 deaths with enriched data
- Variables: Age, gender, experience, altitude, location, route, season, weather conditions, expedition company
- Weather data: Temperature, wind speed, precipitation, humidity, pressure, snow depth

### Research Questions

1. Are deaths increasing or decreasing over time?
2. Which mountains are becoming more/less dangerous?
3. Can we predict cause of death from climber and environmental data?
4. Do independent climbers face different risks than commercial expeditions?
5. How much does weather influence fatalities?
6. Can we predict where on the mountain deaths will occur?

---

## Main Findings Summary

### Deaths Are Increasing Globally
- Overall trend shows 49.87% variance explained (polynomial model)
- Statistically significant (p < 0.001)
- But individual mountains vary widely

### Individual Outcomes Remain Unpredictable
- Best ML model: 53% accuracy (14 mountains), 20% accuracy (Everest with weather)
- Death altitude prediction: Complete failure (R² = -17%)
- Weather adds minimal predictive power (+1.9%)

### The Good Weather Paradox
- **55% of deaths occur in mild weather** (no extreme conditions)
- Altitude sickness dominates regardless of weather
- Perfect conditions create false sense of security

### Commercial vs Independent Climbers
- Commercial: More altitude sickness deaths
- Independent: More disorientation/lost deaths
- Death Zone equally lethal for both

### Everest 2020-2025 Trend
- Deaths declining ~4 per year
- 89.63% variance explained by polynomial model
- Not yet statistically significant (p = 0.052)

---

## Methodology

### Statistical Techniques
- Linear and polynomial regression
- Correlation analysis
- Cross-tabulations
- Chi-square tests
- T-tests for group comparisons

### Machine Learning Models
- Random Forest Classifier
- Gradient Boosting
- Decision Trees
- K-Nearest Neighbors
- Logistic Regression
- Naive Bayes
- Support Vector Machines

### Evaluation Metrics
- **R²**: Variance explained (regression)
- **Accuracy**: Correct predictions (classification)
- **Precision/Recall**: Model performance by category
- **MAE**: Mean Absolute Error (regression)
- **P-value**: Statistical significance

---

## Technologies Used

- **Python 3.x** - Core language
- **pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **matplotlib** - Visualizations
- **seaborn** - Statistical visualizations
- **scikit-learn** - Machine learning models
- **scipy** - Statistical tests
- **cartopy** - Geographic mapping

---

## How to Use This Wiki

**For Quick Insights:**  
Read the main findings summaries at the top of each page

**For Deep Understanding:**  
Work through the Statistical Analysis → Machine Learning → Weather sections in order

**For Specific Topics:**  
Use the navigation to jump directly to:
- Expedition company comparisons
- Weather impacts
- Individual mountain analyses
- Visualization galleries

**For Methodology:**  
Each section includes detailed explanations of methods used

---

## Key Takeaways

1. **Aggregate trends exist** but individual deaths remain unpredictable
2. **Weather is overrated** as a death predictor - altitude sickness kills in good weather
3. **Commercial support helps navigation** but doesn't prevent physiological failures  
4. **Machine learning reveals limits** - some outcomes are fundamentally random
5. **Deaths are declining on Everest** (2020-2025) but not yet proven statistically

---

## Navigation

👉 **Start with [Statistical Analysis](Statistical-Analysis)** to understand the trends  
👉 **Then explore [Machine Learning](Machine-Learning)** to see prediction attempts  
👉 **Deep dive into [Weather Analysis](Weather-Analysis)** for surprising findings  

---

*Last Updated: [Today's Date]*  
*Author: Kerry Wehner*