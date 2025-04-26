# Overview
Here we will be describing the pipeline to scoring the assessments that will be reported in the parent report form. 

## Overall Goal
To provide each child a score on their cognitive performance, mental health state, and physical abilities that either meet certain standardized thresholds of ability or give information about their ranking in comparison to their peers. 

## Scoring Methods
We will employ three scoring method approaches. The first will use **standardized thresholds** to indicate the child's degree of ableness for a specific task or test (This will strictly apply to measures of seeing and hearing ability). The next will incorporate 2-parameter logistic models (2PL) or graded response models (GRM) to calculate **theta values** of performance. This will only occur with datasets that have at least 150 appropriate observations for 2PL or 200 for GRM. The choice of 2PL or GRM models depends on the number of unique responses for items of an assessment, with dichotomous responses being appropriate for 2PL while three unique responses appropriate for GRM. The last scoring approach will utilize **z-scores**, which will apply to datasets where there are not enough observations to run the IRT models.

## Age Groups
Depending on the task, some of the data will be grouped by age ranges before the aforementioned scores are calculated. This will be to mitigate/control for the effect of age, which we expected will be positively correlate with performance. The proposed age groups are (this may change in the future):

1. 2-4 (Some children were recruited that are slightly older than 2)
2. 5-8 
3. 9-12
4. 13-15
5. 16-19

Again, this age grouping will apply to specific tasks but not all of them.

## Missing Data
There will be two techniques implemented to handle missing data, which are dependent on the scoring method. For the physical assessments that require standardized thresholds, we will not be scoring ability if their data is missing. For any tasks that are eligible for the 2PL or GRM approach, their missing data will be handled by the model, since it can do that. For any tasks that we have to use z-scores, the missing data for each subject will be interpolate by their respective mean performance.  


## Assessments
Here is a comprehensive table describing the assessments and their scoring approaches.

| Assessment | Measure | Age Range |Age Grouping | Scoring Technique | Missing Data | Scale & Item Num |
|------------|---------|-----------|-------------|-------------------|--------------|------------------|
| Physical data  | Eyesight | 3-18 | No Grouping | Standardized Thresholds | Will Not Report if Missing | Does not Apply |
| Physical data | Hearing | 3-18 | No Grouping | Standardized Thresholds | Will Not Report if Missing | Does not Apply |
| PSC | Mental Health | 3-18 | No Age Grouping | GRM if n >= 200 else Z-scores | IRT handles or mean interpolation | 4 scales; 40 items; trichotomous items |
| CBC 3-6 | Mental Health | 1.5 - 6 | No Age Grouping | GRM if n >= 200 else Z-scores  | IRT handles or mean interpolation | 



## Age Grouping Justification

### Eyesight


### Hearing


### PSC
This assessment is identical to the PSC-35 items except we introduced 5 additional items at the end of the questionnaire. The first 35 items load onto the scales **Internalizing Problems**, **Externalizing Problems**, and **Attention Problems**. The four scale is currently unknown. Each item asks about a negative behavior or thought and its frequency is the response (0= Never; 1 = Sometimes; 2 = Often), thus the items are **trichotomous**.


### CBC 3-6



