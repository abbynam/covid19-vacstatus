README
================

# What Factors Predict COVID-19 Vaccination Status?

Lilly Zarmehrbakhsh and Abby Nam

## Business Understanding

In March 2020, the World Health Organization declared COVID-19 a global pandemic. In response to mounting fatalities, vaccines were rapidly developed and tested by biotechnology companies such as Pfizer and Moderna. In the U.S., vaccines became publicly available as early as December 2020. From December 2020 through November 2022, COVID-19 vaccination programs across the U.S. were estimated to have prevented more than 18.5 million additional hospitalizations and 3.2 million additional deaths (Fitzpatrick et al., 2022).

COVID-19 soon became a politically polarized issue in the U.S., partially owing to partisan differences in political leaders’ acceptance of public health responses (Bolsen & Palm, 2022). Political identity and trust in scientific institutions were consequently associated with individuals’ willingness to receive COVID-19 vaccinations (Jennings et al., 2023). Additionally, vaccination patterns varied across demographic and geographic groups, suggesting that individual and contextual characteristics may contribute to differences in vaccine uptake (Bolsen & Palm, 2022).

More formally, the modified Health Belief Model (HBM) framework used by Al-Shurman et al. (2021) posits that demographic characteristics may, in part, influence individuals’ intentions to receive the COVID-19 vaccine. These characteristics may interact with social and contextual factors, as well as individual perceptions of vaccines and healthcare, to shape vaccination intentions. However, because the model focuses on vaccination intentions rather than actual vaccination behavior, it remains unclear whether these factors predict whether individuals follow through with COVID-19 vaccination.

