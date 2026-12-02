Massachusetts Highway Stops
================
Zara Coakley
2026-12-1

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Vis](#vis)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
  - [Further Reading](#further-reading)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(broom)
```

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it
filename <- "~/Documents/Data Science/data-science-FA26/challenges/data/yg821jf8611_ma_statewide_2020_04_01.rds"
df_data <- readRDS(filename)
```

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
glimpse(df_data)
```

    ## Rows: 3,416,238
    ## Columns: 24
    ## $ raw_row_number             <chr> "1", "2", "3", "4", "5", "6", "7", "8", "9"…
    ## $ date                       <date> 2007-06-06, 2007-06-07, 2007-06-07, 2007-0…
    ## $ location                   <chr> "MIDDLEBOROUGH", "SEEKONK", "MEDFORD", "MED…
    ## $ county_name                <chr> "Plymouth County", "Bristol County", "Middl…
    ## $ subject_age                <int> 33, 36, 56, 37, 22, 34, 54, 31, 21, 56, 56,…
    ## $ subject_race               <fct> white, white, white, white, hispanic, white…
    ## $ subject_sex                <fct> male, male, female, male, female, male, mal…
    ## $ type                       <fct> vehicular, vehicular, vehicular, vehicular,…
    ## $ arrest_made                <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ citation_issued            <lgl> TRUE, FALSE, FALSE, FALSE, TRUE, TRUE, TRUE…
    ## $ warning_issued             <lgl> FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALS…
    ## $ outcome                    <fct> citation, warning, warning, warning, citati…
    ## $ contraband_found           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_drugs           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_weapons         <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_alcohol         <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ contraband_other           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ frisk_performed            <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ search_conducted           <lgl> FALSE, TRUE, FALSE, FALSE, FALSE, FALSE, FA…
    ## $ search_basis               <fct> NA, other, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ reason_for_stop            <chr> "Speed", NA, NA, NA, NA, "Speed", NA, NA, N…
    ## $ vehicle_type               <chr> "Passenger", "Commercial", "Passenger", "Co…
    ## $ vehicle_registration_state <fct> MA, MA, MA, MA, MA, MA, MA, MA, MA, MA, MA,…
    ## $ raw_Race                   <chr> "White", "White", "White", "White", "Hispan…

**Observations**:

- What are the basic facts about this dataset?
- The dataset has \>3 million rows and 24 columns. It includes
  information about vehicle stops, including date, location, demographic
  information of the person who was stopped, if any contraband was
  found, vehicle type, and reason for stop.

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race
df_data %>%
  pull(subject_race) %>%
  unique()
```

    ## [1] white                  hispanic               black                 
    ## [4] asian/pacific islander other                  <NA>                  
    ## [7] unknown               
    ## Levels: asian/pacific islander black hispanic white other unknown

``` r
df_data %>%
  pull(raw_Race) %>%
  unique()
```

    ## [1] "White"                                        
    ## [2] "Hispanic"                                     
    ## [3] "Black"                                        
    ## [4] "Asian or Pacific Islander"                    
    ## [5] "Middle Eastern or East Indian (South Asian)"  
    ## [6] "American Indian or Alaskan Native"            
    ## [7] NA                                             
    ## [8] "None - for no operator present citations only"
    ## [9] "A"

**Observations**:

- What are the unique values for `subject_race`?
  - white, hispanic, black, asian/pacific islander, other, NA, unknown
- What are the unique values for `raw_Race`?
  - White, Hispanic, Black, Asian or Pacific Islander, Middle Eastern or
    East Indian (South Asian), American Indian or Alaskan Native, NA,
    None - for no operator present citations only, and “A”
- What is the overlap between the two sets?
  - white, hispanic, black, asian/pacific islander
- What is the difference between the two sets?
  - The raw_Race set contains more races: Middle Eastern or East Indian
    (South Asian) and American Indian or Alaskan Native.

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.

df_data %>%
  mutate(
    raw_Race_clean = case_when(
      raw_Race == "White" ~ "white",
      raw_Race == "Black" ~ "black",
      raw_Race == "Hispanic" ~ "hispanic",
      raw_Race == "Asian or Pacific Islander" ~ "asian/pacific islander",
      TRUE ~ as.character(raw_Race)
    )
  ) %>%
  summarize(
    n_matches = sum(raw_Race_clean == subject_race, na.rm = TRUE),
    frac_matches = mean(raw_Race_clean == subject_race, na.rm = TRUE)
  )
```

    ## # A tibble: 1 × 2
    ##   n_matches frac_matches
    ##       <int>        <dbl>
    ## 1   3321999        0.973

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- The second hypothesis, that race_Raw is an unprocessed version of
  subject race, is more plausible. In my analysis above I changed the
  four race values that match between raw_Race and subject_race so that
  they are exactly the same (ie removing the capitalizations from the
  raw_Race values). Then, I counted how many rows exactly match between
  raw_Race and subject_race. 3,321,999 of the rows match, which is 97.3%
  of the dataset. That is a very large fraction of the dataset matching,
  which would make sense if the two columns are containing the same
  data, just one version is cleaned. It seems highly implausible that
  the race of the police officer and person being pulled over would
  match 97.3% of the time.

## Vis

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

``` r
df_data %>%
  group_by(subject_age) %>%
  summarize(
    arrest_rate = mean(arrest_made, na.rm = TRUE),
    n = n()
  ) %>%
  ggplot(aes(subject_age, arrest_rate)) +
  geom_col()
```

    ## Warning: Removed 1 row containing missing values or values outside the scale range
    ## (`geom_col()`).

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

``` r
df_data %>%
  group_by(subject_age) %>%
  summarize(
    arrest_rate = mean(arrest_made, na.rm = TRUE),
    n = n()
  )
```

    ## # A tibble: 86 × 3
    ##    subject_age arrest_rate     n
    ##          <int>       <dbl> <int>
    ##  1          10     0.00251   398
    ##  2          11     0.00252   397
    ##  3          12     0.0115    262
    ##  4          13     0.0291    206
    ##  5          14     0.0490    306
    ##  6          15     0.0928    474
    ##  7          16     0.0512   2049
    ##  8          17     0.0193  17513
    ##  9          18     0.0192  48909
    ## 10          19     0.0201  83065
    ## # ℹ 76 more rows

``` r
df_data %>%
  group_by(subject_sex) %>%
  summarize(
    arrest_rate = mean(arrest_made, na.rm = TRUE)
  )
```

    ## # A tibble: 3 × 2
    ##   subject_sex arrest_rate
    ##   <fct>             <dbl>
    ## 1 male            0.0321 
    ## 2 female          0.0154 
    ## 3 <NA>            0.00602

``` r
df_data %>%
  group_by(subject_race) %>%
  summarize(
    arrest_rate = mean(arrest_made, na.rm = TRUE)
  )
```

    ## # A tibble: 7 × 2
    ##   subject_race           arrest_rate
    ##   <fct>                        <dbl>
    ## 1 asian/pacific islander     0.0165 
    ## 2 black                      0.0348 
    ## 3 hispanic                   0.0594 
    ## 4 white                      0.0224 
    ## 5 other                      0.0282 
    ## 6 unknown                    0.00406
    ## 7 <NA>                       0.0253

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?
  - Generally, the arrest rate peaks around age 28, declining with age.
  - There is a smaller spike at the end of the age range (occurring at
    age 92), but there are only 45 data points at this age, so this is
    less certain. Nevertheless, there does appear to be a small increase
    in arrest rate after age 77 or so.
  - There is a large spike in arrest rate for ages 14, 15, and 16. This
    might be because you cannot get a driver’s license until age 16, so
    people under this age may be driving illegally and be more likely to
    be arrested
- How does `arrest_rate` tend to vary with `subject_sex`?
  - The arrest rate for males is 0.032, which over twice the arrest rate
    for females, which is 0.015.
- How does `arrest_rate` tend to vary with `subject_race`?
  - The race corresponding to the highest arrest rate is hispanic with a
    rate of 0.059. The next highest is black with a rate of 0.035, then
    “other” with 0.028, white with 0.022, and the lowest (excluding
    unknown cases) is asian/pacific islander with a rate of 0.016.

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.67    0.0132      -202.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - White, black, and hispanic are included
- Which `subject_race` levels have terms in the model?
  - Only white and hispanic.

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## level for subject_race

fit_q7 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) %>%
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.05    0.0109      -279.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model? Which has the lowest probability?
  - Hispanic has the highest probability of being arrested, and white
    has the lowest probability.
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - Officers arrest black or hispanic people at higher rates than white
    people because of bias
  - Hispanic and black people have a higher rate of having committed an
    arrestable offense
  - White people are more often pulled over when they have not committed
    an arrestable offense while black and hispanic people are more often
    pulled over when they have
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - The dataset lists whether various kinds of contraband were found.
    These might count as arrestable offenses and so could help us see if
    the rates of having committed the arrestable offense of having
    contraband across races.

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop
fit_q8 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) %>%
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.72    0.0339      -50.8  0        
    ## 2 subject_age            0.0225  0.000866     26.0  2.19e-149
    ## 3 subject_raceblack     -0.0511  0.0270       -1.90 5.80e-  2
    ## 4 subject_racehispanic   0.221   0.0237        9.31 1.32e- 20
    ## 5 subject_sexfemale     -0.306   0.0257      -11.9  1.06e- 32
    ## 6 contraband_foundTRUE   0.609   0.0192       31.7  4.29e-221

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - Now having the subject_race be black has a slight negative effect on
    the probability of being arrested compared to white. A hispanic
    subject_race still has a higher probability of being arrested than
    white, but the effect is smaller than it was without controlling for
    whether contraband was found.
- What does the *finding of contraband* tell us about the stop? What
  does it *not* tell us about the stop?
  - If contraband was found, it means there was a reason for the person
    to have been arrested. If contraband wasn’t found, there still might
    have been a good reason for that person to be arrested. It also
    doesn’t tell us about why they were pulled over in the first place.

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

**My question:** How does the reason that the person was pulled over
affect how likely they are to get a citation?

``` r
df_data %>% distinct(reason_for_stop)
```

    ## # A tibble: 8 × 1
    ##   reason_for_stop         
    ##   <chr>                   
    ## 1 Speed                   
    ## 2 <NA>                    
    ## 3 SeatBelt                
    ## 4 Speed,SeatBelt          
    ## 5 Speed,SeatBelt,ChildRest
    ## 6 ChildRest               
    ## 7 Speed,ChildRest         
    ## 8 SeatBelt,ChildRest

``` r
df_data %>%
  summarise(fraction_NA = mean(is.na(reason_for_stop)))
```

    ## # A tibble: 1 × 1
    ##   fraction_NA
    ##         <dbl>
    ## 1       0.486

``` r
fit_q9 <-
  glm(
    formula = citation_issued ~ reason_for_stop,
    data = df_data %>%
      filter(
        !is.na(citation_issued)
      ) %>%
      mutate(reason_for_stop = fct_relevel(reason_for_stop, "Speed")),
    family = "binomial"
  )

fit_q9 %>% tidy()
```

    ## # A tibble: 7 × 5
    ##   term                                    estimate std.error statistic  p.value
    ##   <chr>                                      <dbl>     <dbl>     <dbl>    <dbl>
    ## 1 (Intercept)                                1.000   0.00183    546.   0       
    ## 2 reason_for_stopChildRest                   0.428   0.0281      15.2  1.66e-52
    ## 3 reason_for_stopSeatBelt                    0.723   0.00694    104.   0       
    ## 4 reason_for_stopSeatBelt,ChildRest          1.67    0.0843      19.8  1.34e-87
    ## 5 reason_for_stopSpeed,ChildRest             0.613   0.0446      13.7  5.42e-43
    ## 6 reason_for_stopSpeed,SeatBelt              1.26    0.0150      83.7  0       
    ## 7 reason_for_stopSpeed,SeatBelt,ChildRest    1.67    0.180        9.27 1.90e-20

**Observations**:

- 49% of the data points had NA for the reason for stop. This is a very
  large portion of the data, and I wonder why such a large portion of
  people pulled over don’t have a reason for the stop recorded in this
  dataset. These NA values are ignored in the creation of this model.
- Compared to speeding, people who were pulled over for having a child
  improperly secured or for not wearing seatbelts were more frequently
  issued a citation.
- People who were stopped for several reasons were even more likely to
  receive a citation than people stopped for just one reason, with the
  exception of people stopped for speeding and properly securing a
  child, who interestingly were less likely to receive a citation than
  people who were only stopped for not wearing a seatbelt.

## Further Reading

<!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
