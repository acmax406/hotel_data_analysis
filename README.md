# Hotel Data Analysis

## Project Overview
worked on a data analysis project to identify the key drivers of hotel ratings across **Bangkok, Singapore, and Kuala Lumpur**, analyzing ~16,000 customer reviews from **102 hotels**. The goal was to quantify which factors most influence overall guest satisfaction and generate actionable insights for improving hotel service quality.

---

## Data Collection & Scraping
- Scraped hotel data using **random sampling** from three cities:
  - Bangkok: 33 hotels, average 159 reviews per hotel
  - Singapore: 18 hotels, average 148 reviews per hotel
  - Kuala Lumpur: 51 hotels, average 170 reviews per hotel
- Addressed **data inconsistencies and sampling limitations**:
  - Sample size capped at 10% of population (affecting Singapore dataset)
  - Some hotels removed post-scraping due to missing or inconsistent reviews
- Ensured **dataset reliability and representativeness** for downstream analysis  

![Hotel Distribution by City](https://user-images.githubusercontent.com/79563144/181500771-840e2779-1a03-4dee-b68e-a5d95655c368.JPG)

---

## Analysis Approach
- Conducted **econometric regression analysis** to quantify the effect of various factors on overall hotel ratings:
  - Rating categories: Cleanliness, Comfort, Facilities, Staff, Value for Money, Location, Wi-Fi
  - Regression coefficients provided **weights of each factor**, indicating relative importance in guest satisfaction
- Performed **data cleaning, preprocessing, and exploratory analysis** to ensure accurate, actionable results  

![Regression Weights by Rating Factor](https://user-images.githubusercontent.com/79563144/181501324-eeb8247d-7464-422a-97d1-02c308e38ca8.JPG)

---

## Key Insights
- **Top drivers of overall satisfaction:** Cleanliness, Facilities, and Comfort
- **Lower-weight factors:** Wi-Fi, though still important, has less association with overall ratings than other categories
- Insights allow hotels to **prioritize operational improvements** that have the largest impact on guest experience  

![Comparison of Cleanliness vs Wi-Fi Ratings](https://user-images.githubusercontent.com/79563144/181501575-37e1b98d-e11a-47fb-8cc5-659b635a2428.JPG)

---

## Impact & Decision Relevance
- Demonstrated **end-to-end project ownership**: data scraping → cleaning → regression analysis → actionable insights
- Quantified **actionable insights** to guide hotel operations strategy and service improvements
- Highlighted **structured problem-solving, analytical rigor, and ability to translate data into business-relevant recommendations**

---

**Technologies & Tools Used:** Python, Pandas, NumPy, Statsmodels, Matplotlib, Seaborn, Excel