[<img src="https://mdpi-res.com/ijerph/ijerph-18-09342/article_deploy/html/images/ijerph-18-09342-g003.png" alt="Figure 1. Conceptual framework for predictors based on the modified health belief model (Al-Shurman et al., 2021)." />](https://pubmed.ncbi.nlm.nih.gov/34501932/)

*Figure 1*. Conceptual framework for predictors based on the modified health belief model (Al-Shurman et al., 2021).

Although previous research has investigated how demographic factors influence intent to obtain COVID-19 vaccinations during the heart of the pandemic, fewer studies have examined the complex interplay between demographic factors, individual perceptions about healthcare and vaccinations, and systemic barriers that may impact vaccination status, particularly in the years after COVID mandates and restrictions were relaxed. To bridge this gap in the literature, we investigated the following question:

> **How accurately can demographic, health-related, and geographic characteristics predict whether an individual has received a COVID-19 vaccination?**

## Data Understanding

We used 2023 Behavioral Risk Factor Surveillance System (BRFSS) survey data [publicly available on the Center for Disease Control and Prevention (CDC) website](https://www.cdc.gov/brfss/annual_data/annual_2023.html "Link to 2023 BRFSS information") (CDC, 2025c). According to the [2023 BRFSS Overview](https://www.cdc.gov/brfss/annual_data/2023/pdf/Overview_2023-508.pdf), the Behavioral Risk Factor Surveillance System (BRFSS) collected survey data as a collaborative effort among all of the U.S. states, participating U.S. territories, and the CDC’s Population Health Surveillance Branch to measure health-related risks, chronic health conditions, and use of preventive healthcare services to inform future legislation to improve the health of U.S. residents (CDC, 2025a; CDC, 2022b). Specifically, state health departments conducted telephone interviews seven days a week, both day and night, during each calendar month throughout 2023 (CDC, 2025a).

We selected the 2023 BRFSS dataset because it included relevant demographic, health-related, and geographic variables needed to investigate our research question, along with a large sample size. Using a single year’s dataset also allowed us to examine vaccination patterns within a consistent survey period.

### Importing Data

``` r
# downloads the BRFSS survey data automatically from CDC website
temp <- tempfile()

download.file("https://www.cdc.gov/brfss/annual_data/2023/files/LLCP2023XPT.zip", temp, mode="wb")
unzip(temp, list = TRUE)
```

    ##            Name     Length                Date
    ## 1 LLCP2023.XPT  1205554400 2024-09-10 15:16:00

``` r
# The file downloaded from the site happens to have an extra space at the end. 
data <- read_xpt(unz(temp, "LLCP2023.XPT "))
```

### Overview of Data

There are 433323 people (rows) and 350 columns in the 2023 BRFSS dataset:

``` r
# how many rows/cols? 
dim(data)
```

    ## [1] 433323    350

Due to the size of the dataset, we only list the relevant attributes and variables that we transformed or merged in the table in the next section. However, the CDC also maintains [a detailed codebook](https://www.cdc.gov/brfss/annual_data/2023/zip/codebook23_llcp-v2-508.zip "Download the codebook") for more information on the other variables we did not include (CDC, 2025b).

``` r
# only keep the variables of interest
data <- data |> 
  select("_STATE", "SEXVAR", "_EDUCAG", "MARITAL", 
         "RRCLASS3", "_HLTHPL1", "FLUSHOT7", 
         "COVIDVA1", "CHCKDNY2", 
         "CHCCOPD3", "CHCOCNC1")

# overview of the data
glimpse(data)
```

    ## Rows: 433,323
    ## Columns: 11
    ## $ `_STATE`   <dbl> 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,…
    ## $ SEXVAR     <dbl> 2, 2, 2, 2, 2, 2, 1, 2, 2, 1, 1, 2, 2, 1, 2, 2, 2, 1, 2, 1,…
    ## $ `_EDUCAG`  <dbl> 3, 3, 2, 3, 3, 3, 2, 3, 3, 2, 3, 2, 4, 3, 3, 2, 4, 4, 3, 2,…
    ## $ MARITAL    <dbl> 1, 2, 3, 1, 3, 3, 3, 3, 3, 1, 1, 1, 1, 1, 1, 3, 3, 1, 3, 3,…
    ## $ RRCLASS3   <dbl> NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA,…
    ## $ `_HLTHPL1` <dbl> 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,…
    ## $ FLUSHOT7   <dbl> 2, 1, 1, 1, 2, 2, 1, 1, 1, 1, 2, 1, 1, 1, 1, 2, 1, 1, 2, 1,…
    ## $ COVIDVA1   <dbl> NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA,…
    ## $ CHCKDNY2   <dbl> 2, 2, 2, 2, 2, 2, 2, 2, 1, 2, 2, 2, 2, 2, 2, 2, 7, 1, 2, 2,…
    ## $ CHCCOPD3   <dbl> 2, 2, 2, 2, 2, 2, 2, 1, 2, 2, 2, 2, 2, 2, 1, 2, 1, 2, 2, 2,…
    ## $ CHCOCNC1   <dbl> 2, 2, 2, 1, 1, 2, 2, 2, 2, 1, 2, 1, 2, 2, 2, 2, 2, 2, 2, 1,…

<table style="width:100%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 80%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">Attribute</th>
<th style="text-align: left;">Description</th>
<th style="text-align: left;">Data Type</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><code>_STATE</code></td>
<td style="text-align: left;">Federal Information Processing Standard (FIPS) code for 48 states, the District of Columbia, and some U.S. territories, including Guam, Puerto Rico, and Virgin Islands. Excludes Kentucky and Pennsylvania because not enough data could be collected on them.</td>
<td style="text-align: left;">Nominal</td>
</tr>
<tr>
<td style="text-align: left;"><code>SEXVAR</code></td>
<td style="text-align: left;"><p>Self-reported participant sex.</p>
<p><em>Note.</em> Intersex, nonbinary, and gender-diverse individuals are excluded. No further questions about gender are asked.</p></td>
<td style="text-align: left;">Nominal</td>
</tr>
<tr>
<td style="text-align: left;"><code>_EDUCAG</code></td>
<td style="text-align: left;"><p>Education level of the respondent</p>
<p><em>Note.</em> No college education beyond implied undergraduate education is collected.</p></td>
<td style="text-align: left;">Ordinal</td>
</tr>
<tr>
<td style="text-align: left;"><code>MARITAL</code></td>
<td style="text-align: left;">Marital status of respondent</td>
<td style="text-align: left;">Nominal</td>
</tr>
<tr>
<td style="text-align: left;"><code>RRCLASS3</code></td>
<td style="text-align: left;">Respondent race, as perceived by others</td>
<td style="text-align: left;">Nominal</td>
</tr>
<tr>
<td style="text-align: left;"><code>_HLTHPL1</code></td>
<td style="text-align: left;">Does respondent have health insurance</td>
<td style="text-align: left;">Nominal</td>
</tr>
<tr>
<td style="text-align: left;"><code>FLUSHOT7</code></td>
<td style="text-align: left;">Did respondent receive a flu shot in the past 12 months</td>
<td style="text-align: left;">Nominal</td>
</tr>
<tr>
<td style="text-align: left;"><code>COVIDVA1</code></td>
<td style="text-align: left;">Has respondent ever received at least one dose of the COVID-19 vaccine?</td>
<td style="text-align: left;">Nominal</td>
</tr>
<tr>
<td style="text-align: left;"><code>CHCOCNC1</code></td>
<td style="text-align: left;">Has respondent ever had any form of cancer?</td>
<td style="text-align: left;">Nominal</td>
</tr>
<tr>
<td style="text-align: left;"><code>CHCKDNY2</code></td>
<td style="text-align: left;">Does respondent have kidney disease?</td>
<td style="text-align: left;">Nominal</td>
</tr>
<tr>
<td style="text-align: left;"><code>CHCCOPD3</code></td>
<td style="text-align: left;">Does respondent have a respiratory disease?</td>
<td style="text-align: left;">Nominal</td>
</tr>
</tbody>
</table>

#### Number of Non-NA Values Per Variable

All respondents answered the sex question. In addition to coding missing responses as NA, the BRFSS utilizes a dummy-coding system to indicate respondents who refused to answer or answered “Don’t know/Not sure” to questions. We account for this in our Data Preparation in the next section.

``` r
# create a table of the missing values by count and %
missing_table <- data.frame(
  Variable = names(data),
  Missing = colSums(is.na(data)),
  Percent = round(colSums(is.na(data)) / nrow(data) * 100, 2)
)

missing_table <- missing_table[order(-missing_table$Missing), ]

kable(missing_table, 
      caption = "Missing Values by Variable",
      col.names = c("Variable", "Missing Values", "Percent Missing"),
      row.names = FALSE)
```

| Variable  | Missing Values | Percent Missing |
|:----------|---------------:|----------------:|
| COVIDVA1  |         301427 |           69.56 |
| RRCLASS3  |         290818 |           67.11 |
| FLUSHOT7  |          27751 |            6.40 |
| MARITAL   |              7 |            0.00 |
| CHCKDNY2  |              3 |            0.00 |
| CHCCOPD3  |              3 |            0.00 |
| CHCOCNC1  |              3 |            0.00 |
| \_STATE   |              0 |            0.00 |
| SEXVAR    |              0 |            0.00 |
| \_EDUCAG  |              0 |            0.00 |
| \_HLTHPL1 |              0 |            0.00 |

Missing Values by Variable

### Data Preparation

We first gave the majority of the variables more intuitive names:

``` r
# Rename variables
data <- data |> 
  rename(CANCER = CHCOCNC1,
         KIDNEY = CHCKDNY2, 
         RESPIR = CHCCOPD3, 
         STATE = `_STATE`,
         EDUCATION = `_EDUCAG`,
         RACE = RRCLASS3,
         HLTHINSR = `_HLTHPL1`,
         FLUSHOT = FLUSHOT7,
         COVIDVAC = COVIDVA1
  )
```

We converted the dummy-coding in the data set for “Refused” or “Don’t know/Not sure” responses to NA as appropriate:

``` r
# Code missing/not sure responses as NA
data$EDUCATION[data$EDUCATION == 9] <- NA
data$MARITAL[data$MARITAL == 9] <- NA

data$RACE[data$RACE == 77] <- NA
data$RACE[data$RACE == 99] <- NA

data$HLTHINSR[data$HLTHINSR == 9] <- NA

data$FLUSHOT[data$FLUSHOT == 7] <- NA
data$FLUSHOT[data$FLUSHOT == 9] <- NA

data$COVIDVAC[data$COVIDVAC == 7] <- NA
data$COVIDVAC[data$COVIDVAC == 9] <- NA
```

We created a new dichotomous composite variable, IMMUNOCOMP, that indicates whether respondents reported selected underlying health conditions associated with increased risk from COVID-19. This variable encompasses respondents who reported cancer, kidney disease, or respiratory disease. Although these conditions may be associated with increased vulnerability to severe COVID-19, they do not necessarily indicate immunocompromised status. Therefore, IMMUNOCOMP represents selected high-risk underlying health conditions rather than a formal clinical measure of immunocompromise.

``` r
# Clean CANCER, KIDNEY, and RESPIR variables
data$CANCER[data$CANCER %in% c(7, 9)] <- NA
data$KIDNEY[data$KIDNEY %in% c(7, 9)] <- NA
data$RESPIR[data$RESPIR %in% c(7, 9)] <- NA

# Create IMMUNOCOMP
data <- data |> 
  mutate(
    IMMUNOCOMP = case_when(
      CANCER == 1 | KIDNEY == 1 | RESPIR == 1 ~ 1,
      CANCER == 2 & KIDNEY == 2 & RESPIR == 2 ~ 2,
      TRUE ~ NA_real_
    )
  )
```

We excluded respondents from U.S. territories and retained respondents from the 50 states and Washington, DC. We then used state FIPS codes to group respondents into U.S. Census divisions.

[![](https://raw.githubusercontent.com/abbynam/ds201_finalproject/main/censusregions.png)](https://www2.census.gov/geo/pdfs/maps-data/maps/reference/us_regdiv.pdf)

*Figure 2*. U.S. Census Bureau regions and divisions (U.S. Census Bureau, 2021).

``` r
data$STATE[data$STATE > 56] <- NA

data <- mutate(data,
               DIVISION = case_when(
                 
                 # Northeast
                 `STATE` %in% c(9, 23, 25, 33, 44, 50) ~ "New England",
                 `STATE` %in% c(34, 36, 42) ~ "Middle Atlantic",
                 
                 # Midwest
                 `STATE` %in% c(17, 18, 26, 39, 55) ~ "East North Central",
                 `STATE` %in% c(19, 20, 27, 29, 31, 38, 46) ~ "West North Central",
                 
                 # South
                 `STATE` %in% c(10, 11, 12, 13, 24, 37, 45, 51, 54) ~ "South Atlantic",
                 `STATE` %in% c(1, 21, 28, 47) ~ "East South Central",
                 `STATE` %in% c(5, 22, 40, 48) ~ "West South Central",
                 
                 # West
                 `STATE` %in% c(4, 8, 16, 30, 32, 35, 49, 56) ~ "Mountain",
                 `STATE` %in% c(2, 6, 15, 41, 53) ~ "Pacific",
                 
                 TRUE ~ NA_character_
               )
)
```

We then converted our variables into factors to prepare them for further analysis:

``` r
# Convert variables to factors with descriptive labels

data <- data %>%
  mutate(
    COVIDVAC = factor(
      COVIDVAC,
      levels = c(2, 1),
      labels = c("Unvaccinated", "Vaccinated")
    ),
    
    RACE = factor(
      RACE,
      levels = 1:8,
      labels = c(
        "White", "Black", "Hispanic/Latino", "Asian",
        "NH/PI", "American Indian/Alaska Native",
        "Mixed race", "Other"
      )
    ),
    
    SEXVAR = factor(
      SEXVAR,
      levels = c(1, 2),
      labels = c("Male", "Female")
    ),
    
    EDUCATION = factor(
      EDUCATION,
      levels = 1:4,
      labels = c(
        "No HS diploma", "HS graduate",
        "Some college", "College graduate"
      ),
      ordered = FALSE
    ),
    
    MARITAL = factor(
      MARITAL,
      levels = 1:6,
      labels = c(
        "Married", "Divorced", "Widowed",
        "Separated", "Never married", "Unmarried couple"
      )
    ),
    
    FLUSHOT = factor(
      FLUSHOT,
      levels = c(1, 2),
      labels = c("Vaccinated", "Unvaccinated")
    ),
    
    HLTHINSR = factor(
      HLTHINSR,
      levels = c(1, 2),
      labels = c("Yes", "No")
    ),
    
    IMMUNOCOMP = factor(
      IMMUNOCOMP,
      levels = c(1, 2),
      labels = c("Yes", "No")
    ),
    
    DIVISION = factor(
      DIVISION,
      levels = c(
        "East North Central",
        "Mountain",
        "New England",
        "South Atlantic",
        "West North Central",
        "West South Central",
        "East South Central",
        "Middle Atlantic",
        "Pacific"
      )
    ),
  )

glimpse(data)
```

    ## Rows: 433,323
    ## Columns: 13
    ## $ STATE      <dbl> 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,…
    ## $ SEXVAR     <fct> Female, Female, Female, Female, Female, Female, Male, Femal…
    ## $ EDUCATION  <fct> Some college, Some college, HS graduate, Some college, Some…
    ## $ MARITAL    <fct> Married, Divorced, Widowed, Married, Widowed, Widowed, Wido…
    ## $ RACE       <fct> NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA,…
    ## $ HLTHINSR   <fct> Yes, Yes, Yes, Yes, Yes, Yes, Yes, Yes, Yes, Yes, Yes, Yes,…
    ## $ FLUSHOT    <fct> Unvaccinated, Vaccinated, Vaccinated, Vaccinated, Unvaccina…
    ## $ COVIDVAC   <fct> NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA,…
    ## $ KIDNEY     <dbl> 2, 2, 2, 2, 2, 2, 2, 2, 1, 2, 2, 2, 2, 2, 2, 2, NA, 1, 2, 2…
    ## $ RESPIR     <dbl> 2, 2, 2, 2, 2, 2, 2, 1, 2, 2, 2, 2, 2, 2, 1, 2, 1, 2, 2, 2,…
    ## $ CANCER     <dbl> 2, 2, 2, 1, 1, 2, 2, 2, 2, 1, 2, 1, 2, 2, 2, 2, 2, 2, 2, 1,…
    ## $ IMMUNOCOMP <fct> No, No, No, Yes, Yes, No, No, Yes, Yes, Yes, No, Yes, No, N…
    ## $ DIVISION   <fct> East South Central, East South Central, East South Central,…

## Exploratory Data Analysis

Because most of our variables were nominal or ordinal, we used bar graphs to display their distributions. Figures 3–5 illustrate participant demographics, health characteristics, and COVID-19 vaccination status. Figures 6–9 explore how COVID-19 vaccination rates vary across selected participant characteristics.

The number of valid responses varied across variables due to missing data. Therefore, the percentages shown in Figures 3–5 are calculated using the respondents with valid responses for each respective variable, rather than the entire BRFSS sample (*N* = 433,323). This is important for variables such as race, which had many missing responses.

``` r
# Prepare labeled data for visualization
plot_data <- data %>%
  select(-STATE, -RESPIR, -CANCER, -KIDNEY) %>%
  mutate(across(everything(), as.character)) %>%
  pivot_longer(
    cols = everything(),
    names_to = "Variable",
    values_to = "Value"
  ) %>%
  filter(!is.na(Value))

plot_counts <- plot_data %>%
  count(Variable, Value, name = "Count") %>%
  group_by(Variable) %>%
  mutate(
    Percent = Count / sum(Count) * 100,
    Value = {
      variable <- first(Variable)
      vals <- as.character(Value)
      
      if (variable == "EDUCATION") {
        factor(vals, levels = c(
          "No HS diploma",
          "HS graduate",
          "Some college",
          "College graduate"
        ))
        
      } else if (variable == "SEXVAR") {
        factor(vals, levels = c("Male", "Female"))
        
      } else if (variable %in% c("COVIDVAC", "FLUSHOT")) {
        factor(vals, levels = c("Unvaccinated", "Vaccinated"))
        
      } else if (variable %in% c("HLTHINSR", "IMMUNOCOMP")) {
        factor(vals, levels = c("Yes", "No"))
        
      } else {
        counts <- sort(
          setNames(Count, vals),
          decreasing = TRUE
        )
        factor(vals, levels = names(counts))
      }
    }
  ) %>%
  ungroup()
```

``` r
# Reusable horizontal percentage bar plot
make_percent_plot <- function(plot_data, variables, title, ncol = 2) {
  ggplot(
    filter(plot_data, Variable %in% variables),
    aes(x = Percent, y = Value)
  ) +
    geom_col(
      fill = "#0072B2",
      width = 0.7
    ) +
    geom_text(
      aes(label = sprintf("%.1f%%", Percent)),
      hjust = -0.15,
      size = 3
    ) +
    facet_wrap(
      ~Variable,
      scales = "free_y",
      ncol = ncol,
      labeller = as_labeller(c(
        SEXVAR = "Sex (n=433,323)",
        EDUCATION = "Education (n=430,998)",
        MARITAL = "Marital Status (n=429,034)",
        RACE = "Race/Ethnicity (n=139,175)",
        DIVISION = "Census Division (n=425,106)",
        HLTHINSR = "Health Insurance (n=414,649)",
        FLUSHOT = "Flu Vaccination (n=402,005)",
        IMMUNOCOMP = "Underlying Health Conditions (n=429,027)"
      ))
    ) +
    scale_x_continuous(
      limits = c(0, 100),
      breaks = seq(0, 100, by = 20),
      labels = function(x) paste0(x, "%"),
      expand = expansion(mult = c(0, 0.05))
    ) +
    labs(
      title = title,
      x = "Percentage of Respondents",
      y = NULL
    ) +
    theme_minimal(base_size = 11) +
    theme(
      plot.title = element_text(
        face = "bold",
        size = 14,
        hjust = 0
      ),
      strip.text = element_text(
        face = "bold",
        size = 11
      ),
      axis.text.y = element_text(
        size = 9,
        color = "gray20"
      ),
      axis.text.x = element_text(
        size = 8,
        color = "gray30"
      ),
      axis.title.x = element_text(
        size = 10,
        margin = margin(t = 10)
      ),
      panel.grid.major.y = element_blank(),
      panel.grid.minor = element_blank(),
      panel.spacing = unit(1.5, "lines"),
      plot.margin = margin(10, 20, 10, 10)
    )
}
```

### Demographics

Out of the individuals who provided valid responses, most respondents resided in the South Atlantic, West North Central, and Pacific divisions of the U.S. There were slightly more female respondents than male respondents. 42.9% of respondents were college graduates, and 51.8% of respondents were married. Most respondents identified as White, though a substantial proportion of participants did not respond to the race question.

``` r
demographic_plot <- make_percent_plot(
  plot_counts,
  variables = c(
    "SEXVAR",
    "EDUCATION",
    "MARITAL",
    "RACE",
    "DIVISION"
  ),
  title = "Demographic Characteristics of Respondents",
  ncol = 2
)

demographic_plot
```

![](DS_FinalProject_Dec9_files/figure-gfm/demo-viz-1.png)<!-- -->

*Figure 3*. Participant demographics, including sex, education level, marital status, race/ethnicity and U.S. Census division.

### Health characteristics

A slightly higher percentage of individuals reported not receiving a flu vaccination within the past 12 months. The majority of respondents reported having health insurance coverage of some kind. Most participants did not report any of the selected underlying health conditions.

``` r
health_plot <- make_percent_plot(
  plot_counts,
  variables = c(
    "HLTHINSR",
    "FLUSHOT",
    "IMMUNOCOMP"
  ),
  title = "Health Characteristics of Respondents",
  ncol = 2
)

health_plot
```

![](DS_FinalProject_Dec9_files/figure-gfm/health-viz-1.png)<!-- -->

*Figure 4*. Participant health characteristics, including health insurance coverage, flu vaccination within the past year, and whether participants reported any of the selected underlying health conditions.

### COVID-19 vaccination

Most participants reported being vaccinated for COVID-19 at least once. Note that a substantial proportion of participants did not respond to this question.

``` r
# Count vaccination responses in the original dataset
covid_status_counts <- data %>%
  filter(!is.na(COVIDVAC)) %>%
  count(COVIDVAC, name = "Count") %>%
  mutate(
    Percent = Count / sum(Count) * 100,
    Vaccination_Status = factor(
      as.character(COVIDVAC),
      levels = c("Unvaccinated", "Vaccinated")
    )
  )

# Create graph
covid_plot <- ggplot(
  covid_status_counts,
  aes(x = Percent, y = Vaccination_Status)
) +
  geom_col(
    fill = "#0072B2",
    width = 0.7
  ) +
  geom_text(
    aes(label = sprintf("%.1f%%", Percent)),
    hjust = -0.15,
    size = 3.5
  ) +
  scale_x_continuous(
    limits = c(0, 100),
    breaks = seq(0, 100, by = 20),
    labels = function(x) paste0(x, "%"),
    expand = expansion(mult = c(0, 0.05))
  ) +
  labs(
    title = paste0(
      "COVID-19 Vaccination Status (n=",
      format(sum(covid_status_counts$Count), big.mark = ","),
      ")"
    ),
    x = "Percentage of Respondents",
    y = NULL
  ) +
  theme_minimal(base_size = 11) +
  theme(
    plot.title = element_text(
      face = "bold",
      size = 14,
      hjust = 0.5
    ),
    panel.grid.major.y = element_blank(),
    panel.grid.minor = element_blank()
  )

covid_plot
```

![](DS_FinalProject_Dec9_files/figure-gfm/covid-viz-1.png)<!-- -->

*Figure 5*. Participants’ COVID-19 vaccination status.

#### COVID-19 vaccination status across predictors

We chose several predictors to explore their relationships with COVID-19 vaccination status, focusing on health-related behaviors, healthcare access, and geographic differences. These comparisons were intended to identify potentially relevant patterns before examining all predictors simultaneously in our regression model.

For these exploratory comparisons, we used pairwise complete cases, meaning that respondents were included if they had valid responses for the two variables being compared. As a result, the sample size varies across Figures 6–9 and may differ from the final analytic sample of 65,507 respondents, which required complete data across all variables included in the regression analysis.

##### Flu vaccination status

Respondents who were vaccinated for the flu in the past 12 months reported a higher COVID-19 vaccination rate (96.8%, *n* = 67,008) than those who were not vaccinated for the flu (71.5%, *n* = 63,306).

This difference suggests that COVID-19 and flu vaccination behaviors may be associated, making past-year flu vaccination a potentially relevant predictor of COVID-19 vaccination status.

``` r
flu_covid_df <- data %>%
  filter(!is.na(COVIDVAC), !is.na(FLUSHOT)) %>%
  group_by(FLUSHOT) %>%
  summarise(
    n = n(),
    pct_covid_vac = mean(COVIDVAC == "Vaccinated") * 100,
    .groups = "drop"
  ) %>%
  mutate(
    Flu_Shot = factor(
      as.character(FLUSHOT),
      levels = c("Vaccinated", "Unvaccinated"),
      labels = c("Flu Vaccine", "No Flu Vaccine")
    )
  )

ggplot(flu_covid_df, aes(x = Flu_Shot, y = pct_covid_vac, fill = Flu_Shot)) +
  geom_col(width = 0.55, show.legend = FALSE) +
  geom_text(
    aes(label = sprintf("%.1f%% (n = %s)", pct_covid_vac, format(n, big.mark = ","))),
    vjust = -0.5,
    size = 3.5
  ) +
  scale_y_continuous(
    limits = c(0, 110),
    breaks = seq(0, 100, by = 25),
    labels = function(x) paste0(x, "%")
  ) +
  scale_fill_manual(values = c("Flu Vaccine" = "#0072B2", "No Flu Vaccine" = "#0072B2")) +
  labs(
    title = "COVID-19 Vaccination Rate by Past-Year Flu Shot Status",
    x = NULL,
    y = "Percentage Reporting COVID-19 Vaccination"
  ) +
  theme_minimal(base_size = 11) +
  theme(
    plot.title = element_text(face = "bold", size = 13),
    panel.grid.minor = element_blank(),
    panel.grid.major.x = element_blank()
  )
```

![](DS_FinalProject_Dec9_files/figure-gfm/flu-vaccination-1.png)<!-- -->

*Figure 6*. Participants’ COVID-19 vaccination status by flu vaccination status in the past 12 months.

##### Health insurance

Respondents who had health insurance coverage reported a higher COVID-19 vaccination rate (85.7%, *n* = 120,754) than those who did not (64.9%, *n* = 5,856).

This pattern suggests that health insurance coverage may be associated with COVID-19 vaccination status, potentially reflecting differences in access to healthcare.

``` r
insr_covid_df <- data %>%
  filter(!is.na(COVIDVAC), !is.na(HLTHINSR)) %>%
  mutate(
    Insurance = dplyr::case_match(
      HLTHINSR,
      "Yes" ~ "Has Insurance",
      "No" ~ "No Insurance",
      .default = NA_character_
    ),
    Insurance = factor(
      Insurance,
      levels = c("Has Insurance", "No Insurance")
    )
  ) %>%
  group_by(Insurance) %>%
  summarise(
    n = n(),
    pct_covid_vac = mean(COVIDVAC == "Vaccinated") * 100,
    .groups = "drop"
  )

ggplot(insr_covid_df, aes(x = Insurance, y = pct_covid_vac)) +
  geom_col(width = 0.55, fill = "#0072B2") +
  geom_text(
    aes(label = sprintf("%.1f%% (n = %s)", pct_covid_vac, format(n, big.mark = ","))),
    vjust = -0.5,
    size = 3.5
  ) +
  scale_y_continuous(
    limits = c(0, 112),
    breaks = seq(0, 100, by = 25),
    labels = function(x) paste0(x, "%")
  ) +
  labs(
    title = "COVID-19 Vaccination Rate by Health Insurance Status",
    x = NULL,
    y = "Percentage Reporting COVID-19 Vaccination"
  ) +
  theme_minimal(base_size = 11) +
  theme(
    plot.title = element_text(face = "bold", size = 13),
    panel.grid.minor = element_blank(),
    panel.grid.major.x = element_blank()
  )
```

![](DS_FinalProject_Dec9_files/figure-gfm/health-insr-1.png)<!-- -->

*Figure 7*. Participants’ COVID-19 vaccination status by health insurance coverage

##### Census division

COVID-19 vaccination rates vary noticeably across Census divisions in pairwise complete cases, ranging from 92.3% in New England (*n* = 21,588) and 90.1% in the Middle Atlantic (*n* = 7,821) to 79.1% in the West South Central (*n* = 4,733) and 76.9% in the Mountain division (*n* = 6,756). Because pairwise filtering only retains respondents with non-missing COVIDVAC and DIVISION values, more divisions appear here than in the complete case analytic sample (*n* = 65,507).

These geographic differences suggest that COVID-19 vaccination rates may vary across regions, potentially reflecting differences in population characteristics, healthcare access, or other regional factors.

``` r
div_covid_df <- data %>%
  filter(!is.na(COVIDVAC), !is.na(DIVISION)) %>%
  group_by(DIVISION) %>%
  summarise(
    n = n(),
    pct_covid_vac = mean(COVIDVAC == "Vaccinated") * 100,
    .groups = "drop"
  ) %>%
  mutate(DIVISION = reorder(DIVISION, pct_covid_vac))


ggplot(div_covid_df, aes(x = pct_covid_vac, y = DIVISION)) +
  geom_col(width = 0.65, fill = "#0072B2") +
  geom_text(
    aes(label = sprintf("%.1f%% (n = %s)", pct_covid_vac, format(n, big.mark = ","))),
    hjust = -0.08,
    size = 3.2
  ) +
  scale_x_continuous(
    limits = c(0, 115),
    breaks = seq(0, 100, by = 25),
    labels = function(x) paste0(x, "%")
  ) +
  labs(
    title = "COVID-19 Vaccination Rate by Census Division",
    x = "Percentage Reporting COVID-19 Vaccination",
    y = NULL
  ) +
  theme_minimal(base_size = 11) +
  theme(
    plot.title = element_text(face = "bold", size = 13),
    panel.grid.minor = element_blank(),
    panel.grid.major.y = element_blank()
  )
```

![](DS_FinalProject_Dec9_files/figure-gfm/division-status-1.png)<!-- -->

*Figure 8*. Participants’ COVID-19 vaccination status by U.S. Census divisions

##### Education level

COVID-19 vaccination rates also differed across education levels. College graduates had the highest vaccination rate, with 91.4% (*n* = 57,431) reporting that they received a COVID-19 vaccine. This percentage decreased among respondents with some college education (81.8%, *n* = 34,796), high school graduates (77.5%, *n* = 31,706), and respondents without a high school diploma (73.6%, *n* = 6,751). Overall, the results suggest a positive relationship between education level and COVID-19 vaccination, with respondents who had higher levels of education more likely to report being vaccinated.

``` r
edu_covid_df <- data %>%
  filter(!is.na(COVIDVAC), !is.na(EDUCATION)) %>%
  group_by(EDUCATION) %>%
  summarise(
    n = n(),
    pct_covid_vac = mean(COVIDVAC == "Vaccinated") * 100,
    .groups = "drop"
  ) %>%
  rename(Education = EDUCATION) %>%
  mutate(
    Education = factor(
      Education,
      levels = c(
        "No HS diploma",
        "HS graduate",
        "Some college",
        "College graduate"
      )
    )
  )


ggplot(edu_covid_df, aes(x = pct_covid_vac, y = Education)) +
  geom_col(width = 0.65, fill = "#0072B2") +
  geom_text(
    aes(label = sprintf("%.1f%% (n = %s)", pct_covid_vac, format(n, big.mark = ","))),
    hjust = -0.08,
    size = 3.2
  ) +
  scale_x_continuous(
    limits = c(0, 115),
    breaks = seq(0, 100, by = 25),
    labels = function(x) paste0(x, "%")
  ) +
  labs(
    title = "COVID-19 Vaccination Rate by Education Level",
    x = "Percentage Reporting COVID-19 Vaccination",
    y = NULL
  ) +
  theme_minimal(base_size = 11) +
  theme(
    plot.title = element_text(face = "bold", size = 13),
    panel.grid.minor = element_blank(),
    panel.grid.major.y = element_blank()
  )
```

![](DS_FinalProject_Dec9_files/figure-gfm/edu-graph-1.png)<!-- -->

*Figure 9.* Participants’ COVID-19 vaccination status by education level

### Overview of Analytic Sample

Out of the 433,323 2023 BRFSS respondents, 65,507 (15.12%) had complete data across all of the analysis variables we included. 367,816 (84.88**%**) were excluded. This was largely because COVIDVAC and RACE were optional state modules (CDC, 2025d).

Nearly 90% of the complete cases come from the South Atlantic (*n*=20,277; 31.0%), West North Central (*n*=16,429; 25.1%), New England (*n*=12,282; 18.7%), and East North Central (*n*=9,849; 15.0%), followed by West South Central (*n*=4,115; 6.3%) and Mountain (*n*=2,555; 3.9%). The other Census divisions were absent from the complete case analytic sample.

Reported vaccination rates are highest in New England (93.3%) and lowest in West South Central (79.9%), while Mountain (83.7%), South Atlantic (83.5%), West North Central (82.8%), and East North Central (82.4%) cluster closely together.

``` r
analysis_vars <- c(
  "COVIDVAC", "RACE", "SEXVAR", "EDUCATION",
  "MARITAL", "FLUSHOT", "HLTHINSR", "IMMUNOCOMP", "DIVISION"
)

# Overall complete-case vs. excluded summary
total_n <- nrow(data)

complete_df <- data %>%
  select(all_of(analysis_vars)) %>%
  drop_na() %>%
  droplevels()

complete_n <- nrow(complete_df)
excluded_n <- total_n - complete_n


overlap_summary <- tibble(
  Group = c("Complete Cases (All Analysis Variables)", "Excluded Due to Missingness", "Total BRFSS Sample"),
  Rows = c(complete_n, excluded_n, total_n),
  Percent_of_Total = round(c(complete_n, excluded_n, total_n) / total_n * 100, 2)
)

kable(
  overlap_summary,
  caption = "Complete-Case Sample Retention Across All Analysis Variables",
  col.names = c("Sample Status", "Respondents (n)", "% of Full Dataset")
)
```

| Sample Status                           | Respondents (n) | % of Full Dataset |
|:----------------------------------------|----------------:|------------------:|
| Complete Cases (All Analysis Variables) |           65507 |             15.12 |
| Excluded Due to Missingness             |          367816 |             84.88 |
| Total BRFSS Sample                      |          433323 |            100.00 |

Complete-Case Sample Retention Across All Analysis Variables

``` r
#Complete-case counts and vaccination breakdown by Census division
division_overlap <- complete_df %>%
  group_by(DIVISION) %>%
  summarise(
    Complete_N = n(),
    Share_of_Complete_Pct = round(n() / complete_n * 100, 1),
    Vaccinated_Pct = round(mean(COVIDVAC == "Vaccinated") * 100, 1),
    .groups = "drop"
  ) %>%
  arrange(desc(Complete_N))

kable(
  division_overlap,
  caption = "Complete-Case Counts and Vaccination Rate by Census Division",
  col.names = c("Census Division", "Complete Cases (n)", "% of Complete Sample", "% Vaccinated")
)
```

| Census Division    | Complete Cases (n) | % of Complete Sample | % Vaccinated |
|:-------------------|-------------------:|---------------------:|-------------:|
| South Atlantic     |              20277 |                 31.0 |         83.5 |
| West North Central |              16429 |                 25.1 |         82.8 |
| New England        |              12282 |                 18.7 |         93.3 |
| East North Central |               9849 |                 15.0 |         82.4 |
| West South Central |               4115 |                  6.3 |         79.9 |
| Mountain           |               2555 |                  3.9 |         83.7 |

Complete-Case Counts and Vaccination Rate by Census Division

## Modeling & Evaluating

Once again, our research question was:

> **How accurately can demographic, health-related, and geographic characteristics predict whether an individual has received a COVID-19 vaccination?**

To operationalize demographic characteristics, we included race, sex, education level, and marital status. For health-related characteristics, we selected flu vaccination status, health insurance status, and a composite indicator of selected underlying health conditions (IMMUNOCOMP). U.S. Census division was used to represent participants’ geographic region. Our outcome variable was COVID-19 vaccination status.

We selected these predictors because they represent a combination of demographic, contextual, and environmental factors that may help provide insight into differences between unvaccinated and vaccinated individuals for COVID-19:

- *Race:* Wu (2022) found that the relationship between racial composition and vaccination rates varied across racial groups and over time.

- *Sex:* Zintel et al. (2022) conducted a systematic review and meta-analysis of 60 studies and found that women generally reported lower intentions to receive a COVID-19 vaccine than men.

- *Education level:* Lupu and Tiganasu (2024) found that countries with higher levels of educational attainment generally had higher COVID-19 vaccination rates. The authors suggest that differences in health knowledge and access to reliable health information may contribute to these patterns.

- *Marital status:* A 2023 national study of older U.S. adults found that divorced or separated individuals had significantly lower odds of receiving a COVID-19 vaccine than married individuals (Liu et al., 2023). The authors note that differences in social support and healthcare access may contribute to these patterns.

- *Flu vaccination status:* Khan et al. (2025) identified a relationship between influenza and COVID-19 vaccination. A study of hospitalized U.S. adults found that individuals who rarely or never received influenza vaccinations were more likely to be unvaccinated against COVID-19.

- *Health insurance status:* Healthcare access may influence vaccination uptake. Khan et al. (2025) found that individuals without health insurance were more likely to be unvaccinated against COVID-19.

- *Selected underlying health conditions:* A 2023 study examining bivalent COVID-19 vaccine uptake in a large U.S. healthcare system found that immunocompromised individuals were more likely to receive the vaccine (Bruxvoort et al., 2023). Although our composite variable does not directly measure immunocompromised status, this finding provides context for examining the relationship between underlying health conditions and COVID-19 vaccination.

- *U.S. Census division:* Masters et al. (2022) found substantial geographic variation in vaccination coverage, with patterns of vaccine hesitancy and confidence differing across regions.

We used binary logistic regression as a predictive classification model to examine how accurately demographic, health-related, and geographic characteristics could predict COVID-19 vaccination status. We evaluated the model’s predictive performance using a held-out test set.

### Splitting Data

We used our final analytic sample (*n* = 65,507) and utilized an 80/20 training and testing split. We further split the training data such that 80% would be used for training and 20% for validation. In other words, approximately 64% of the data was used for model training, 16% for validation, and 20% for testing.

We noted that the vaccination split was imbalanced, with approximately 85% of the sample being vaccinated and 15% being unvaccinated.

``` r
# Split data into training, validation, and test sets
set.seed(123)

groups <- split(
  seq_len(nrow(complete_df)),
  complete_df$COVIDVAC
)

split_indices <- lapply(groups, function(idx) {
  
  idx <- idx[sample.int(length(idx))]
  n <- length(idx)
  
  n_train <- floor(0.64 * n)
  n_validation <- floor(0.16 * n)
  
  list(
    train = idx[1:n_train],
    validation = idx[(n_train + 1):(n_train + n_validation)],
    test = idx[(n_train + n_validation + 1):n]
  )
})

# Combine indices across vaccination groups
train_idx <- unlist(lapply(split_indices, `[[`, "train"))
validation_idx <- unlist(lapply(split_indices, `[[`, "validation"))
test_idx <- unlist(lapply(split_indices, `[[`, "test"))

# Create datasets
train_df <- complete_df[train_idx, ]
validation_df <- complete_df[validation_idx, ]
test_df <- complete_df[test_idx, ]

# Check sample sizes
nrow(train_df)
```

    ## [1] 41924

``` r
nrow(validation_df)
```

    ## [1] 10481

``` r
nrow(test_df)
```

    ## [1] 13102

``` r
# Check vaccination proportions
prop.table(table(train_df$COVIDVAC))
```

    ## 
    ## Unvaccinated   Vaccinated 
    ##    0.1519893    0.8480107

``` r
prop.table(table(validation_df$COVIDVAC))
```

    ## 
    ## Unvaccinated   Vaccinated 
    ##    0.1519893    0.8480107

``` r
prop.table(table(test_df$COVIDVAC))
```

    ## 
    ## Unvaccinated   Vaccinated 
    ##    0.1520379    0.8479621

### Model Training

We then created a logistic regression model using the training data:

``` r
# Fit logistic regression model using training data
model_logistic <- glm(
  COVIDVAC ~ RACE + SEXVAR + EDUCATION + MARITAL +
    FLUSHOT + HLTHINSR + IMMUNOCOMP + DIVISION,
  data = train_df,
  family = binomial
)
```

Several categories within the demographic, health-related, and geographic predictors were significantly associated with the odds of COVID-19 vaccination, whereas respondent sex was not significantly associated (*OR* = 1.01, 95% CI \[0.95, 1.07\], *p* = .7).

Not receiving a flu vaccination in the past year was associated with substantially lower odds of COVID-19 vaccination compared with receiving a flu vaccination (*OR* = 0.09, 95% CI \[0.08, 0.09\], *p* \< .001). Not having health insurance coverage (*OR* = 0.57, 95% CI \[0.50, 0.64\], *p* \< .001) and not reporting the selected high-risk underlying health conditions represented by IMMUNOCOMP (*OR* = 0.82, 95% CI \[0.75, 0.88\], *p* \< .001) were also associated with lower odds of vaccination compared with their respective reference groups.

Higher education levels were associated with higher odds of vaccination compared with respondents with less than a high school diploma, with the highest odds observed among college graduates (*OR* = 3.25, 95% CI \[2.84, 3.71\], *p* \< .001). Compared with White respondents, identifying as Asian (*OR* = 3.05, 95% CI \[2.14, 4.49\], *p* \< .001), Hispanic/Latino (*OR* = 1.86, 95% CI \[1.59, 2.18\], *p* \< .001), or Black (*OR* = 1.61, 95% CI \[1.43, 1.81\], *p* \< .001) was associated with higher odds of vaccination.

Compared with married respondents, divorced (*OR* = 0.81, 95% CI \[0.74, 0.89\], *p* \< .001) and never-married respondents (*OR* = 0.82, 95% CI \[0.75, 0.88\], *p* \< .001) had lower odds of vaccination, whereas widowed respondents had slightly higher odds (*OR* = 1.11, 95% CI \[1.00, 1.24\], *p* = .048).

Finally, compared with respondents residing in the East North Central division, respondents residing in the Mountain (*OR* = 1.20, 95% CI \[1.02, 1.42\], *p* = .032), New England (*OR* = 2.80, 95% CI \[2.49, 3.15\], *p* \< .001), South Atlantic (*OR* = 1.14, 95% CI \[1.04, 1.25\], *p* = .004), and West North Central (*OR* = 1.16, 95% CI \[1.05, 1.27\], *p* = .002) divisions had higher odds of vaccination.

``` r
# table for summary
tbl_regression(
  model_logistic,
  exponentiate = TRUE
) %>%
  bold_p(t = 0.05)
```

<div id="mhejbijdtq" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#mhejbijdtq table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
&#10;#mhejbijdtq thead, #mhejbijdtq tbody, #mhejbijdtq tfoot, #mhejbijdtq tr, #mhejbijdtq td, #mhejbijdtq th {
  border-style: none;
}
&#10;#mhejbijdtq p {
  margin: 0;
  padding: 0;
}
&#10;#mhejbijdtq .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}
&#10;#mhejbijdtq .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}
&#10;#mhejbijdtq .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}
&#10;#mhejbijdtq .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}
&#10;#mhejbijdtq .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}
&#10;#mhejbijdtq .gt_column_spanner_outer:first-child {
  padding-left: 0;
}
&#10;#mhejbijdtq .gt_column_spanner_outer:last-child {
  padding-right: 0;
}
&#10;#mhejbijdtq .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}
&#10;#mhejbijdtq .gt_spanner_row {
  border-bottom-style: hidden;
}
&#10;#mhejbijdtq .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}
&#10;#mhejbijdtq .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}
&#10;#mhejbijdtq .gt_from_md > :first-child {
  margin-top: 0;
}
&#10;#mhejbijdtq .gt_from_md > :last-child {
  margin-bottom: 0;
}
&#10;#mhejbijdtq .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}
&#10;#mhejbijdtq .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mhejbijdtq .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}
&#10;#mhejbijdtq .gt_row_group_first td {
  border-top-width: 2px;
}
&#10;#mhejbijdtq .gt_row_group_first th {
  border-top-width: 2px;
}
&#10;#mhejbijdtq .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mhejbijdtq .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_first_summary_row.thick {
  border-top-width: 2px;
}
&#10;#mhejbijdtq .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mhejbijdtq .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}
&#10;#mhejbijdtq .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mhejbijdtq .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#mhejbijdtq .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mhejbijdtq .gt_left {
  text-align: left;
}
&#10;#mhejbijdtq .gt_center {
  text-align: center;
}
&#10;#mhejbijdtq .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
&#10;#mhejbijdtq .gt_font_normal {
  font-weight: normal;
}
&#10;#mhejbijdtq .gt_font_bold {
  font-weight: bold;
}
&#10;#mhejbijdtq .gt_font_italic {
  font-style: italic;
}
&#10;#mhejbijdtq .gt_super {
  font-size: 65%;
}
&#10;#mhejbijdtq .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}
&#10;#mhejbijdtq .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}
&#10;#mhejbijdtq .gt_indent_1 {
  text-indent: 5px;
}
&#10;#mhejbijdtq .gt_indent_2 {
  text-indent: 10px;
}
&#10;#mhejbijdtq .gt_indent_3 {
  text-indent: 15px;
}
&#10;#mhejbijdtq .gt_indent_4 {
  text-indent: 20px;
}
&#10;#mhejbijdtq .gt_indent_5 {
  text-indent: 25px;
}
&#10;#mhejbijdtq .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}
&#10;#mhejbijdtq div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="label"><span class='gt_from_md'><strong>Characteristic</strong></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="estimate"><span class='gt_from_md'><strong>OR</strong></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="conf.low"><span class='gt_from_md'><strong>95% CI</strong></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="p.value"><span class='gt_from_md'><strong>p-value</strong></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left">RACE</td>
<td headers="estimate" class="gt_row gt_center"><br /></td>
<td headers="conf.low" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    White</td>
<td headers="estimate" class="gt_row gt_center">—</td>
<td headers="conf.low" class="gt_row gt_center">—</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Black</td>
<td headers="estimate" class="gt_row gt_center">1.61</td>
<td headers="conf.low" class="gt_row gt_center">1.43, 1.81</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Hispanic/Latino</td>
<td headers="estimate" class="gt_row gt_center">1.86</td>
<td headers="conf.low" class="gt_row gt_center">1.59, 2.18</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Asian</td>
<td headers="estimate" class="gt_row gt_center">3.05</td>
<td headers="conf.low" class="gt_row gt_center">2.14, 4.49</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    NH/PI</td>
<td headers="estimate" class="gt_row gt_center">1.53</td>
<td headers="conf.low" class="gt_row gt_center">0.65, 4.03</td>
<td headers="p.value" class="gt_row gt_center">0.4</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    American Indian/Alaska Native</td>
<td headers="estimate" class="gt_row gt_center">1.12</td>
<td headers="conf.low" class="gt_row gt_center">0.90, 1.40</td>
<td headers="p.value" class="gt_row gt_center">0.3</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Mixed race</td>
<td headers="estimate" class="gt_row gt_center">1.24</td>
<td headers="conf.low" class="gt_row gt_center">0.85, 1.85</td>
<td headers="p.value" class="gt_row gt_center">0.3</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Other</td>
<td headers="estimate" class="gt_row gt_center">0.79</td>
<td headers="conf.low" class="gt_row gt_center">0.60, 1.06</td>
<td headers="p.value" class="gt_row gt_center">0.11</td></tr>
    <tr><td headers="label" class="gt_row gt_left">SEXVAR</td>
