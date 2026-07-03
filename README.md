# Titanic Data Science: Exploratory Data Analysis (EDA)

This repository contains a comprehensive Exploratory Data Analysis (EDA) on the classic Titanic passenger dataset (1,309 passengers). The objective of this project is to uncover underlying demographic patterns, analyze socioeconomic indicators, and determine the structural drivers that dictated a passenger's likelihood of survival.

---

## 📊 Key Insights & Discoveries

## Correlation Matrix
<img width="706" height="597" alt="image" src="https://github.com/user-attachments/assets/5c373c7c-cab6-434b-94b8-b1cdbb5c824a" />
The positive correlation (r = 0.40) would indicate that females were more likely to survive.

## Survival Count
<img width="580" height="455" alt="image" src="https://github.com/user-attachments/assets/1b7a714c-413e-4ccc-8138-2d337341ae50" />

## Survival by Gender
<img width="540" height="393" alt="image" src="https://github.com/user-attachments/assets/3e19bd4c-03b6-4764-9517-896662f19616" />

Out of all the male passengers on board, the vast majority did not survive. Only a tiny fraction (the orange bar) managed to make it onto lifeboats.

A significantly higher percentage of female passengers survived compared to their male counterparts.

## Survival by Passenger Class
<img width="540" height="393" alt="image" src="https://github.com/user-attachments/assets/62b169b2-33c3-449f-852d-04c18577158e" />

# Interpretation
First-class passengers had a significantly higher survival rate compared to any other group. While more people still tragically perished or survival was close to a split, your chance of making it onto a lifeboat was exponentially higher if you held a first-class ticket.

Second-class passengers had a tougher time securing lifeboat spots than those in First Class, resulting in a lower overall survival rate, though they still fared significantly better than Third Class.

Third-class (steerage) passengers bore the absolute brunt of the tragedy. The vast majority of them did not survive. This was due to a combination of factors: their cabins were located deep within the lower decks of the ship, making it difficult to navigate up to the boat deck, and evacuation priority was heavily skewed toward the wealthy.

## Pairplot
<img width="1067" height="986" alt="image" src="https://github.com/user-attachments/assets/b0230d73-9f3b-4776-9ed1-c2d6832fed76" />

# Interpretation
The Pairplot generated at the end of your notebook, here is the comprehensive interpretation of the relationships among the numerical variables (Age, Fare, sibsp, and Parch), colored by survival status:

Diagonal Plots (Univariate Distributions by Survival)
Age Distribution: The overlapping curves show that while survival spans all age groups, the orange curve (Survived) has a distinct, higher peak for infants and young children on the far left, while the blue curve (Did Not Survive) heavily dominates the young adult range (20 to 30 years old). Fare Distribution: The density plot for fare reveals that non-survivors are heavily concentrated at the lowest price points (a sharp, tall blue spike at the bottom), whereas the survival curve has a much wider, flatter tail that extends into the higher fare amounts.

Family Variables (SibSp & Parch): Both distributions show massive spikes at 0, but the orange survival line maintains a steadier presence for small counts (1 to 3), whereas the blue line completely dominates the extreme right tail (large families).

Scatter Plots (Bivariate Relationships)
Fare vs. Age: There is a clear visual cluster of orange points (Survivors) occupying the top half of the plot where fares exceed 100, regardless of the passenger's age, confirming that wealth was a stronger shield than youth.

Family Size vs. Extreme Fares: The ultra-high fare outliers (the points stretching up to 512.33) are exclusively clustered at very low sibling/spouse (sibsp) and parent/child (Parch) counts, indicating that the wealthiest passengers on board were mostly traveling alone or in pairs rather than as part of massive family units.

Survival Cleavage in Large Families:** In the grid plots matching Age against sibsp or Parch, the data points representing large numbers (5 or more family members) are almost entirely blue, visually demonstrating how difficult evacuation was for large groups across all ages.





The analysis reveals that the distribution of survivors on the Titanic was highly systematic and governed by three primary pillars rather than random chance:

*   **Gender Bias ("Women and Children First"):** Gender is the single strongest demographic predictor of survival (r = 0.40). The vast majority of male passengers perished (734 dead vs. 109 survived), while female passengers had a vastly superior survival rate, resulting in an even split (233 dead vs. 233 survived).
*   **Socioeconomic Shielding (Class & Fare):** Wealth bought safety. Third-class passengers suffered catastrophic losses (590 dead vs. 119 survived**). Conversely, First-class passengers yielded drastically higher relative survival rates. Within *every single class tier*, survivors consistently paid a higher average fare than those who perished.
*   **Age & Family Dynamics:** Age acted as a shield at the extremes; infants and young children achieved the highest relative survival rates. Additionally, small families (2 to 4 members) held a distinct survival advantage over completely solitary travelers (who died in the highest absolute numbers) and large families (5+ members who faced coordination chaos).

---

## 🛠️ Data Summary & Profile

*   **Dataset Size:** 1,309 rows × 9 cleaned columns.
*   **Target Variable:** Survived (Highly imbalanced at an approximate 3:1 mortality-to-survival ratio).
*   **Age Demographics:** Predominantly young adults with a unimodal peak between 20 and 30 years old (Mean: ~29.5 years; Range: 0.17 to 80 years).
*   **Fare Distributions:** Heavily skewed to the right. 75% of passengers paid 31.27 or less, making premium luxury tickets (stretching up to 512.33) extreme statistical outliers.

---
