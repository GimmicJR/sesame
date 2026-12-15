# Project 02: <Sesame Allergen Recalls>

**Team members:** <Jack Roue>

See the [Project 02 instructions](https://data385.github.io/project/proj02_wholegame.html) for what goes in each section. Bullet points are great. Put any images in an `img/` folder.

## 1. Problem Statement

As someone with a sesame allergy, I understand the importance of accurate food labeling and the risks associated with undeclared allergens. Sesame became the ninth major food allergen recognized under federal labeling requirements in January 2023.

My original proposal focused on predicting the future prevalence of sesame allergies. However, after researching available datasets, I found that there was not enough accessible historical data to support that research question.

I decided to instead investigate FDA food recalls involving sesame and other major allergens. Understanding these recall patterns could help consumers and food manufacturers better understand the factors associated with serious food recalls.

## 2. Research Question

How does the likelihood of a Class I food recall differ between sesame-related recall events and events involving other major food allergens?

A secondary question is whether the number of identified allergens is associated with the likelihood of a Class I recall.

## 3. Data Acquisition

The data were downloaded from the FDA Food Recall Enforcement Reports through openFDA in JSON format and imported into RStudio using the `jsonlite` library.

- [FDA Food Recall Enforcement Reports](https://open.fda.gov/apis/food/enforcement/)
- [Dataset Download](https://open.fda.gov/apis/food/enforcement/download/)
- [Variable Documentation](https://open.fda.gov/apis/food/enforcement/searchable-fields/)

### A. Confirm Viability

The dataset is publicly available through the FDA and originates from its Recall Enterprise System, which documents information about recalled products, reasons for recalls, and recall classifications.

The original dataset contained 29,673 observations and 25 variables. After filtering for potentially allergen-related recalls and grouping records by event ID, my final dataset contained 2,348 recall events.

This exceeds the minimum requirement of 200 observations and contains both categorical and quantitative variables.

The raw and cleaned datasets are stored locally in the data directory and excluded from GitHub using `.gitignore`.

### B. Variables of Interest

| Variable | Data Type | Description |
|---|---|---|
| `event_id` | Identifier | Unique identifier for a recall event |
| `allergen_group` | Categorical | Sesame or other major allergens |
| `class_one` | Categorical | Whether any included record within an event was classified as Class I |
| `allergen_count` | Quantitative | Number of identified major allergens in an event |
| `product_count` | Quantitative | Number of included product records per event |
| `sesame` | Categorical | Whether sesame was identified |
| `milk` | Categorical | Whether milk was identified |
| `peanut` | Categorical | Whether peanuts were identified |
| `wheat` | Categorical | Whether wheat was identified |
| `soy` | Categorical | Whether soy was identified |
| `egg` | Categorical | Whether eggs were identified |
| `tree_nut` | Categorical | Whether tree nuts were identified |
| `fish` | Categorical | Whether fish was identified |
| `shellfish` | Categorical | Whether shellfish was identified |

## 4. Data Example

The original and cleaned datasets can be viewed using `glimpse()` in my data management document.

- [Data Management Code](data_management.qmd)
- [Rendered Data Management PDF](data_management.pdf)

The following table shows how the number of observations changed throughout the data preparation process.

| Data Preparation Stage | Observations |
|---|---:|
| Original FDA records | 29,673 |
| Filtered allergen records | 6,298 |
| Unique recall events | 2,348 |
| Sesame-related events | 87 |
| Other allergen events | 2,261 |

Each row in the final dataset represents one recall event rather than an individual product record.

## 5. Exploratory Data Analysis

I used the following techniques to import, clean, explore, and visualize the data:

- `fromJSON()` to import the original FDA dataset.
- `glimpse()` to examine the structure and variable types.
- `select()` to keep relevant variables.
- `str_to_lower()` to standardize recall descriptions.
- `str_detect()` and `filter()` to identify potentially allergen-related recalls.
- `mutate()` to create allergen indicators, allergen counts, and recall severity variables.
- `group_by()` and `summarize()` to combine product records sharing the same event ID.
- `count()` and `arrange()` to examine recall frequencies and repeated events.
- `pivot_longer()` to compare all nine major allergens.
- `tbl_summary()` to summarize categorical and quantitative variables.
- `ggplot()` and `geom_bar()` to visualize recall frequency and severity.

I used proportional bar charts to compare recall severity because the number of sesame-related events was considerably smaller than the number involving other major allergens.

## 6. Modeling

I used logistic regression because my response variable was binary: whether a recall event met my definition of Class I severity.

My first event-level model examined the relationship between sesame involvement and recall severity.

```r
model3 <- glm(
  class_one ~ sesame,
  data = recall_events,
  family = binomial
)
```

My second event-level model included the number of identified allergens as an additional explanatory variable.

```r
model4 <- glm(
  class_one ~ sesame + allergen_count,
  data = recall_events,
  family = binomial
)
```

I used odds ratios and p-values to interpret the relationships between the explanatory variables and recall severity.

I also evaluated the multiple logistic regression model by comparing its predicted classifications with the actual classifications and calculating its accuracy relative to a majority-class baseline.

## 7. Communicate

The results of this project are communicated through a written Quarto research report and a short slide presentation.

The presentation focuses on the research question, data preparation, differences between major allergens, logistic regression results, model performance, recommendations, and limitations.

### Key Findings

- Sesame-related recall events had a Class I proportion of 42.5%, compared with 51.0% for other major allergens.
- Grouping product records by event ID reversed the direction of the observed relationship between sesame and recall severity.
- Sesame involvement was not a statistically significant predictor of recall severity at the 5% significance level.
- Each additional identified allergen was associated with approximately 10% higher estimated odds of a Class I event, holding sesame involvement constant.
- The multiple logistic regression model achieved 51.19% in-sample accuracy, compared with a baseline accuracy of 50.72%.

These results suggest that allergen type and count alone are not strong predictors of recall severity.

### Final Report

- [Research Report — PDF](report.pdf)
- [Research Report — HTML with R Code](report.html)
- [Quarto Report Source](report.qmd)

## 8. LLM Disclaimer

In my original proposal, I stated that I planned to use ChatGPT to help troubleshoot R code, understand errors, and revise written explanations for clarity.

During the project, I also used ChatGPT to help identify a more accessible data source, refine my research question, organize my data preparation process, and sometimes suggest correct visualizations. I ran the analysis in RStudio, reviewed the outputs, and used the results from my own analysis as the basis for the findings presented in this report.

I did not provide private medical records or sensitive personal data to the AI tool. The analysis was based on publicly available FDA records and outputs generated from those records.