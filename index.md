---
layout: default
title: Home
---


---
layout: default
title: World Happiness & Human Development
---

# World Happiness and Human Development

There are different ways to measure how well a country is performing and what needs to change. Therefore, different organizations created distinct indicators to record changes in a country. For example, there is GDP, which measures the value of all final goods and services produced within a country over a specific time period, usually a year. So, GDP tells us how much a country produces, but not how people are living. Therefore, there have been a variety of indices created to address that gap and find a way to collect data to show a bigger picture. 

One of the indices that came as a result to oppose only measuring the monetary aspects of a country is the Happiness Index, which is a self-reported survey where people rank how happy they are from 0-10, given how they feel about human well-being and social support rather than only relying on GDP. Another indicator that challenges the idea of measuring only economic indicators is the Human Development Index (HDI) measured by UNDP, which includes life expectancy, average schooling years, and gross national income per capita. They measure different things, but they share a common goal: collecting data on happiness and development to understand how people live in specific countries, what areas of public life they do well in, and where they need improvement. As Economics students, Sol and I have been taught how to use economic data and understand it to interpret the conditions of different countries; often, HDI and the Happiness Index stay outside of the picture. Therefore, we wanted to move away from purely economic data and explore different indices and discover the story behind them and how well they reveal the living standards in different countries. 

## Now that you got an idea of how happiness is measured, what do you think is the happiest country in the world? Give it a try :) 
<iframe src="globe_game (5).html" width="100%" height="700" frameborder="0"></iframe>

## Explanatory Data Anlysis
For our project, we collected data from two main sources: the World Bank, from which we selected 15 socioeconomic indicators, and Our World in Data, which we obtained happiness scores from the World Happiness Report and the Human Development Index (HDI) from UNDP. Using the data cleaning and merging techniques we learned in class, we created a final dataset covering 2012–2025, with 218 economies, 3,051 rows, and 22 columns. It is important to note that the 218 economies represent entities classified by the World Bank, including countries and territories, rather than exclusively independent countries. Since some economies have incomplete data, we excluded observations with missing or insufficient information depending on each research question to ensure more meaningful and reliable comparisons in some questions.

Our analysis then shows noticeable differences in both happiness levels and their distributions across regions. Some regions, particularly North America, tend to have higher happiness scores with relatively little variation. In contrast, regions such as the Middle East, North Africa, Afghanistan, and Pakistan exhibit a much wider distribution of happiness scores. This suggests that countries within the same geographical region do not necessarily experience similar levels of well-being.

For happiness score group by income group, the low income countries suggests lower happiness score while the high income countries experiences higher happiness score. However, the overlapping distributions might suggest that income alone does not determine happiness, and other economic and social factors may also play an important role.

## Q1: What is the relationship between HDI and Happiness Index?


Since HDI and the Happiness Score are similar on different levels, we wanted to understand whether there is any relationship between them. We hypothesize that countries with a higher Human Development Index will have a higher happiness score, and most of the countries with higher happiness levels will be high-income countries. 

To understand this relationship, we conducted a correlation analysis between these two indices and recorded it as a scatterplot that shows the correlation over the years. We can see that throughout the years, the Pearson correlation coefficient between HDI and Happiness Index was high and positive, around 0.80.

- The correlation line 


Even though this correlation is strong, we cannot imply that development causes more happiness, which is why we want to further investigate this relationship. We were curious to see whether this relationship holds within groups of similar income level countries? That is why we wanted to break it down by income level. 

- By income level

Now, we can see that the relationship changes if we compare countries with different income levels. From the further analysis, we can see that the richer countries tend to score higher on both HDI and Happiness Score. Upper- and middle- income countries show no relationship at all. Once countries reach a similar level of income, higher HDI does not immediately mean higher happiness. 

## Q2: Which countries are becoming happier and which ones are becoming worse?



<!-- repeat for Q3–Q6 -->

## Q3: Is the happiness gap shrinking?

We were curious to see whether the happiness gap between the happiest and the least happy country changed and how. Therefore, we created a fan-shaped diagram, where the line in the middle shows the average happiness score, and the light blue area shows the range of happiness scores reported by all countries. The darker blue area in the middle is 50% of the countries (25th to 75th percentile of happiness score). We can see that the gap is widening in the first diagram, but we notice that the gap became wider after 2020, so we wanted to further investigate our dataset. 

We discovered that Afghanistan was an outlier in our data, as after the Taliban came to power in 2021, the living standards significantly decreased, which skewed our results. Therefore, we created another diagram by removing data from Afghanistan, so that we can see if there have been any changes in the happiness gap. The second visualization shows that the happiness gap is actually shrinking, as countries that were less happy are becoming happier, meaning living standards are increasing.   

However, it is still important to acknowledge that the sharpest decline comes from  countries where political instability, financial crisis, and internal conflicts, such as Afghanistan, Ukraine, and Lebanon. It is important to keep these contexts in mind when looking at the global data and talking about happiness and development. 

## Q4: What factors associated with happiness and human development for countries? 

## Q5: Which countries  are happier (or less happy) than their development predicts? 




## Q6: Does a country's level of happiness predict the stability of its happiness over time?

## Test yourself
<iframe src="quiz.html" width="100%" height="600" style="border:0"></iframe>

## Data & code
- [Cleaning notebook](Final_Project_Cleaning.ipynb)
- [Questions 1, 5, 6](Questions_1,5,6.ipynb)
- [Questions 2, 3, 4](Q2,3,4.ipynb)
- [Dataset (CSV)](world_data.csv)

