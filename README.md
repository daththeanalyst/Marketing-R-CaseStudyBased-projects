Here is the clean version of your `README.md` without the citations, ready to copy and paste directly into GitHub.

* * * * *

Marketing & Data Analytics Portfolio
====================================

This repository contains three comprehensive data analytics projects completed for the **MSIN0094 Marketing Analytics** module. These projects demonstrate end-to-end analytics capabilities---from calculating Customer Lifetime Value (CLV) and acquisition costs to implementing Machine Learning algorithms (K-Means, Random Forest) and designing causal experiments (A/B testing, Instrumental Variables).

📂 Project 1: Market Entry Strategy & Customer Lifetime Value (CLV)
-------------------------------------------------------------------

Goal: Develop a data-driven market entry strategy for a new Bubble Tea shop ("The Daily Meow") in Canary Wharf.

Tools: R, Excel, 5C Analysis, CLV Modeling.

### Key Features:

-   **Strategic Analysis:** Conducted a **5C Analysis** (Company, Customers, Competitors, Collaborators, Context) to assess market viability.

-   **Acquisition Economics:** Calculated **Customer Acquisition Cost (CAC)** for three channels:

    -   Blanket Mailing (CAC: £30)

    -   Targeted Mailing (CAC: £24)

    -   Search Engine Marketing (SEM) (CAC: £2).

-   **Customer Segmentation:** Analyzed survey data to segment the market into **"Foodies"** vs. **"Non-Foodies"**.

    -   *Foodies:* High retention (85%), high frequency (8 visits/month), high CLV (£162.65).

    -   *Non-Foodies:* Lower retention (70%), low frequency (4 visits/month), low CLV (£26.94).

-   **Profitability Modeling:** Simulated the financial impact of a proposed **Loyalty Program**, projecting a total profit increase of **£11,437** by leveraging high-value customer retention.

* * * * *

📂 Project 2: Targeted Marketing with Machine Learning
------------------------------------------------------

Goal: Optimize a direct marketing campaign for Amazon Prime by identifying high-probability subscribers.

Tools: R (dplyr, ggplot2, caret, rpart), K-Means Clustering, Decision Trees, Random Forest.

### Key Features:

-   **RFM Analysis:** Engineered **Recency, Frequency, and Monetary** (RFM) features and calculated a break-even response rate of **21.46%**.

-   **Unsupervised Learning (K-Means):**

    -   Standardized data and determined optimal $k=4$ using the Elbow Method.

    -   Identified a high-performing cluster with a **26.2% response rate**.

    -   *Result:* ROI of **22.2%**.

-   **Supervised Learning (Decision Tree & Random Forest):**

    -   Trained a Decision Tree (CART) which identified `recency < 10 days` as the primary predictor.

    -   Trained a Random Forest (2000 trees) for comparison.

    -   *Result:* The Decision Tree outperformed all other models with an **ROI of 67.8%**, proving that simpler, interpretable models can sometimes outperform complex "black box" algorithms in specific targeting tasks.

* * * * *

📂 Project 3: Causal Inference & Pricing Strategy
-------------------------------------------------

Goal: Determine the causal drivers of TV sales on Amazon to inform pricing and product strategy.

Tools: R (fixest, modelsummary), Econometrics (IV, 2SLS), A/B Test Design.

### Key Features:

-   **Descriptive Analytics:** Visualized the relationship between Price and Sales, identifying a positive correlation driven by omitted variable bias (quality).

-   **Marketing Mix Modeling:** Built a linear regression model to estimate price elasticity and marketing effectiveness, controlling for brand and tech specs.

-   **Instrumental Variables (IV):**

    -   Addressed endogeneity (simultaneity bias) using **Two-Stage Least Squares (2SLS)**.

    -   Proposed **Global Input Costs** as an instrument to isolate supply-side price variation.

-   **Experimental Design (A/B/N Test):**

    -   Designed a randomized controlled trial (RCT) to test "Cartoon vs. Real Photo" website features.

    -   Defined **User ID modulo randomization** to ensure SUTVA and consistency.

    -   Conducted Power Analysis to determine a required sample size of ~6,300 users per arm.

-   **Natural Experiment (RDD):** Proposed a **Regression Discontinuity Design** exploiting Amazon's star-rating rounding rules (e.g., 4.24 vs 4.26 stars) to measure the causal impact of "social proof" on sales.

* * * * *

### 📬 Contact

-   **Author:** [Your Name]

-   **LinkedIn:** [Link]

-   **Email:** [Email]
