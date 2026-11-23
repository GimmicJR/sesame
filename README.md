# Project 02 Proposal: <Nut Allergies are Evolving>

**Team members:** <Jack Roue>

See the [Project 02 instructions](https://data385.github.io/project/proj02_wholegame.html) for what goes in each section. Bullet points are great. Put any images in an `img/` folder.

## 1. Problem statement

_Who has the problem, what decision or need it involves, why it matters, and what you expect to find._

Being one of the people effected by this allergy that has become more prevalent among both adults and children. Around 0.23% of the US population has a convincing sesame allergy from the last census data. This project will focus on the Western United States and investigate how sesame allergies have changed over time. I also want to compare it with another emerging allergy, sunflower seeds. Understanding these trends and if they have any correlation we can try and predict things about the future of these allergies.
## 2. Research question

_A clear association between a response and at least one predictor variable._
How has the prevalence of sesame seed allergies changed over time in the western states, and can they be used to predict allergy rates in 2030.

## 3. Data acquisition

_In 1-2 sentences, describe the data you intend to collect and how you will get it._

One of my initial sources is Prevalence and Severity of Sesame Allergy in the United States, which uses survey responses from 78,851 U.S. adults and children. The survey was conducted in 2015–2016 and includes information about sesame allergy prevalence and geographic region.
### a. Confirm viability

_Scraping: summarize the "Before You Scrape" checklist. Downloading: citation, link to the documentation, and how the data were originally collected. Collecting it yourself: how you are collecting it and where you are storing it._
I will check the TOS robots.txt and see if I can download the information before I scrape this site. But I dont need to do this because the data is downloadable.

### b. Variables of interest

_If you do not have the data yet, list the variables you plan to collect and the exact question text. Include 1) the variable name, 2) data type 3) description. Use bullet points._
year, sesame_prevalence, allergen, region, population, and age_group.

## 4. Data example

_Scraping: a URL and an annotated screenshot. Downloading: a link to your rendered `data_management.pdf` with `glimpse()`. Collecting: a screenshot of one example row._
https://pmc.ncbi.nlm.nih.gov/articles/PMC6681546/
The study reports sesame allergy prevalence estimates across U.S. Census regions and estimates that 0.23% of the overall U.S. population had a convincing sesame allergy based on its criteria. After collecting the data, I will create a data_management.qmd file that imports and cleans the data. I will render it to data_management.pdf and include glimpse() to demonstrate the structure and variables in the final dataset.
## 5. EDA

_The techniques and functions you plan to use to import, wrangle, visualize, and explore the data, and why each is needed._
tidyverse, ggplot for my libraries. read_csv() and other web sraping functions to import data. Then cleaning the data and grouping it before I plot to show any relations over time.

## 6. Modeling

_The models you plan to use, your response and predictor variables, and why the models fit your research question._
I want to use linear regression te examine the relationship between date and sesame allergies. The predictor will be the year and the response will be the rate of allergy.
lm(sesame_prevalence ~ year, data = allergy_data)
The slope of regression will help find out if the rise of sesame allergy is associated with time.If I find more historical data I will use a fitted regression line to estimate sesame allerigy in 2030 because predicting outside years in the data would be extrapolation.

## 7. Communicate

_How you plan to present your results (website, poster, or short slide presentation)._
Quarto website

## 8. LLM disclaimer

_Whether and how you will use AI tools: the specific tool, its use, and your data protection methods. If you won't use any, say so._
I plan to use ChatGPT as an AI tool during this project. I will use ChatGPT to help troubleshoot code, understand errors, and revise written explanations for clarity. I wont give it any personal identifiable information, private medical information, or other sensitive data as it will all come from public credible sources.
