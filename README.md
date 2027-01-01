# Grammatical Gender and Semantic Category in German Loanwords in R

This pilot study, created for a Text & Corpus Analysis class, asks whether the semantic categories shared by gendered German nouns also hold for a small set of 50 loanwords (33 with gender data in the corpus). Loanwords were picked by hand from various online lists of borrowed German terms and coded by semantic category in a spreadsheet. Gender data from the EUROPARL-DE corpus were available for 33; the other 17 are commented out with `#` in the dataset and excluded. The test found no significant association; the sample is too small to support conclusions.

The code here was reproduced from a paper written about the study.

---
## Requirements
- R (RStudio 2025.09.0 Build 387)
- R packages `polmineR` and `dplyr`
- A local, registered copy of the EUROPARL-DE corpus

## Files
* [`r_analysis.R`](r_analysis.R) : RStudio code for co-occurence/chi-sq analysis
* [`loanwords.csv`](loanwords.csv) : Dataset

Column | Description\
SourceLanguage | Language the word was borrowed from (as a German adjective)\
Loanword | German loanword\
SemanticCategory | Semantic category assigned by hand, one per word: mechanical, food, mythological, structure, technological, phrase, nature, currency, person, activity\
Article | Grammatical gender as the article der/die/das; NA if none found in use

## 1. Co-occurrence Analysis (`EUROPARL-DE`)
This step lists words in the five positions before the German loanword *Roboter*. It is exploratory and used as a case study.
```r
library(polmineR)

roboter_co <- cooccurrences(
  "EUROPARL-DE",
  query = "Roboter",
  left = 5,
  right = 0,
  method = "chisquare",
  verbose = FALSE
)

roboter_df <- as.data.frame(roboter_co)
head(roboter_df)
```

**Console Output:**
```text
             word word_id count_partition count_coi count_ref      exp_coi
1 Außerirdischen  155221               3         1         2 3.603673e-06
2        fügsame  259001               3         1         2 3.603673e-06
3        Roboter   93940               9         1         8 1.081102e-05
4       Fabriken   22158             147         1       146 1.765800e-04
5      bekannten    6751             639         1       638 7.675823e-04
6    Einwanderer   25060            1068         1      1067 1.282908e-03
```
The rows shown each co-occur with *Roboter* only once, so they do not support conclusions about its usage or gender.

## 2. Simulated Chi-Square Test
```r
library(dplyr)

loanwords <- read.csv("loanwords.csv", comment.char = "#")
selected_data <- loanwords %>% select(SemanticCategory, Article)
contingency_table <- table(selected_data$SemanticCategory, selected_data$Article)

#Run a simulated chi-sq test, since N is so small
set.seed(123)
chisq_test <- chisq.test(contingency_table, simulate.p.value = TRUE, B = 10000)
print(chisq_test)
```

**Console Output:**
```text
	Pearson's Chi-squared test with simulated p-value (based on 10000 replicates)

data:  contingency_table
X-squared = 22.285, df = NA, p-value = 0.3284
```
