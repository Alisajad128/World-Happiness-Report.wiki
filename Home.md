## Dataset

welcome to World-Happiness-Report wiki!

This is a university project in data science.

## Topic and the problem statement

World-Happiness-Report is a dataset of information about the all countries around the world, prediction is very important in this dataset because when a person want know about the countries or when a person want to travel to a specific country which have specific attributes, when a person enter the attributes of a country this model will predict the list of countries with that attributes.

## Data Sources and Variable Definitions
- Happiness score or subjective well-being (variable name ladder ): The survey
measure of SWB is from the Feb 26, 2021 release of the Gallup World Poll (GWP)
covering years from 2005 to 2020. Unless stated otherwise, it is the national
average response to the question of life evaluations. The English wording of the
question is “Please imagine a ladder, with steps numbered from 0 at the bottom
to 10 at the top. The top of the ladder represents the best possible life for you
and the bottom of the ladder represents the worst possible life for you. On
which step of the ladder would you say you personally feel you stand at this
time?” This measure is also referred to as Central life ladder, or just life ladder in
our analysis.

- The statistics of GDP per capita (variable name gdp) in purchasing power parity
(PPP) at constant 2017 international dollar prices are from the October 14, 2020
update of the World Development Indicators (WDI). The GDP figures for Taiwan,
Syria, Palestine, Venezuela, Djibouti and Ymen are from the Penn World Table
9.1

GDP per capita in 2020 are not yet available as of December 2020. We
extend the GDP-per-capita time series from 2019 to 2020 using
countryspecific forecasts of real GDP growth in 2020 first from the OECD
Economic Outlook No 108 (December 2020) and then, if missing, forecasts
from World Bank’s Global Economic Prospects (Last Updated: 06/08/2020).
The GDP growth forecasts are adjusted for population growth with the
subtraction of 2018-19 population growth as the projected 2019-20 growth.

- Healthy Life Expectancy (HLE). Healthy life expectancies at birth are based on the
data extracted from the World Health Organization’s (WHO) Global Health
Observatory data repository (Last updated: 2020-09-28). The data at the source
are available for the years 2000, 2005, 2010, 2015 and 2016. To match this
report’s sample period (2005-2020), interpolation and extrapolation are used.

- Social support (or having someone to count on in times of trouble) is the national
average of the binary responses (either 0 or 1) to the GWP question “If you were in
trouble, do you have relatives or friends you can count on to help you whenever you
need them, or not?”

- Freedom to make life choices is the national average of responses to the GWP question
“Are you satisfied or dissatisfied with your freedom to choose what you do with your
life?”

- Generosity is the residual of regressing national average of response to the GWP
question “Have you donated money to a charity in the past month?” on GDP per
capita.

- Corruption Perception: The measure is the national average of the survey
responses to two questions in the GWP: “Is corruption widespread throughout
the government or not” and “Is corruption widespread within businesses or
not?” The overall perception is just the average of the two 0-or-1 responses. In
case the perception of government corruption is missing, we use the perception
of business corruption as the overall perception. The corruption perception at
the national level is just the average response of the overall perception at the
individual level.

- Positive affect is defined as the average of three positive affect measures in
GWP: happiness, laugh and enjoyment in the Gallup World Poll waves 3-7. These
measures are the responses to the following three questions, respectively: “Did
you experience the following feelings during A LOT OF THE DAY yesterday? How
about Happiness?”, “Did you smile or laugh a lot yesterday?”, and “Did you
experience the following feelings during A LOT OF THE DAY yesterday? How
about Enjoyment?” Waves 3-7 cover years 2008 to 2012 and a small number of
countries in 2013. For waves 1-2 and those from wave 8 on, positive affect is
defined as the average of laugh and enjoyment only, due to the limited
availability of happiness.

- Negative affect is defined as the average of three negative affect measures in
GWP. They are worry, sadness and anger, respectively the responses to “Did you
experience the following feelings during A LOT OF THE DAY yesterday? How
about Worry?”, “Did you experience the following feelings during A LOT OF THE
DAY yesterday? How about Sadness?”, and “Did you experience the following
feelings during A LOT OF THE DAY yesterday? How about Anger?”


## Structure of World-Happiness-Report Project


- At first in this project we checked the missing values and handle the it with drop
them.


1- We don’t have missing value in columns of Country name, year and Life
ladder.


2- We have the most missing values (110) in column of Perception of
corruption.


3- We have the less missing values (13) in column of Social support


- We create a model that you can select a specific year between 2005 up to 2019
and the model will print all summary of statistics for that year, it will print the
minimum, average and the maximum of every attributes (Life Ladder, Log GPD
capita, …) for that year.

- We create a model that you can select a specific country between and the model
will print all summary of statistics for that year, it will print the minimum,
average and the maximum of every attributes (Life Ladder, Log GPD capita, …)
for that year.


- We checked some interesting facts about this report like we checked the
countries which have the high Generosity, countries which have the Low Healthy
life expectancy at birth, countries which have the high Social support, countries
which have the high freedom to make life choice and some else interesting facts.

- We create model for prediction with Logistic Regression, In this model the user
will enter all the attributes that require in World-Happiness-Report expect of
Country name and the model will the Country name.



## Authors

Rohullah-Esmatullah  &  Ali Sajad Mohammadi