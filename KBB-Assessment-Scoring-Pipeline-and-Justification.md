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
| PSC | Mental Health | 3-18 | No Age Grouping | GRM if n >= 200 else z-scores | IRT handles or mean interpolation | 4 scales; 40 items; trichotomous items |
| CBC 3-6 | Mental Health | 1.5 - 6 | No Age Grouping | GRM if n >= 200 else z-scores  | IRT handles or mean interpolation | 7 syndrome scales; 3 broadband scales; 5 DSM-Orientated scales; 100 items; trichotomous items |
| CBC 6-18 | Mental Health | 6-18 | 6-11; 12-18 | GRM is n >= 200 else z-scores | IRT handles or mean interpolation | 8 syndrome scales; 3 broadband scales; 6 DSM-Orientated scales; 113 items; trichotomous items |
| Receptive Vocabulary | Receptive Vocabulary | 3-18 | 2-4; 5-7; 8-10; 11-14; 15-19 | 2PL if n>= 150 else z-scores | IRT handles or mean interpolation | One composite score; 30 items |
| Pattern Reasoning | Fluid Reasoning | 5-18 | 4-8; 9-12; 13-15; 16-19 |  GRM & 2PL is n>= 200 else z-scores | IRT handles or mean interpolation | One composite score; 36 items |
| Triangles | Spatial Reasoning | 3-18 | 2-4; 5-7; 8-10; 11-14; 15-19; | GRM & 2PL is n>= 200 else z-scores | IRT handles or mean interpolation | One composite score; 27 items; first |
| Letter and Digit Span | Working Memory | 3-18 | 2-4; 5-8; 9-12; 13-18 | 2PL if n>= 150 else z-scores | IRT handles or mean interpolation | One composite score; 64 items |

## Age Grouping Justification

### Eyesight
Every child's eyesight is assessed using the same thresholds which represent level of impairment. Thus, we will follow the guidelines already available to score seeing ability for the Snellen test.

### Hearing
Every child's hearing is assessed using the same thresholds which represent level of impairment. Thus, we will follow the guidelines already available to score hearing ability for the audiometer test.

### PSC
This assessment is identical to the PSC-35 items except we introduced 5 additional items at the end of the questionnaire. The first 35 items load onto the scales **Internalizing Problems**, **Externalizing Problems**, and **Attention Problems**. The fourth scale is currently unknown. Each item asks about a negative behavior or thought and its frequency is the response (0= Never; 1 = Sometimes; 2 = Often), thus the items are **trichotomous**. **No age group** will be required for this assessment since the original 35 item one was designed for 

### CBC 3-6
This is the Child Behavior Checklist designed for children 1.5 - 5 years of age. This is an extremely comprehensive tests with many scales. We first start with the **7 syndrome scales** (narrowband scales) which are: Emotionally Reactive, Anxious/Depressed, Somatic Complaints, Withdrawn, Sleep Problems, Attention Problems, and Aggressive Behavior. Then we have **3 broadband scales** which are: Internalizing Problems, Externalizing Problems, and Total Problems. Lastly there are the **5 DSM-Oriented scales** which are: Affective Problems, Anxiety Problems, Pervasive Developmental Problems, Attention Deficit/Hyperactive Problems, and Oppositional Defiant Problems. Each item asks about the frequency of problematic behaviors (0= Not True (as far as you know); 1 = Somewhat or Sometimes True; 2 = Very True or Often True), thus the items are **trichotomous**. 





