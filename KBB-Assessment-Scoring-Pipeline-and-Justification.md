# Overview
Here we will be describing the pipeline to scoring the assessments that will be reported in the parent report form. 

## Overall Goal
To provide each child a score on their cognitive performance, mental health state, and physical abilities that either meet certain standardized thresholds of ability or give information about their ranking in comparison to their peers. 

## Scoring Methods
We will employ three scoring method approaches. The first will use **standardized thresholds** to indicate the child's degree of ableness for a specific task or test (This will strictly apply to measures of seeing and hearing ability). The next will incorporate 2-parameter logistic models (2PL) or graded response models (GRM) to calculate **theta values** of performance. This will only occur with datasets that have at least 150 appropriate observations for 2PL or 200 for GRM. The choice of 2PL or GRM models depends on the number of unique responses for items of an assessment, with dichotomous responses being appropriate for 2PL while three unique responses appropriate for GRM. The last scoring approach will utilize **z-scores**, which will apply to datasets where there are not enough observations to run the IRT models.

## Age Groups
Depending on the task, some of the data will be grouped by age ranges before the aforementioned scores are calculated. This will be to mitigate/control for the effect of age, which we expected will be positively correlate with performance. More information available in the **Age Grouping Justification** section. 

## Missing Data
There will be two techniques implemented to handle missing data, which are dependent on the scoring method. For the physical assessments that require standardized thresholds, we will not be scoring ability if their data is missing. For any tasks that are eligible for the 2PL or GRM approach, their missing data will be handled by the model, since it can do that. For any tasks that we have to use z-scores, the missing data for each subject will be interpolate by their respective mean performance.  


## Assessments
Here is a comprehensive table describing the assessments and their scoring approaches.

| Assessment | Measure | Age Range |Age Grouping | Scoring Technique | Missing Data | Scale & Item Num |
|------------|---------|-----------|-------------|-------------------|--------------|------------------|
| Physical data  | Eyesight | 3-18 | No Grouping | Standardized Thresholds | Will Not Report if Missing | Does not Apply |
| Physical data | Hearing | 3-18 | No Grouping | Standardized Thresholds | Will Not Report if Missing | Does not Apply |
| PSC | Mental Health | 3-18 | No Age Grouping | GRM if n >= 200 else z-scores | IRT handles or mean interpolation | 4 scales; 40 items; trichotomous items |
| CBC 3-6 | Mental Health | 1.5-6 | No Age Grouping | GRM if n >= 200 else z-scores  | IRT handles or mean interpolation | 7 syndrome scales; 3 broadband scales; 5 DSM-Orientated scales; 100 items; trichotomous items |
| CBC 6-18 | Mental Health | 6-18 | 6-11; 12-18 | GRM is n >= 200 else z-scores | IRT handles or mean interpolation | 8 syndrome scales; 3 broadband scales; 113 items; trichotomous items |
| Receptive Vocabulary | Receptive Vocabulary | 3-18 | 2-4; 5-7; 8-10; 11-14; 15-19 | 2PL if n>= 150 else z-scores | IRT handles or mean interpolation | One composite score; 30 items |
| Pattern Reasoning | Fluid Reasoning | 5-18 | 4-8; 9-12; 13-15; 16-19 |  GRM & 2PL is n>= 200 else z-scores | IRT handles or mean interpolation | One composite score; 36 items |
| Triangles | Spatial Reasoning | 3-18 | 2-4; 5-7; 8-10; 11-14; 15-19; | GRM & 2PL is n>= 200 else z-scores | IRT handles or mean interpolation | One composite score; 27 items; first |
| Letter and Digit Span | Working Memory | 3-18 | 2-4; 5-8; 9-12; 13-18 | 2PL if n>= 150 else z-scores | IRT handles or mean interpolation | One composite score; 64 items |

## Age Grouping Justification

The following information was obtained from the `Age_Group_Justification_(Parent_Report).RMD` available in the KBB GitHub. 

### Eyesight
Every child's eyesight is assessed using the same thresholds which represent level of impairment. Thus, we will follow the guidelines already available to score seeing ability for the Snellen test.

### Hearing
Every child's hearing is assessed using the same thresholds which represent level of impairment. Thus, we will follow the guidelines already available to score hearing ability for the audiometer test.

### PSC
This assessment is identical to the PSC-35 items except we introduced 5 additional items at the end of the questionnaire. The first 35 items load onto the scales **Internalizing Problems**, **Externalizing Problems**, and **Attention Problems**. The fourth scale is currently unknown. Each item asks about a negative behavior or thought and its frequency is the response (0= Never; 1 = Sometimes; 2 = Often), thus the items are **trichotomous**. **No age group** will be required for this assessment since the original 35 item one was designed for ages between 4-16. However, the interpretations of the scores do change by age, with a score >= 24 in children 4-5 indicating problems and a score >=26 in children 5-16 indicating problems (we may or may not use this in our parent report). 

