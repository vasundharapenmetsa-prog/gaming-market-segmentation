# Gaming Market Segmentation & Pricing Strategy

Segmented 1,200+ video game consumers into actionable personas using factor analysis and clustering, then developed a data-driven product recommendation and pricing strategy for a $120B gaming industry.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

---

## Business Problem

Athena Softworks, a mid-size game studio, needed to identify which consumer segment to target for their next game launch and what price point would maximize revenue. With a saturated gaming market valued at $120.1B globally, understanding player motivations and willingness to pay was critical to making a profitable go-to-market decision.

## Methodology

### 1. Survey Design & Data Collection
- Analyzed survey data from **1,200+ respondents** covering gaming preferences, play frequency, spending habits, and psychographic motivators
- 40-item Likert-scale survey capturing player motivations across multiple dimensions

### 2. Factor Analysis
- Applied **Exploratory Factor Analysis (EFA)** with varimax rotation to reduce 40 survey items into interpretable latent factors
- Validated factor structure using **Kaiser-Meyer-Olkin (KMO) test = 0.87** and Bartlett's test of sphericity
- Identified **5 core motivation factors**: Competition, Immersion, Social Play, Achievement, and Creativity

### 3. Customer Segmentation
- Used factor scores as inputs for **K-Means clustering** to group respondents into distinct player personas
- Evaluated cluster quality using silhouette scores and within-cluster sum of squares
- Identified **5 player segments**: Epic Voyagers, Social Strategists, Casual Explorers, Competitive Warriors, and Creative Builders

### 4. Pricing Optimization
- Applied **Gabor-Granger pricing methodology** to estimate willingness to pay across segments
- Modeled price-demand curves per segment to identify optimal price point
- Recommended **$34 price point** for target segment based on revenue maximization

## Key Results

| Metric | Value |
|--------|-------|
| Player segments identified | 5 distinct personas |
| KMO score (factor validity) | 0.87 |
| Recommended target segment | "Epic Voyagers" (28% of market) |
| Optimal price point | $34 |
| Recommended product | Story-driven RPG ("Seraph Guardians") |

## Project Structure

```
gaming-market-segmentation/
|-- notebooks/
|   |-- 01_eda_and_data_cleaning.ipynb
|   |-- 02_factor_analysis.ipynb
|   |-- 03_clustering_and_segmentation.ipynb
|   |-- 04_pricing_analysis.ipynb
|-- data/
|   |-- athena_survey_data.csv
|-- reports/
|   |-- final_presentation.pdf
|-- README.md
```

## Tools Used

**Languages:** Python
**Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn, scipy, factor_analyzer
**Techniques:** Factor Analysis (EFA), K-Means Clustering, Gabor-Granger Pricing, Market Sizing
**Domain:** Marketing Analytics, Consumer Research, Product Strategy

## Key Takeaways

- Factor analysis is powerful for reducing high-dimensional survey data into business-interpretable segments
- Combining segmentation with pricing analysis creates a complete go-to-market recommendation — not just "who to target" but "what to charge"
- The "Epic Voyagers" segment showed the highest engagement and spending potential, making them the ideal launch audience

---

*Duke University — MQM Program | Marketing Intelligence*
