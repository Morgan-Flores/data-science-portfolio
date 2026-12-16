# World Happiness Project

## Table of Contents
1. [Introduction](#1-introduction)
2. [Data](#2-data)
3. [Analysis](#3-analysis)
4. [Conclusion](#4-conclusion)
5. [Limitations](#limitations)
6. [References](#references)

## 1. Introduction
In this project, I combine World Happiness Report data from 2015 to 2019 with population and land area data that I scraped from the web. I use this combined data to answer three research questions:

1. Which factors are most strongly related to a country's happiness score?
2. Are a country's population and land area related to its happiness?
3. Can a country's happiness score be predicted from these factors, and which type of model predicts it better?

## 2. Data
This project uses two sources of data: World Happiness Report scores from Kaggle, and country population and land area data scraped from [Scrape This Site's country page](https://www.scrapethissite.com/pages/simple/).

### 2.1 World Happiness Report
The happiness data comes from the [World Happiness Report dataset on Kaggle](https://www.kaggle.com/datasets/unsdsn/world-happiness), published by the Sustainable Development Solutions Network. It comes as five separate files, one for each year from 2015 to 2019. The column names differ between years, so I used AI to combine the five files into one file with matching column names (`happiness_2015_2019.csv`).

The combined file has 782 rows, where each row is one country in one year. It covers 168 countries and 10 world regions. Cleaning involved three steps:

- **Missing values:** only 3 rows had missing values (2 missing a region, 1 missing a corruption value), so I removed them, leaving 779 rows.
- **Duplicates:** I checked for duplicate rows and found none.
- **Renaming:** I renamed the corruption column to `gov_trust`, because a higher value means people trust their government more. I also renamed four countries (for example, "Congo (Kinshasa)" to "Democratic Republic of the Congo") so their names match the scraped data.

The six factor columns are not raw measurements like dollars or years. Each one shows how much that factor adds to a country's happiness score.

### 2.2 Country Population and Area (Web Scraping)
I wrote a web crawling script using Selenium to collect each country's name, capital, population, and land area from [Scrape This Site's country page](https://www.scrapethissite.com/pages/simple/). The script opens a Chrome browser, scrolls through the page with random pauses to act more like a person, and collects each value by its class name. This produced 250 countries.

All the scraped values came in as text, so I converted population and area to numbers. There were no missing values or duplicates. A few places, such as small territories, had a population or area of 0, so I left them out of the charts that use a log scale.

### 2.3 Combining the Data
I joined the two datasets on the country name using an inner join, which keeps only countries that appear in both. The happiness data repeats each country once per year, so each country's population and area were copied onto all five of its years. The join kept 768 of the 779 happiness rows.

The 11 rows that were dropped are places whose names did not match between the two sources. Seven were North Cyprus and Somaliland, which were not on the scraped page. The other four came from names that changed between years in the Kaggle data, such as "Trinidad & Tobago" in 2018 and 2019 instead of "Trinidad and Tobago," "North Macedonia" in 2019 instead of "Macedonia," and "Taiwan Province of China" in 2017 instead of "Taiwan." This left 161 countries in the combined data.

Table 1 describes each column in the final, combined dataset.

**Table 1. Data dictionary**

| Column | Type | Source | Description |
|--------|------|--------|-------------|
| `country` | Text | Both | Name of the country |
| `year` | Number | Kaggle | Year of the report (2015 to 2019) |
| `rank` | Number | Kaggle | The country's happiness rank that year (1 = happiest) |
| `score` | Number | Kaggle | Happiness score, the average answer on a 0 to 10 life rating scale |
| `gdp_per_capita` | Number | Kaggle | How much wealth (GDP per person) adds to the happiness score |
| `social_support` | Number | Kaggle | How much having family or friends to count on adds to the score |
| `life_expectancy` | Number | Kaggle | How much healthy life expectancy adds to the score |
| `freedom` | Number | Kaggle | How much freedom to make life choices adds to the score |
| `gov_trust` | Number | Kaggle | How much trust in government (low perceived corruption) adds to the score |
| `generosity` | Number | Kaggle | How much generosity (giving to charity) adds to the score |
| `region` | Text | Kaggle | World region, such as Western Europe |
| `capital` | Text | Scraped | Capital city |
| `population` | Number | Scraped | Number of people living in the country |
| `area` | Number | Scraped | Land area in square kilometers |

## 3. Analysis

### 3.1 Which Factors Are Most Related to Happiness?
> **Wealth has the strongest link to happiness, but health is a close second, and generosity barely matters at all.**

I chose this question because many people assume money is the main reason some countries are happier than others. My hypothesis was that GDP per capita would have the strongest relationship with the happiness score, and that generosity would have the weakest.

To test this, I used the cleaned Kaggle data and calculated the correlation coefficient between the happiness score and each of the six factors. A correlation coefficient runs from -1 to 1. A value close to 1 means the two values rise together, and a value close to 0 means there is little or no relationship. I showed all the correlations in a heatmap, shown in Figure 1, where darker red means a stronger relationship.

The results support my hypothesis. GDP per capita had the strongest correlation with the happiness score (0.79), followed closely by life expectancy (0.74) and social support (0.65). Freedom had a moderate correlation (0.55), and trust in government was weaker (0.40). Generosity had almost no relationship with happiness (0.14).

The heatmap also shows that GDP and life expectancy are strongly related to each other (0.79). This makes sense because wealthier countries can usually afford better health care, so their people tend to live longer, healthier lives. Because the two rise together, it is hard to tell how much of happiness comes from wealth itself and how much comes from the health that wealth can buy.

Overall, the countries with the happiest people tend to be wealthy, healthy, and socially connected. Generosity, on the other hand, varies a lot between countries regardless of how happy they are.

![Figure 1. Correlation heatmap](images/figure1_correlation_heatmap.png)

*Figure 1. Correlation between the happiness score and each factor (heatmap from the project notebook).*

### 3.2 Are Population and Land Area Related to Happiness?
> **A country's population and land area have almost no relationship with how happy its people are.**

Many of the happiest countries in the world, such as Iceland, Denmark, and Finland, are small. This made me wonder whether smaller countries are happier, maybe because it is easier to build trust and support in a smaller society. My hypothesis was that countries with smaller populations would have higher happiness scores. This question uses the scraped population and area data, which is why I combined it with the Kaggle data.

I used the combined dataset and averaged each country's happiness score across the five years, giving one score for each of 161 countries. Because a few countries are extremely large (China and India each have over a billion people), I compared happiness to the log of population and area. This keeps the largest countries from overpowering the results. I then split the countries into four equal groups by population and compared their scores using a box plot, shown in Figure 2.

The results did not support my hypothesis. The correlation between happiness and population was -0.09, and between happiness and area it was -0.11. Both are close to 0, which means almost no relationship. The box plot tells the same story. The smallest countries (under 4.4 million people) had a median score of 5.66, but the largest countries (over 29 million) were close behind at 5.37. The middle groups did not follow a pattern either. Every group includes both very happy and very unhappy countries.

![Figure 2. Happiness by population group](images/figure2_population_boxplot.png)

*Figure 2. Average happiness score by population group (`world_happiness_merged.csv`, 161 countries, scores averaged 2015–2019). Each dot is a country.*

Small countries like Iceland and Luxembourg are very happy, but so are large countries like the United States (7.00) and Brazil (6.66). Meanwhile, India, the second-largest country in the data, has one of the lower scores (4.30). These results suggest that what happens inside a country, such as its wealth, health, and freedom, matters much more than its size. This matches the model results in Section 3.3, where population and area had some of the smallest effects.

### 3.3 Can Happiness Be Predicted, and Which Model Does It Better?
> **A linear regression model predicted happiness scores more accurately than a random forest, with predictions off by about half a point on average.**

After seeing how strongly the factors relate to happiness in Section 3.1, I wanted to know whether they could be used together to predict a country's score. I compared two types of models. A random forest combines hundreds of decision trees and can find complicated patterns. A linear regression fits a straight-line relationship between each factor and the score. My hypothesis was that the random forest would predict better because it can handle more complicated patterns.

I used the combined dataset (768 rows) and gave both models the six factors plus population and area. I removed the score, rank, and year, along with text columns like country and region. I then split the data so that 80% was used to train the models and 20% was used to test them. I kept every year of a country in the same group, so a model could never learn a country's 2015 score and then be tested on that same country in 2016. This makes the test a fair check of how well the models work on countries they have never seen.

I measured the models in two ways. **R²** shows how much of the difference in happiness scores between countries the model explains, where 1 is perfect. **MAE** (mean absolute error) shows how far off the predictions are on average, in happiness points. The results are shown in Table 2.

**Table 2. Model results on the test data**

| Model | R² | MAE (points) |
|-------|:--:|:------------:|
| Linear regression | 0.76 | 0.47 |
| Random forest | 0.71 | 0.51 |

The results did not support my hypothesis. The linear regression explained 76% of the differences in happiness scores, compared to 71% for the random forest. Its predictions were also off by less on average (0.47 points compared to 0.51). Since happiness scores range from about 2.7 to 7.8, an error of about half a point is small.

My first linear regression scored an R² of about 0, meaning it was no better than guessing the average score for every country. The problem was that population and area are millions of times larger than the factor values, which run from 0 to about 2. This caused the model to ignore the six factors. I fixed this by scaling all features to the same range before training (using `StandardScaler`), which brought the R² up to 0.76.

The linear model likely did better because of how the data is built. As explained in Section 2.1, each factor column shows how much that factor adds to the score, so the factors add up to most of the score. A straight-line model fits this kind of relationship naturally, while the random forest must approximate it with many small steps. Figure 3 compares the linear model's predicted scores to the actual scores for the test countries. Points close to a diagonal line are accurate predictions.

![Figure 3. Actual vs. predicted happiness scores](images/figure3_actual_vs_predicted.png)

*Figure 3. Actual vs. predicted happiness scores, linear regression (from the project notebook).*

To see which features the linear model relied on most, I looked at its coefficients, shown in Figure 4. Because I scaled every feature to the same range, the coefficients can be compared directly. Each one shows how much the predicted score changes when that feature goes up by a typical amount (one standard deviation), with all other features held the same.

![Figure 4. Linear regression coefficients](images/figure4_coefficients.png)

*Figure 4. How much each feature changes the predicted happiness score in the linear model (`world_happiness_merged.csv`, standardized coefficients, trained on 608 rows).*

GDP per capita had the largest effect (+0.48 points), followed by life expectancy (+0.28) and freedom (+0.19). Population had a small negative effect (-0.07), and area and generosity had small effects as well. Social support had a strong correlation with happiness in Section 3.1, but a smaller effect here (+0.14). This is likely because social support overlaps with GDP, so once the model accounts for wealth, social support adds less new information.

## 4. Conclusion
> **Happiness is shaped much more by how people live inside a country, mainly its wealth and health, than by how big the country is.**

In this project, I looked at what separates happier countries from less happy ones, using World Happiness Report data from 2015 to 2019 and scraped country data. My findings for each research question were:

1. **Which factors are most strongly related to a country's happiness score?** GDP per capita had the strongest relationship (0.79), followed closely by life expectancy (0.74) and social support (0.65). Generosity had almost no relationship (0.14). This supported my hypothesis.
2. **Are a country's population and land area related to its happiness?** No. Both had correlations close to 0, and countries of every size ranged from very happy to very unhappy. This did not support my hypothesis that smaller countries are happier.
3. **Can a country's happiness score be predicted, and which model predicts it better?** Yes. A linear regression explained 76% of the differences in happiness scores and was off by about 0.47 points on average. It beat the random forest, which did not support my hypothesis.

Together, these results tell a consistent story. The same factors that were most related to happiness in Question 1, GDP and life expectancy, were also the ones the model relied on most in Question 3. Population and area showed no relationship in Question 2 and had some of the smallest effects in the model. One caution is that the six factors are pieces that add up to the happiness score, so these results show how the score is built rather than proving what causes happiness.

## Limitations
- Population and area come from a single snapshot on the scraped website, so the same values were used for all five years.
- 11 rows were lost in the join because of country names that did not match, and some territories were missing from the scraped data.
- The six factor columns are estimated contributions to the score, not raw measurements, which makes it hard to say what truly causes happiness.
- The models were tested on one split of the data, so the results could change slightly with a different split.

## References
1. Sustainable Development Solutions Network. *World Happiness Report dataset, 2015–2019.* Kaggle. https://www.kaggle.com/datasets/unsdsn/world-happiness
2. World Happiness Report. https://worldhappiness.report/
3. Scrape This Site, "Countries of the World: A Simple Example." https://www.scrapethissite.com/pages/simple/
4. Python libraries used: pandas, Selenium, seaborn, Matplotlib, and scikit-learn.
