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

| Assessment | Measure | Age Grouping | Scoring Technique | Missing Data | Notes |
|------------|---------|--------------|-------------------|--------------|-------|
| Physical data  | Eyesight | No grouping | Standardized Thresholds | Will Not Report if Missing |We will use thresholds that correspond to seeing ability for the Snellen test |
| Physical data | Hearing | No grouping | Standardized Thresholds | Will Not Report if Missing | We will use thresholds that correspond to hearing ability for an audiometer test |
| PSC | Mental Health | No Age Grouping | 2PL if n >= 150 else Z-scores | IRT handles or mean interpolation | 