<td headers="estimate" class="gt_row gt_center"><br /></td>
<td headers="conf.low" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Male</td>
<td headers="estimate" class="gt_row gt_center">—</td>
<td headers="conf.low" class="gt_row gt_center">—</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Female</td>
<td headers="estimate" class="gt_row gt_center">1.01</td>
<td headers="conf.low" class="gt_row gt_center">0.95, 1.07</td>
<td headers="p.value" class="gt_row gt_center">0.7</td></tr>
    <tr><td headers="label" class="gt_row gt_left">EDUCATION</td>
<td headers="estimate" class="gt_row gt_center"><br /></td>
<td headers="conf.low" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    No HS diploma</td>
<td headers="estimate" class="gt_row gt_center">—</td>
<td headers="conf.low" class="gt_row gt_center">—</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    HS graduate</td>
<td headers="estimate" class="gt_row gt_center">1.31</td>
<td headers="conf.low" class="gt_row gt_center">1.15, 1.49</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Some college</td>
<td headers="estimate" class="gt_row gt_center">1.65</td>
<td headers="conf.low" class="gt_row gt_center">1.45, 1.88</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    College graduate</td>
<td headers="estimate" class="gt_row gt_center">3.25</td>
<td headers="conf.low" class="gt_row gt_center">2.84, 3.71</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">MARITAL</td>
<td headers="estimate" class="gt_row gt_center"><br /></td>
<td headers="conf.low" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Married</td>
<td headers="estimate" class="gt_row gt_center">—</td>
<td headers="conf.low" class="gt_row gt_center">—</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Divorced</td>
<td headers="estimate" class="gt_row gt_center">0.81</td>
<td headers="conf.low" class="gt_row gt_center">0.74, 0.89</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Widowed</td>
<td headers="estimate" class="gt_row gt_center">1.11</td>
<td headers="conf.low" class="gt_row gt_center">1.00, 1.24</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;">0.048</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Separated</td>
<td headers="estimate" class="gt_row gt_center">0.94</td>
<td headers="conf.low" class="gt_row gt_center">0.76, 1.17</td>
<td headers="p.value" class="gt_row gt_center">0.6</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Never married</td>
<td headers="estimate" class="gt_row gt_center">0.82</td>
<td headers="conf.low" class="gt_row gt_center">0.75, 0.88</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Unmarried couple</td>
<td headers="estimate" class="gt_row gt_center">0.86</td>
<td headers="conf.low" class="gt_row gt_center">0.75, 1.00</td>
<td headers="p.value" class="gt_row gt_center">0.052</td></tr>
    <tr><td headers="label" class="gt_row gt_left">FLUSHOT</td>
