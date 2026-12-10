README
================

# What Factors Predict COVID-19 Vaccination Status?

### Lilly Zarmehrbakhsh and Abby Nam

Here, we present a summary of our Final Project. For more in-depth information, please see the link to our walkthrough video, presentation, and link to run the RMarkdown file in Kaggle Cloud provided below. 

### Table of Contents

1. [Business Understanding](#business-understanding)
2. [Data Understanding](#data-understanding)
3. [Exploratory Data Analysis](#exploratory-data-analysis)
4. [Modeling & Evaluating](#modeling--evaluating)
5. [Conclusions](#conclusions)
6. [Limitations](#limitations)
7. [Future Directions](#future-directions)
8. [References](#references)

## Business Understanding

In March 2020, the World Health Organization declared COVID-19 a global pandemic. In response to mounting fatalities, vaccines were rapidly developed and tested by biotechnology companies such as Pfizer and Moderna. In the U.S., vaccines became publicly available as early as December 2020. From December 2020 through November 2022, COVID-19 vaccination programs across the U.S. were estimated to have prevented more than 18.5 million additional hospitalizations and 3.2 million additional deaths (Fitzpatrick et al., 2022).

COVID-19 soon became a politically polarized issue in the U.S., partially owing to partisan differences in political leaders’ acceptance of public health responses (Bolsen & Palm, 2022). Political identity and trust in scientific institutions were consequently associated with individuals’ willingness to receive COVID-19 vaccinations (Jennings et al., 2023). Additionally, vaccination patterns varied across demographic and geographic groups, suggesting that individual and contextual characteristics may contribute to differences in vaccine uptake (Bolsen & Palm, 2022).

Although previous research has investigated how demographic factors influence intent to obtain COVID-19 vaccinations during the heart of the pandemic, fewer studies have examined the complex interplay between demographic factors, individual perceptions about healthcare and vaccinations, and systemic barriers that may impact vaccination status, particularly in the years after COVID mandates and restrictions were relaxed. To bridge this gap in the literature, we investigated the following question:

> **How accurately can demographic, health-related, and geographic characteristics predict whether an individual has received a COVID-19 vaccination?**

## Data Understanding

We used 2023 Behavioral Risk Factor Surveillance System (BRFSS) survey data [publicly available on the Center for Disease Control and Prevention (CDC) website](https://www.cdc.gov/brfss/annual_data/annual_2023.html "Link to 2023 BRFSS information") (CDC, 2025c). We used this dataset because it included relevant demographic, health-related, and geographic variables needed to investigate our research question, along with a large sample size.

The original dataset contained **433,323 respondents** and **350 variables**. After data preparation and complete-case filtering, the final analytic sample included **65,507 respondents**.

Due to the size of the dataset, we only list the relevant attributes and variables that we transformed or merged in the table. Please see [the CDC's detailed codebook](https://www.cdc.gov/brfss/annual_data/2023/zip/codebook23_llcp-v2-508.zip "Download the codebook") (CDC, 2025b) for more information.

| Attribute | Description | Data Type |
|:---|:---|:---|
| `_STATE` | Federal Information Processing Standard (FIPS) code identifying states and territories represented in the dataset. Kentucky and Pennsylvania are excluded from the 2023 data. | Nominal |
| `SEXVAR` | Self-reported participant sex. The survey does not collect additional gender identity information. | Nominal |
| `_EDUCAG` | Education level of the respondent. | Ordinal |
| `MARITAL` | Marital status of the respondent. | Nominal |
| `RRCLASS3` | Respondent race, as perceived by others. | Nominal |
| `_HLTHPL1` | Whether the respondent has health insurance. | Nominal |
| `FLUSHOT7` | Whether the respondent received a flu shot in the past 12 months. | Nominal |
| `COVIDVA1` | Whether the respondent has ever received at least one dose of a COVID-19 vaccine. | Nominal |
| `CHCOCNC1` | Whether the respondent has ever had any form of cancer. | Nominal |
| `CHCKDNY2` | Whether the respondent has kidney disease. | Nominal |
| `CHCCOPD3` | Whether the respondent has a respiratory disease. | Nominal |

### Data Preparation
* For ease of analysis and the purpose of our research question, we recoded responses where individuals responded "Refused" and "Don't know/Not sure" as Missing (NA) across all variables. 
* We created a new composite variable, IMMUNOCOMP, that represents individuals who have underlying health conditions (cancer, kidney disease, respiratory disease). 
* We excluded individuals from U.S. territories (Guam, Puerto Rico, Virgin Islands) and transformed the STATE variable to reflect U.S. Census divisions rather than individual states.
[![](https://raw.githubusercontent.com/abbynam/ds201_finalproject/main/censusregions.png)](https://www2.census.gov/geo/pdfs/maps-data/maps/reference/us_regdiv.pdf)

## Exploratory Data Analysis

For more in-depth information on our findings, please see our notebook. We present the most interesting findings from our EDA here. 

The following figures highlight key patterns in the 2023 BRFSS dataset, including respondent demographics, health characteristics, and differences in COVID-19 vaccination rates across selected predictors.

### Participant Characteristics
Most respondents resided in the South Atlantic, West North Central, and Pacific divisions of the U.S. There were slightly more female respondents than male respondents. 42.9% of respondents were college graduates, and 51.8% of respondents were married. Most respondents identified as White, though a substantial proportion of participants did not respond to the race question.

![Demographic Characteristics](https://raw.githubusercontent.com/abbynam/covid19-vacstatus/main/DS_FinalProject_files/figure-gfm/demo-viz-1.png)

A slightly higher percentage of individuals reported not receiving a flu vaccination within the past 12 months. The majority of respondents reported having health insurance coverage of some kind. Most participants did not report any of the selected underlying health conditions.

![Health Characteristics](https://raw.githubusercontent.com/abbynam/covid19-vacstatus/main/DS_FinalProject_files/figure-gfm/health-viz-1.png)

Most participants reported being vaccinated for COVID-19 at least once. Note that a substantial proportion of participants did not respond to this question.

![COVID-19 Vaccination Status](https://raw.githubusercontent.com/abbynam/covid19-vacstatus/main/DS_FinalProject_files/figure-gfm/covid-viz-1.png)

*Figure 5. Distribution of respondents by COVID-19 vaccination status.*

### COVID-19 Vaccination Across Predictors

The following figures compare COVID-19 vaccination rates across selected health-related, geographic, and demographic characteristics. These comparisons use pairwise complete cases, so sample sizes vary between figures.

Respondents who were vaccinated for the flu in the past 12 months reported a higher COVID-19 vaccination rate than those who were not vaccinated for the flu:

![COVID-19 Vaccination by Flu Vaccination Status](https://raw.githubusercontent.com/abbynam/covid19-vacstatus/main/DS_FinalProject_files/figure-gfm/flu-vaccination-1.png)

Respondents who had health insurance coverage reported a higher COVID-19 vaccination rate than those who did not:

![COVID-19 Vaccination by Health Insurance Status](https://raw.githubusercontent.com/abbynam/covid19-vacstatus/main/DS_FinalProject_files/figure-gfm/health-insr-1.png)

COVID-19 vaccination rates seem to also vary across Census divisions. We only kept respondents with non-missing COVIDVAC and DIVISION responses, so more divisions appear here than in the final analytic sample.

![COVID-19 Vaccination by Census Division](https://raw.githubusercontent.com/abbynam/covid19-vacstatus/main/DS_FinalProject_files/figure-gfm/division-status-1.png)

College graduates had the highest vaccination rate. This percentage decreased among respondents with some college education, high school graduates, and respondents without a high school diploma. Overall, the results suggest a positive relationship between education level and COVID-19 vaccination, with respondents who had higher levels of education more likely to report being vaccinated.

![COVID-19 Vaccination by Education Level](https://raw.githubusercontent.com/abbynam/covid19-vacstatus/main/DS_FinalProject_files/figure-gfm/edu-graph-1.png)

## Modeling & Evaluating

We trained a binary logistic regression model to predict COVID-19 vaccination status using demographic, health-related, and geographic characteristics.

The model included race/ethnicity, sex, education level, marital status, past-year flu vaccination, health insurance coverage, a composite indicator of selected underlying health conditions (IMMUNOCOMP), and U.S. Census division.

We used an 80/20 training-test split for our data, and further split the training set into a training set and validation set: 
* Training set (_n_ = 41,924): Used to fit the logistic regression model.
* Validation set (_n_ = 10,481): Used to evaluate preliminary performance and select the classification threshold.
* Test set (_n_ = 13,102): Used for final evaluation on previously unseen data.

### Model Performance

The model achieved an AUC of 0.8236 on the validation set and 0.8206 on the held-out test set, indicating it was able to distinguish between vaccinated and unvaccinated respondents fairly well. 

#### Choosing the Classification Threshold

Because approximately 85% of respondents were vaccinated and 15% were unvaccinated, the default 0.50 classification threshold could favor predictions of the majority class (vaccinated). We therefore used the Youden index on the validation set to select an alternative classification threshold of 0.8442. We then compared the performance of the default and selected thresholds on the test set. 

The default 0.50 threshold achieved 85.1% accuracy and 99.1% sensitivity but only 6.8% specificity, showing that the model struggled to correctly identify unvaccinated individuals. In contrast, the Youden threshold of 0.8442 achieved 70.7% accuracy, 68.1% sensitivity, and 85.1% specificity. Balanced accuracy increased from 52.9% to 76.6%, indicating a better balance between identifying vaccinated and unvaccinated individuals. Although the Youden threshold reduced overall accuracy and sensitivity, it improved specificity.

<div id="xfhpfjmmwd" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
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
