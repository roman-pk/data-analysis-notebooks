# Dr. Semmelweis and handwashing

In this analysis, I used Dr. Semmelweis's Vienna General Hospital data sets from the 1840s. They contain monthly and yearly counts of births and of women's deaths from childbed fever. Using them, I explore the effect of mandatory handwashing, introduced in June 1847, on the death rate.

**Result:** the average monthly death rate fell from 10.5% to 2.15%. A two-sample t-test on the monthly rates (t = 5.51, p ≈ 3 × 10⁻⁷) shows the difference is statistically significant.

Data: `monthly_deaths.csv` and `annual_deaths_by_clinic.csv`, from the tables in Semmelweis's 1861 book.