<td headers="estimate" class="gt_row gt_center"><br /></td>
<td headers="conf.low" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Vaccinated</td>
<td headers="estimate" class="gt_row gt_center">—</td>
<td headers="conf.low" class="gt_row gt_center">—</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Unvaccinated</td>
<td headers="estimate" class="gt_row gt_center">0.09</td>
<td headers="conf.low" class="gt_row gt_center">0.08, 0.09</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">HLTHINSR</td>
<td headers="estimate" class="gt_row gt_center"><br /></td>
<td headers="conf.low" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Yes</td>
<td headers="estimate" class="gt_row gt_center">—</td>
<td headers="conf.low" class="gt_row gt_center">—</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    No</td>
<td headers="estimate" class="gt_row gt_center">0.57</td>
<td headers="conf.low" class="gt_row gt_center">0.50, 0.64</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">IMMUNOCOMP</td>
<td headers="estimate" class="gt_row gt_center"><br /></td>
<td headers="conf.low" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Yes</td>
<td headers="estimate" class="gt_row gt_center">—</td>
<td headers="conf.low" class="gt_row gt_center">—</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    No</td>
<td headers="estimate" class="gt_row gt_center">0.82</td>
<td headers="conf.low" class="gt_row gt_center">0.75, 0.88</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">DIVISION</td>
<td headers="estimate" class="gt_row gt_center"><br /></td>
<td headers="conf.low" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    East North Central</td>
<td headers="estimate" class="gt_row gt_center">—</td>
<td headers="conf.low" class="gt_row gt_center">—</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Mountain</td>
<td headers="estimate" class="gt_row gt_center">1.20</td>
<td headers="conf.low" class="gt_row gt_center">1.02, 1.42</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;">0.032</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    New England</td>
<td headers="estimate" class="gt_row gt_center">2.80</td>
<td headers="conf.low" class="gt_row gt_center">2.49, 3.15</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    South Atlantic</td>
<td headers="estimate" class="gt_row gt_center">1.14</td>
<td headers="conf.low" class="gt_row gt_center">1.04, 1.25</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;">0.004</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    West North Central</td>
<td headers="estimate" class="gt_row gt_center">1.16</td>
<td headers="conf.low" class="gt_row gt_center">1.05, 1.27</td>
<td headers="p.value" class="gt_row gt_center" style="font-weight: bold;">0.002</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    West South Central</td>
<td headers="estimate" class="gt_row gt_center">0.99</td>
<td headers="conf.low" class="gt_row gt_center">0.87, 1.12</td>
<td headers="p.value" class="gt_row gt_center">0.8</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="4"><span class='gt_from_md'>Abbreviations: CI = Confidence Interval, OR = Odds Ratio</span></td>
    </tr>
  </tfoot>
