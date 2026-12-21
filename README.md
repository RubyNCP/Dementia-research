# Investigation of association between brain volume and cognitive performance

This analysis investigates the relationship between brain volume and cognitive performance, measured using the MMSE, in participants with and without dementia.
Aims to determine whether normalised whole brain volume can predict cognitive performance and whether this relationship differs by age, sex, dementia status and education.

Dataset:

The dataset was taken from WashU Medicine, Open Access Series of Imaging Studies (OASIS), dataset OASIS-1 was used for this analysis.

MMSE: Mini-Mental State Examination
nWBV: normalised whole brain volume
Age: Age in years
sex: Male or female
CDR: Clinical dementia rating (CDR; 0 = nondemented; 0.5 = very mild dementia; 1 = mild dementia; 2 = moderate dementia)
Educ: Education level (1: less than high school grad., 2: high school grad., 3: some college, 4: college grad., 5: beyond college).

MMSE is the dependent variable
nWBV is the main predictor
Age, sex, CDR and Educ are additional predictors

Methodology:

Data was prepared by classifying CDR to CDR<=0.5 and CDR>0.5 to simplify analysis and use CDR as a categorical predictor and allow for more meaningful comparisons as few participants has mild to moderate dementia. CDR and sex were deviation coded. Education was releveled to make Educ2 the reference level so that this could be used as a baseline level of educational attainment. The continuous variables nWBV and age were scaled (each variable was centered and scaled to its standard deviation) to make results easier to interpret.

Descriptive statistics were calculated and data was visualised using a series of scattergrams.

A total of 235 participants were included in the analysis. The model used to fit the data was an ordinal logistic regression, this was used as the dependent variable, MMSE is an ordinal variable and MMSE scores showed a strong ceiling effect.

Results:

Normalised whole brain volume is associated mini mental state examination scores and could be used to predict MMSE scores, as well as alongside dementia classification and education level.
An interaction between nWBV and age was also detected, however this model including all interaction terms did not significantly improve the model.

Limitations:

- CDR as a categorical variable with unequal group sizes, some information about the severity of dementia is lost, it is also harder to detect statistical differences and reliably reproduce them.
- Data is cross-sectional so the model cannot be used to show causation and accurately predict cognitive performance based on brain scans.
- MMSE as a measure of cognitive performance is limited as there is a maximum score of 30 so results exhibit a ceiling effect.
- Education was recorded categorically so there may be significant variation within each category and categories may not be equally spaced, effect of education could be better modeled as a continuous variable, years in education.

Software and packages:

RStudio, (R version 4.6.1) was used to analyse this data, packages used included;
library(tidyverse)
library(performance)
library(sjPlot)
library(ordinal)