From our graphs below, there are several children at and above this 24 score threshold. However, we introduced 5 more items, which is biasing our scores by making them larger than what would be expected for the PSC-35. Additionally, children on average across age have a similar mean score of ~15. We also see a good number of children with scores much higher than this for all ages. Thus, when creating a standardized score for each child, we will not do it based on age groups.

| PSC Scores Across Age | PSC Sample Size by Age |
|-----------------------|------------------------|
|  ![Screenshot 2025-04-26 at 4 49 07 PM](https://github.com/user-attachments/assets/fd554349-d859-40db-8fca-4dd2258f21da) | ![Screenshot 2025-04-26 at 4 52 33 PM](https://github.com/user-attachments/assets/aec13932-7d28-4a53-9a34-59d1a1f12d64) |


### CBC 3-6
This is the Child Behavior Checklist designed for children 1.5 - 5 years of age. This is an extremely comprehensive tests with many scales. We first start with the **7 syndrome scales** (narrowband scales) which are: Emotionally Reactive, Anxious/Depressed, Somatic Complaints, Withdrawn, Sleep Problems, Attention Problems, and Aggressive Behavior. Then we have **3 broadband scales** which are: Internalizing Problems, Externalizing Problems, and Total Problems (Uses Other Problems). Lastly there are the **5 DSM-Oriented scales** which are: Affective Problems, Anxiety Problems, Pervasive Developmental Problems, Attention Deficit/Hyperactive Problems, and Oppositional Defiant Problems. Each item asks about the frequency of problematic behaviors (0= Not True (as far as you know); 1 = Somewhat or Sometimes True; 2 = Very True or Often True), thus the items are **trichotomous**. 

From our graphs below, we see that across age scores for all scales tend to be similar. There are some scales where children who are 2 years old are scoring much lower than the rest. However, since this age sub-group is made up of 3 children, we have no reason to suspect this pattern would remain the same with a larger sample size. Thus, this justifies that the children for this task should not be grouped by age when creating a standardized score. Additionally, due to the small sample size and how it is unlikely to reach at least 200 children any time soon, z-scores will be used. 


| CBC 3-6 Scale Scores Across Age | CBC 3-6 Sample Size by Age |
|---------------------------------|----------------------------|
| ![Screenshot 2025-04-26 at 5 11 29 PM](https://github.com/user-attachments/assets/bb4e1ca3-e86d-4865-8196-58ba029aca3c) | ![Screenshot 2025-04-26 at 5 10 29 PM](https://github.com/user-attachments/assets/ff96d178-9ad8-49e6-bbd2-74f4202d08ac) |

### CBC 6-18
This is the Child Behavior Checklist designed for children 6-18 years old. This is an extremely comprehensive tests with many scales. We first start with **8 syndrome scales** which are: Anxious/Depressed, Withdrawn/Depressed, Somatic Complaints, Social Problems, Thought Problems, Attention Problems, Rule-Breaking Behavior, Aggressive Behavior, Other Problems. Then we have **3 broadband scales** which are: Internalizing Problems, Externalizing Problems, and Total Problems (Uses Other Problems). Each item asks about the frequency of problematic behaviors (0= Not True (as far as you know); 1 = Somewhat or Sometimes True; 2 = Very True or Often True), thus the items are **trichotomous**. 

From our graphs below, we see that across age scores for all scales tend to be similar. There are some scales in the (6-11) dataset where children who are 5 years old are scoring much lower than the rest. However, since this age sub-group is made up of 3 children, we have no reason to suspect this pattern would remain the same with a larger sample size. Scoring is very consistent across age in the (12-19) dataset, with maybe somatic complaints being an exception (18 years scored much lower than the rest). 

Overall there is no apparent reason to group children by age differently than how the authors of the CBC 6-18 are doing. Thus, this justifies that the children for this task should be grouped by age either as 6-11 or 12-19 when creating a standardized score. Since both datasets already have more than 200+ observations, we will use GRM. 


| CBC 6-18 Scale Scores (6-11) | CBC 6-18 Scale Scores (12-19) | CBC 6-18 Sample Size by Age |
|------------------------------|------------------------------|-----------------------------|
| ![Screenshot 2025-04-26 at 5 11 29 PM](https://github.com/user-attachments/assets/bb4e1ca3-e86d-4865-8196-58ba029aca3c) | ![Screenshot 2025-04-26 at 5 58 08 PM](https://github.com/user-attachments/assets/0fe98e90-12d1-41e5-8bc5-7aab97240353) | ![Screenshot 2025-04-26 at 5 58 41 PM](https://github.com/user-attachments/assets/47f606dd-b443-4a91-9a00-81430b41cbe0) |

## Receptive Vocabulary