</table>
</div>

*Note*. Odds ratios and 95% confidence intervals were estimated using the training set (*n* = 41,924). White individuals, males, respondents with less than a high school diploma, married respondents, flu-vaccinated respondents, health-insured respondents, respondents who reported at least one of the selected underlying health conditions, and the East North Central division served as the reference groups for this analysis.

#### Model Diagnostics

We verified that there was no problematic multicollinearity among our predictors using the generalized variance inflation factor (GVIF). Because several predictors were categorical with multiple degrees of freedom, we looked at the adjusted GVIF values.

``` r
# look at VIFS to assess multicollinearity
car::vif(model_logistic) |>
  as.data.frame() |>
  rownames_to_column("Predictor") |>
  gt() |>
  fmt_number(columns = -Df, decimals = 2)
```

<div id="wqmcwoxlli" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#wqmcwoxlli table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
&#10;#wqmcwoxlli thead, #wqmcwoxlli tbody, #wqmcwoxlli tfoot, #wqmcwoxlli tr, #wqmcwoxlli td, #wqmcwoxlli th {
  border-style: none;
}
&#10;#wqmcwoxlli p {
  margin: 0;
  padding: 0;
}
&#10;#wqmcwoxlli .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}
&#10;#wqmcwoxlli .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}
&#10;#wqmcwoxlli .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}
&#10;#wqmcwoxlli .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}
&#10;#wqmcwoxlli .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}
&#10;#wqmcwoxlli .gt_column_spanner_outer:first-child {
  padding-left: 0;
}
&#10;#wqmcwoxlli .gt_column_spanner_outer:last-child {
  padding-right: 0;
}
&#10;#wqmcwoxlli .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}
&#10;#wqmcwoxlli .gt_spanner_row {
  border-bottom-style: hidden;
}
&#10;#wqmcwoxlli .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}
&#10;#wqmcwoxlli .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}
&#10;#wqmcwoxlli .gt_from_md > :first-child {
  margin-top: 0;
}
&#10;#wqmcwoxlli .gt_from_md > :last-child {
  margin-bottom: 0;
}
&#10;#wqmcwoxlli .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}
&#10;#wqmcwoxlli .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#wqmcwoxlli .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}
&#10;#wqmcwoxlli .gt_row_group_first td {
  border-top-width: 2px;
}
&#10;#wqmcwoxlli .gt_row_group_first th {
  border-top-width: 2px;
}
&#10;#wqmcwoxlli .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#wqmcwoxlli .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_first_summary_row.thick {
  border-top-width: 2px;
}
&#10;#wqmcwoxlli .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#wqmcwoxlli .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}
&#10;#wqmcwoxlli .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#wqmcwoxlli .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#wqmcwoxlli .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#wqmcwoxlli .gt_left {
  text-align: left;
}
&#10;#wqmcwoxlli .gt_center {
  text-align: center;
}
&#10;#wqmcwoxlli .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
&#10;#wqmcwoxlli .gt_font_normal {
  font-weight: normal;
}
&#10;#wqmcwoxlli .gt_font_bold {
  font-weight: bold;
}
&#10;#wqmcwoxlli .gt_font_italic {
  font-style: italic;
}
&#10;#wqmcwoxlli .gt_super {
  font-size: 65%;
}
&#10;#wqmcwoxlli .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}
&#10;#wqmcwoxlli .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}
&#10;#wqmcwoxlli .gt_indent_1 {
  text-indent: 5px;
}
&#10;#wqmcwoxlli .gt_indent_2 {
  text-indent: 10px;
}
&#10;#wqmcwoxlli .gt_indent_3 {
  text-indent: 15px;
}
&#10;#wqmcwoxlli .gt_indent_4 {
  text-indent: 20px;
}
&#10;#wqmcwoxlli .gt_indent_5 {
  text-indent: 25px;
}
&#10;#wqmcwoxlli .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}
&#10;#wqmcwoxlli div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="Predictor">Predictor</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="GVIF">GVIF</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Df">Df</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="GVIF^(1/(2*Df))">GVIF^(1/(2*Df))</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="Predictor" class="gt_row gt_left">RACE</td>
<td headers="GVIF" class="gt_row gt_right">1.42</td>
<td headers="Df" class="gt_row gt_right">7</td>
<td headers="GVIF^(1/(2*Df))" class="gt_row gt_right">1.03</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">SEXVAR</td>
<td headers="GVIF" class="gt_row gt_right">1.05</td>
<td headers="Df" class="gt_row gt_right">1</td>
<td headers="GVIF^(1/(2*Df))" class="gt_row gt_right">1.02</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">EDUCATION</td>
<td headers="GVIF" class="gt_row gt_right">1.15</td>
<td headers="Df" class="gt_row gt_right">3</td>
<td headers="GVIF^(1/(2*Df))" class="gt_row gt_right">1.02</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">MARITAL</td>
<td headers="GVIF" class="gt_row gt_right">1.19</td>
<td headers="Df" class="gt_row gt_right">5</td>
<td headers="GVIF^(1/(2*Df))" class="gt_row gt_right">1.02</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">FLUSHOT</td>
<td headers="GVIF" class="gt_row gt_right">1.02</td>
<td headers="Df" class="gt_row gt_right">1</td>
<td headers="GVIF^(1/(2*Df))" class="gt_row gt_right">1.01</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">HLTHINSR</td>
<td headers="GVIF" class="gt_row gt_right">1.15</td>
<td headers="Df" class="gt_row gt_right">1</td>
<td headers="GVIF^(1/(2*Df))" class="gt_row gt_right">1.07</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">IMMUNOCOMP</td>
<td headers="GVIF" class="gt_row gt_right">1.05</td>
<td headers="Df" class="gt_row gt_right">1</td>
<td headers="GVIF^(1/(2*Df))" class="gt_row gt_right">1.03</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">DIVISION</td>
<td headers="GVIF" class="gt_row gt_right">1.18</td>
<td headers="Df" class="gt_row gt_right">5</td>
<td headers="GVIF^(1/(2*Df))" class="gt_row gt_right">1.02</td></tr>
  </tbody>
  &#10;</table>
