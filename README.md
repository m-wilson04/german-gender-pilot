# Notable Distribution of Grammatical Gender in German Loanwords in R

This project is a pilot study created for a Text & Corpus class to observe if an established correlation (shared sentiment) between gendered German nouns also applies to a set of 50 loanwords. Loanwords were picked at random from popular lists of German words with foreign sources and plotted into a spreadsheet by sentiments commonly shared by gendered nouns. These words were then indexed within the EUROPARL-DE corpus and analyzed using a chi-square test of independence, which determined that there was no significant correlation between the sentiment of each given noun and the gender used for it in the corpus. This is likely due to other factors such as the sound of each word ending.

---

## Files
* [`r_analysis.R`](r_analysis.R) : RStudio code for co-occurence/chi-sq analysis
* [`lehn.csv`](lehn.csv) — Dataset

## 1. Co-occurrence Analysis (`EUROPARL-DE`)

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

## 2. Chi-Square Test

```r
library(dplyr)

lehn <- read.csv("lehn.csv")
selected_data <- lehn %>% select(Sentiment, Gender)

contingency_table <- table(selected_data$Sentiment, selected_data$Gender)
chisq_test <- chisq.test(contingency_table)

print(chisq_test)
```

**Console Output:**
```text
	Pearson's Chi-squared test

data:  contingency_table
X-squared = 38.856, df = 36, p-value = 0.3423
```