</div>

Cross-tabulations in the training set revealed small counts for the Native Hawaiian/Pacific Islander group. However, the coefficient estimates and standard errors did not indicate evidence of complete separation. Therefore, we kept all racial/ethnic categories as is for the model.

``` r
# Check for small cell counts across predictor categories
predictors <- c(
  "FLUSHOT", "EDUCATION", "RACE", "HLTHINSR",
  "IMMUNOCOMP", "MARITAL", "DIVISION", "SEXVAR"
)

for (var in predictors) {
  tab <- table(train_df[[var]], train_df$COVIDVAC)
  
  if (any(tab < 20)) {
    cat("\nSmall cell (< 20) in:", var, "\n")
    print(tab)
  }
}
```

    ## 
    ## Small cell (< 20) in: RACE 
    ##                                
    ##                                 Unvaccinated Vaccinated
    ##   White                                 5307      30331
    ##   Black                                  466       2626
    ##   Hispanic/Latino                        317       1236
    ##   Asian                                   33        448
    ##   NH/PI                                    7         33
    ##   American Indian/Alaska Native          120        468
    ##   Mixed race                              38        158
    ##   Other                                   84        252

### Selecting Classification Threshold

We used the validation set to evaluate the model’s predictive performance and select a classification threshold before conducting the final evaluation on the test set.

The model achieved an AUC of 0.8236 on the validation set, indicating it was good at distinguishing between vaccinated and unvaccinated individuals.

``` r
# for everyone in val set, model predicts probability 0-1 of being vaccinated
validation_df$pred_prob <- predict(
  model_logistic,
  newdata = validation_df,
  type = "response"
)

summary(validation_df$pred_prob)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##  0.3005  0.7256  0.9422  0.8449  0.9776  0.9975

``` r
# how well the model differentiates vaccinated vs. unvaccinated across
# different classification thresholds
roc_validation <- roc(
  response = validation_df$COVIDVAC,
  predictor = validation_df$pred_prob,
  levels = c("Unvaccinated", "Vaccinated"),
  direction = "<"
)

plot(
  roc_validation,
  main = "Validation ROC Curve"
)
```

![](DS_FinalProject_Dec9_files/figure-gfm/validation-1.png)<!-- -->

``` r
auc(roc_validation)
```

    ## Area under the curve: 0.8236

Because the dataset was imbalanced, with approximately 85% vaccinated and 15% unvaccinated individuals, the default 0.50 classification threshold might not provide the best balance between sensitivity and specificity. Therefore, the Youden index was used to identify an alternative optimal threshold using the validation set.

The Youden index identified an optimal classification threshold of 0.8442. Individuals with predicted vaccination probabilities greater than or equal to this threshold were classified as vaccinated, while those with probabilities below the threshold were classified as unvaccinated.

``` r
# find the optimal threshold that max. Youden index
best_thresh <- coords(
  roc_validation,
  x = "best",
  input = "threshold",
  ret = "threshold",
  best.method = "youden"
)$threshold[1]

best_thresh
```

    ## [1] 0.8441718

### Model Testing

We then generated predicted probabilities of individuals being vaccinated in the test set using our model:

``` r
# generate predicted probabilties 
test_df$pred_prob <- predict(
  model_logistic,
  newdata = test_df,
  type = "response"
)

summary(test_df$pred_prob)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##  0.2710  0.7387  0.9468  0.8496  0.9777  0.9975

We created test predictions that used both the standard 0.50 cutoff and the optimal Youden cutoff for comparisons:

``` r
# use standard cutoff
test_df$pred_class_050 <- factor(
  ifelse(test_df$pred_prob >= 0.50,
         "Vaccinated", "Unvaccinated"),
  levels = levels(test_df$COVIDVAC)
)

# apply optimal youden cutoff
test_df$pred_class_youden <- factor(
  ifelse(test_df$pred_prob >= best_thresh,
         "Vaccinated", "Unvaccinated"),
  levels = levels(test_df$COVIDVAC)
)

# create confusion matrices
cm_050 <- confusionMatrix(
  test_df$pred_class_050,
  test_df$COVIDVAC,
  positive = "Vaccinated"
)

cm_youden <- confusionMatrix(
  test_df$pred_class_youden,
  test_df$COVIDVAC,
  positive = "Vaccinated"
)
```

The default 0.50 threshold achieved 85.1% accuracy and 99.1% sensitivity but only 6.8% specificity, showing that the model struggled to correctly identify unvaccinated individuals.

In contrast, the Youden threshold of 0.8442 achieved 70.7% accuracy, 68.1% sensitivity, and 85.1% specificity. Balanced accuracy increased from 52.9% to 76.6%, indicating a better balance between identifying vaccinated and unvaccinated individuals. Although the Youden threshold reduced overall accuracy and sensitivity, it improved specificity.

``` r
# create nicely formatted table for performance comparisons
performance_table <- tibble(
  Threshold = c("0.50", "Youden (0.8442)"),
  Accuracy = c(
    cm_050$overall["Accuracy"],
    cm_youden$overall["Accuracy"]
  ),
  Sensitivity = c(
    cm_050$byClass["Sensitivity"],
    cm_youden$byClass["Sensitivity"]
  ),
  Specificity = c(
    cm_050$byClass["Specificity"],
    cm_youden$byClass["Specificity"]
  ),
  Balanced_Accuracy = c(
    cm_050$byClass["Balanced Accuracy"],
    cm_youden$byClass["Balanced Accuracy"]
  )
)

performance_table |>
  gt() |>
  fmt_number(
    columns = -Threshold,
    decimals = 3
  )
```

<div id="xfhpfjmmwd" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#xfhpfjmmwd table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
&#10;#xfhpfjmmwd thead, #xfhpfjmmwd tbody, #xfhpfjmmwd tfoot, #xfhpfjmmwd tr, #xfhpfjmmwd td, #xfhpfjmmwd th {
  border-style: none;
}
&#10;#xfhpfjmmwd p {
  margin: 0;
  padding: 0;
}
&#10;#xfhpfjmmwd .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}
&#10;#xfhpfjmmwd .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}
&#10;#xfhpfjmmwd .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}
&#10;#xfhpfjmmwd .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}
&#10;#xfhpfjmmwd .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}
&#10;#xfhpfjmmwd .gt_column_spanner_outer:first-child {
  padding-left: 0;
}
&#10;#xfhpfjmmwd .gt_column_spanner_outer:last-child {
  padding-right: 0;
}
&#10;#xfhpfjmmwd .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}
&#10;#xfhpfjmmwd .gt_spanner_row {
  border-bottom-style: hidden;
}
&#10;#xfhpfjmmwd .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}
&#10;#xfhpfjmmwd .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}
&#10;#xfhpfjmmwd .gt_from_md > :first-child {
  margin-top: 0;
}
&#10;#xfhpfjmmwd .gt_from_md > :last-child {
  margin-bottom: 0;
}
&#10;#xfhpfjmmwd .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}
&#10;#xfhpfjmmwd .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#xfhpfjmmwd .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}
&#10;#xfhpfjmmwd .gt_row_group_first td {
  border-top-width: 2px;
}
&#10;#xfhpfjmmwd .gt_row_group_first th {
  border-top-width: 2px;
}
&#10;#xfhpfjmmwd .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#xfhpfjmmwd .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_first_summary_row.thick {
  border-top-width: 2px;
}
&#10;#xfhpfjmmwd .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#xfhpfjmmwd .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}
&#10;#xfhpfjmmwd .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#xfhpfjmmwd .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#xfhpfjmmwd .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#xfhpfjmmwd .gt_left {
  text-align: left;
}
&#10;#xfhpfjmmwd .gt_center {
  text-align: center;
}
&#10;#xfhpfjmmwd .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
&#10;#xfhpfjmmwd .gt_font_normal {
  font-weight: normal;
}
&#10;#xfhpfjmmwd .gt_font_bold {
  font-weight: bold;
}
&#10;#xfhpfjmmwd .gt_font_italic {
  font-style: italic;
}
&#10;#xfhpfjmmwd .gt_super {
  font-size: 65%;
}
&#10;#xfhpfjmmwd .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}
&#10;#xfhpfjmmwd .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}
&#10;#xfhpfjmmwd .gt_indent_1 {
  text-indent: 5px;
}
&#10;#xfhpfjmmwd .gt_indent_2 {
  text-indent: 10px;
}
&#10;#xfhpfjmmwd .gt_indent_3 {
  text-indent: 15px;
}
&#10;#xfhpfjmmwd .gt_indent_4 {
  text-indent: 20px;
}
&#10;#xfhpfjmmwd .gt_indent_5 {
  text-indent: 25px;
}
&#10;#xfhpfjmmwd .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}
&#10;#xfhpfjmmwd div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="Threshold">Threshold</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Accuracy">Accuracy</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Sensitivity">Sensitivity</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Specificity">Specificity</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Balanced_Accuracy">Balanced_Accuracy</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="Threshold" class="gt_row gt_left">0.50</td>
<td headers="Accuracy" class="gt_row gt_right">0.851</td>
<td headers="Sensitivity" class="gt_row gt_right">0.991</td>
<td headers="Specificity" class="gt_row gt_right">0.068</td>
<td headers="Balanced_Accuracy" class="gt_row gt_right">0.529</td></tr>
    <tr><td headers="Threshold" class="gt_row gt_left">Youden (0.8442)</td>
<td headers="Accuracy" class="gt_row gt_right">0.707</td>
<td headers="Sensitivity" class="gt_row gt_right">0.681</td>
<td headers="Specificity" class="gt_row gt_right">0.851</td>
<td headers="Balanced_Accuracy" class="gt_row gt_right">0.766</td></tr>
  </tbody>
  &#10;</table>
</div>

We also looked at the test set AUC to see how well the model distinguishes vaccinated vs. unvaccinated people across all possible classification thresholds, and generated the test ROC curve.

The model achieved an AUC of 0.8206 on the test set, indicating it was good at discriminating between vaccinated and unvaccinated individuals. This was consistent with the validation AUC of 0.8236, suggesting that the model’s discriminatory performance generalized well to unseen observations.

``` r
# calculate test set auc
roc_test <- roc(
  response = test_df$COVIDVAC,
  predictor = test_df$pred_prob,
  levels = c("Unvaccinated", "Vaccinated"),
  direction = "<"
)

auc(roc_test)
```

    ## Area under the curve: 0.8206

``` r
# roc curve plot
plot(
  roc_test,
  main = "Test Set ROC Curve"
)
```

![](DS_FinalProject_Dec9_files/figure-gfm/test-auc-1.png)<!-- -->

## Conclusions

Our primary goal was to examine how accurately demographic, health-related, and geographic characteristics could predict individuals’ COVID-19 vaccination status using data from the 2023 BRFSS dataset. Specifically, we looked at participants’ education level, marital status, sex, race/ethnicity, past-year flu vaccination status, health insurance coverage, selected underlying health conditions, and U.S. Census division as predictors in a logistic regression model to predict whether individuals reported receiving at least one COVID-19 vaccination. Several demographic, health-related, and geographic categories were significantly associated with vaccination odds, although respondent sex was not.

Overall, the model demonstrated good discriminatory ability on the test set (*n* = 13,102, ROC-AUC = 0.8206). The validation AUC was similarly high (0.8236), suggesting that the model’s ability to distinguish between vaccinated and unvaccinated individuals was consistent across both the validation and test sets. The logistic regression results also showed that several demographic, health-related, and geographic characteristics were associated with COVID-19 vaccination status, while respondent sex was not significantly associated.

We observed that the class imbalance between vaccinated and unvaccinated individuals (~85% vs. ~15%) influenced the trade-offs in classification performance. The standard 0.50 cutoff resulted in high overall accuracy (85.1%) and sensitivity (99.1%), but low specificity (6.8%) for unvaccinated respondents. In comparison, using the Youden index to select a classification threshold of 0.8442 on the validation set improved test-set specificity to 85.1% and balanced accuracy to 76.6%, at the cost of reducing sensitivity to 68.1% and overall accuracy to 70.7%. These findings demonstrate how classification threshold selection can affect a model’s ability to identify individuals in the minority outcome group.

### Limitations

We note that our findings are limited by the nature of the 2023 BRFSS dataset. The BRFSS collects self-reported data from one randomly selected adult respondent per household; the survey is also administered over the phone with a state public health official (CDC, 2022a). Due to the political polarization surrounding COVID-19 vaccination and vaccination status in the U.S., it is possible that individuals may not have answered truthfully. Moreover, the randomly selected adult respondent’s vaccination status and characteristics may not reflect those of the rest of their household. Because data collection occurred throughout 2023 and the survey is cross-sectional, responses reflect only a limited snapshot from when an individual was interviewed in 2023 rather than their current status.

In addition, because we inherit the limitations of the scope of the BRFSS data, we could not assess other key drivers of vaccination, such as access to places that provide vaccination, as well as individual perceptions, including perceived risk, trust in institutions, and political or ideological factors, that Al-Shurman et al. (2021) posited as important in the Health Belief Model for vaccination intention.

For our analysis specifically, we converted states into Census divisions and dropped three divisions that did not have any valid responses available after filtering the data to retain only respondents with valid responses to all predictor variables. This may have obscured state-level differences within a region and excluded geographic areas that were not represented in the model. Additionally, because our analysis used complete cases, the resulting sample may differ from the broader BRFSS population, potentially limiting the generalizability of our findings.

Additionally, our analysis did not incorporate BRFSS survey weights or account for the complex survey design. Consequently, our unweighted complete-case sample may not fully represent the broader U.S. adult population.

### Future Directions

From these insights, public health organizations such as the CDC and policymakers interested in promoting public welfare may consider further investigating the relationships between routine preventive care, such as seasonal flu vaccination, health insurance coverage, and COVID-19 vaccination. Our findings also revealed associations between education level, geographic division, and vaccination patterns. As such, future public health outreach strategies may benefit from considering available resources and the unique needs of local communities when developing targeted interventions.

Future analyses may also benefit from going beyond additive models. Adding interaction terms would allow for the effects of predictors to vary across subgroups, which may account for more nuance among the demographic and health-related variables. Moreover, future work may benefit from analyzing more recent data to compare how COVID-19 vaccination status, intentions, and attitudes towards vaccination have changed in the years since the conclusion of the pandemic. Comparing BRFSS findings with [data from other public health organizations, such as the WHO](https://data.who.int/dashboards/covid19/data#:~:text=Quarterly%20timeseries%20data%20on%20the%20uptake%20of,Download.%20*%202024%20COVID%2D19%20vaccination%20policy%20data. "Link to WHO data"), could also provide an international perspective on vaccination patterns and allow for comparisons across different populations and public health contexts.

Since the BRFSS lacked direct assessments of vaccination attitudes, we would be interested in further exploring the relationships between the predictors we included, individual perceptions of vaccination, and COVID-19 vaccination status. Ideally, acquiring qualitative or longitudinal data may provide richer insights into personal reasons and, more importantly, systemic barriers that may contribute to disparities in COVID-19 vaccination status across the U.S.

## References

Al-Shurman, B. A., Khan, A. F., Mac, C., Majeed, M., & Butt, Z. A. (2021). What demographic, social, and contextual factors influence the intention to use COVID-19 vaccines: A scoping review. International Journal of Environmental Research and Public Health, 18(17), 9342. PMC. <https://doi.org/10.3390/ijerph18179342>

Bolsen, T., & Palm, R. (2022). Politicization and COVID-19 vaccine resistance in the U.S. Progress in Molecular Biology and Translational Science, 188(1), 81–100. <https://doi.org/10.1016/bs.pmbts.2021.10.002>

Bruxvoort, K. J., Sy, L. S., Hong, V., Lewin, B., Qian, L., Huang, X., Holmquist, K. J., Han, B., & Xu, S. (2023). Factors associated with uptake of bivalent mRNA COVID-19 vaccines in a large US health care system. *Vaccine*, *41*(49), 7460–7468. PubMed. <https://doi.org/10.1016/j.vaccine.2023.11.012>

CDC. (2022a). BRFSS frequently asked questions (FAQs). CDC. <https://www.cdc.gov/brfss/about/brfss_faq.htm>

CDC. (2022b). BRFSS history fact sheet \[PDF\]. <https://www.cdc.gov/brfss/factsheets/pdf/brfss-history.pdf>

CDC. (2025a). BRFSS overview \[PDF\]. <https://www.cdc.gov/brfss/annual_data/2023/pdf/Overview_2023-508.pdf>

CDC. (2025b). 2023 BRFSS codebook CDC \[Codebook\]. <https://www.cdc.gov/brfss/annual_data/annual_2023.html>

CDC. (2025c). 2023 BRFSS data \[Dataset\]. <https://www.cdc.gov/brfss/annual_data/annual_2023.html>

CDC. (2025d). 2023 BRFSS survey data and documentation. CDC. <https://www.cdc.gov/brfss/annual_data/annual_2023.html>

Fitzpatrick, M., Moghadas, S., Pandey, A., & Galvani, A. (2022, December 13). Two years of U.S. COVID-19 vaccines have prevented millions of hospitalizations and deaths. The Commonwealth Fund. <https://www.commonwealthfund.org/blog/2022/two-years-covid-vaccines-prevented-millions-deaths-hospitalizations>

Jennings, W., Valgarðsson, V., McKay, L., Stoker, G., Mello, E., & Muhammad Baniamin, H. (2023). Trust and vaccine hesitancy during the COVID-19 pandemic: A cross-national analysis. Vaccine: X, 14, 100299. <https://doi.org/10.1016/j.jvacx.2023.100299>

Khan, A., Zhu, Y., Babcock, H. M., Busse, L. W., Duggal, A., Exline, M. C., Gaglani, M., Gibbs, K. W., Gong, M. N., Ginde, A. A., Hager, D. N., Hope, A. A., Hyde, J., Johnson, N. J., Kwon, J. H., Mohr, N. M., O’Rourke, M., Peltan, I. D, Mallow, C., … Investigating Respiratory Viruses in the Acutely Ill (IVY) Network. (2025). COVID-19 and influenza vaccine hesitancy among adults hospitalized in the United States, 2019-2022. *Vaccine*, *48*, 126806. PubMed Central. <https://doi.org/10.1016/j.vaccine.2025.126806>

Liu, H., Nowak, G. R., Wang, J., & Luo, Z. (2023). A national study of marital status differences in early uptake of COVID-19 vaccine among older americans. *Geriatrics*, *8*(4), 69–69. <https://doi.org/10.3390/geriatrics8040069>

Lupu, D., & Tiganasu, R. (2024). Does education influence COVID-19 vaccination? A global view. *Heliyon*, *10*(3), Article e24709. <https://doi.org/10.1016/j.heliyon.2024.e24709>

Masters, N. B., Zhou, T., Meng, L., Lu, P.-J., Kriss, J. L., Black, C., Omari, A., Boone, K., Weiss, D., Carter, R. J., Brewer, N. T., & Singleton, J. A. (2022). Geographic heterogeneity in behavioral and social drivers of COVID-19 vaccination. *American Journal of Preventive Medicine*, *63*(6), 883–893. <https://doi.org/10.1016/j.amepre.2022.06.016>

U.S. Census Bureau. (2021, October 8). *Geographic levels*. United States Census Bureau. <https://www.census.gov/programs-surveys/economic-census/guidance-geographies/levels.html>

Wu, C. (2022). Racial concentration and dynamics of COVID-19 vaccination in the United States. *SSM - Population Health*, 101198. <https://doi.org/10.1016/j.ssmph.2022.101198>

Zintel, S., Flock, C., Arbogast, A. L., Forster, A., von Wagner, C., & Sieverding, M. (2022). Gender differences in the intention to get vaccinated against COVID-19: A systematic review and meta-analysis. *Journal of Public Health*, *31*. <https://doi.org/10.1007/s10389-021-01677-w>
