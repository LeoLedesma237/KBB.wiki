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

However, **there is a limit to how much data can be interpolated** and this is also based on what approach we use to score the data. If we get to use IRT models then we will drop scores from subjects whose theta values SE are equal to or larger than .30 (as ChatGPT recommends). For the z-score scoring approach, we will drop scores if they are missing more than 10% of the data. Lastly, this applies to unidimensional data- thus, behavioral assessments with multiple scales will all need to be checked individually for missing data!

## Additional Caveat to IRT Models
It is simply not enough to just run IRT models on data that meet the required sample size, we will also need to test whether or not the model produced good theta estimates and whether items within the dataset are reliable or capturing any meaningful data. Thus, all datasets that use IRT will need to be further evaluated in a different wiki page. 
 

## Assessments
Here is a comprehensive table describing the assessments and their scoring approaches.

| Assessment | Measure | Age Range |Age Grouping | Scoring Technique | Missing Data | Scale & Item Num |
|------------|---------|-----------|-------------|-------------------|--------------|------------------|
| Physical data  | Eyesight | 3-18 | No Grouping | Standardized Thresholds | Will Not Report if Missing | Does not Apply |
| Physical data | Hearing | 3-18 | No Grouping | Standardized Thresholds | Will Not Report if Missing | Does not Apply |
| PSC | Mental Health | 3-18 | No Age Grouping | GRM if n >= 200 else z-scores | IRT handles or mean interpolation | 4 scales; 40 items; trichotomous items |
| CBC 3-6 | Mental Health | 1.5-6 | No Age Grouping | GRM if n >= 200 else z-scores  | IRT handles or mean interpolation | 7 syndrome scales; 3 broadband scales; 5 DSM-Orientated scales; 100 items; trichotomous items |
| CBC 6-18 | Mental Health | 6-18 | 6-11; 12-18 | GRM is n >= 200 else z-scores | IRT handles or mean interpolation | 8 syndrome scales; 3 broadband scales; 113 items; trichotomous items |
| Receptive Vocabulary | Receptive Vocabulary | 3-18 | 2-4; 5-6; 7-8; 9-14; 15-19 | 2PL if n>= 150 else z-scores | IRT handles or mean interpolation | One composite score; 30 items |
| Pattern Reasoning | Fluid Reasoning | 5-18 | 4-6; 7-9; 9-11; 12-14; 15-18 |  GRM & 2PL if n>= 200 else z-scores | IRT handles or mean interpolation | One composite score; 36 items |
| Triangles | Spatial Reasoning | 3-18 | 2-4; 5-6; 7-8; 9-13; 14-19; | 2PL if n>= 150 (children 2-6) or GRM & 2PL if n>= 200 (children 7-18) else z-scores | IRT handles or mean interpolation | One composite score; 27 items; scored differently depending on age |
| Letter and Digit Span | Working Memory | 3-18 | 2-4; 5-6; 7-8; 9-12; 13-19 | 2PL if n>= 150 else z-scores | IRT handles or mean interpolation | One composite score; 64 items |

## Age Grouping Justification


The following information was obtained from the `Age_Group_Justification_(Parent_Report).RMD` available in the KBB GitHub. These are essentially preliminary scores calculated by taking the sum of correct scores or the sum of responses across items for their corresponding unidimensional scale. Thus, these scores will be subject to change when recalculated again for the parent report. 

Additionally, the sample size showcased below corresponds to fully completed assessments. This was ensured by removing all rows (observations) where there was a missing value for the total sum score. The datasets below were calculated on May 10th 2025- since data collection is on going, the sample size produced on a later date will be larger than what is shown below. 

### Eyesight
Every child's eyesight is assessed using the same thresholds which represent level of impairment. Thus, we will follow the guidelines already available to score seeing ability for the Snellen test.

### Hearing
Every child's hearing is assessed using the same thresholds which represent level of impairment. Thus, we will follow the guidelines already available to score hearing ability for the audiometer test.

### PSC
This assessment is identical to the PSC-35 items except we introduced 5 additional items at the end of the questionnaire. The first 35 items load onto the scales **Internalizing Problems**, **Externalizing Problems**, and **Attention Problems**. The fourth scale is currently unknown. Each item asks about a negative behavior or thought and its frequency is the response (0= Never; 1 = Sometimes; 2 = Often), thus the items are **trichotomous**. **No age group** will be required for this assessment since the original 35 item one was designed for ages between 4-16. However, the interpretations of the scores do change by age, with a score >= 24 in children 4-5 indicating problems and a score >=26 in children 5-16 indicating problems (we may or may not use this in our parent report). 

From our graphs below, there are several children at and above this 24 score threshold. However, we introduced 5 more items, which is biasing our scores by making them larger than what would be expected for the PSC-35. Additionally, children on average across age have a similar mean score of ~15. We also see a good number of children with scores much higher than this for all ages. Thus, when creating a standardized score for each child, we will not do it based on age groups.

| PSC Scores Across Age | PSC Sample Size by Age |
|-----------------------|------------------------|
|  ![Screenshot 2025-05-10 at 6 36 45 PM](https://github.com/user-attachments/assets/c268d642-1379-4442-acc8-2ab3e63d57f2) | !![Screenshot 2025-05-10 at 6 37 10 PM](https://github.com/user-attachments/assets/a1da4663-fe30-4613-8f5b-a21638ed529f) |



### CBC 3-6
This is the Child Behavior Checklist designed for children 1.5 - 5 years of age. This is an extremely comprehensive tests with many scales. We first start with the **7 syndrome scales** (narrowband scales) which are: Emotionally Reactive, Anxious/Depressed, Somatic Complaints, Withdrawn, Sleep Problems, Attention Problems, and Aggressive Behavior. Then we have **3 broadband scales** which are: Internalizing Problems, Externalizing Problems, and Total Problems (Uses Other Problems). Lastly there are the **5 DSM-Oriented scales** which are: Affective Problems, Anxiety Problems, Pervasive Developmental Problems, Attention Deficit/Hyperactive Problems, and Oppositional Defiant Problems. Each item asks about the frequency of problematic behaviors (0= Not True (as far as you know); 1 = Somewhat or Sometimes True; 2 = Very True or Often True), thus the items are **trichotomous**. 

From our graphs below, we see that across age scores for all scales tend to be similar. There are some scales where children who are 2 years old are scoring much lower than the rest. However, since this age sub-group is made up of 3 children, we have no reason to suspect this pattern would remain the same with a larger sample size. Thus, this justifies that the children for this task should not be grouped by age when creating a standardized score. Additionally, due to the small sample size and how it is unlikely to reach at least 200 children any time soon, z-scores will be used. 


| CBC 3-6 Scale Scores Across Age | CBC 3-6 Sample Size by Age |
|---------------------------------|----------------------------|
| ![Screenshot 2025-05-10 at 6 38 15 PM](https://github.com/user-attachments/assets/b85f1410-9e17-44b6-96b5-544f3c69ab77) | ![Screenshot 2025-05-10 at 6 38 37 PM](https://github.com/user-attachments/assets/5e60f9a4-ffd2-42a1-aa6b-ebd01965d1ae) |



### CBC 6-18
This is the Child Behavior Checklist designed for children 6-18 years old. This is an extremely comprehensive tests with many scales. We first start with **8 syndrome scales** which are: Anxious/Depressed, Withdrawn/Depressed, Somatic Complaints, Social Problems, Thought Problems, Attention Problems, Rule-Breaking Behavior, Aggressive Behavior, Other Problems. Then we have **3 broadband scales** which are: Internalizing Problems, Externalizing Problems, and Total Problems (Uses Other Problems). Each item asks about the frequency of problematic behaviors (0= Not True (as far as you know); 1 = Somewhat or Sometimes True; 2 = Very True or Often True), thus the items are **trichotomous**. 

From our graphs below, we see that across age scores for all scales tend to be similar. There are some scales in the (6-11) dataset where children who are 5 years old are scoring much lower than the rest. However, since this age sub-group is made up of 3 children, we have no reason to suspect this pattern would remain the same with a larger sample size. Scoring is very consistent across age in the (12-19) dataset, with maybe somatic complaints being an exception (18 years scored much lower than the rest). 

Overall there is no apparent reason to group children by age differently than how the authors of the CBC 6-18 are doing. Thus, this justifies that the children for this task should be grouped by age either as 6-11 or 12-19 when creating a standardized score. Since both datasets already have more than 200+ observations, we will use GRM. 


| CBC 6-18 Scale Scores (6-11) | CBC 6-18 Scale Scores (12-19) | CBC 6-18 Sample Size by Age |
|------------------------------|------------------------------|-----------------------------|
| ![Screenshot 2025-05-10 at 6 39 33 PM](https://github.com/user-attachments/assets/2fbba208-65cc-4d6d-8186-c09c4fd687c9) | ![Screenshot 2025-05-10 at 6 39 48 PM](https://github.com/user-attachments/assets/1b2fc76e-4157-47c6-96e9-8a0e7216fe9a) | ![Screenshot 2025-05-10 at 6 40 14 PM](https://github.com/user-attachments/assets/d16b6d5d-6717-4dac-b646-e89af72d73f6) |


## Receptive Vocabulary
This is a measure of receptive vocabulary and it is given to all ages within the study. All items correspond to receptive vocabulary, making it a unidimensional dataset. The initial questions have four possible responses- however we have converted these responses into 0 and 1's, which indicate incorrect and correct responses to run the 2PL model. 

In this dataset, we see that there is a clear effect of Age on Receptive Vocabulary performance that diminishes around age 10. However, the effect only diminishes because there looks to be a **ceiling effect**. Thus, there are clear limitations to how well this task captures receptive vocabulary performance after this age, and these performance scores may not be reliable with the exception of better capturing poor performers. 

Additionally, the age effect is very steep between 2-9 years, with the mean increasing from ~13 to ~26 correct, nearly double! Because of this, narrow age ranges were used to mitigate this effect. The age groupings were done mostly by identifying spikes in mean performance between two age groups. For example, we can see this between 6 & 7 and 8 & 9. Thus, 6 year olds were not compared to 7 year olds because of the visually drastic improvement in performance between them, same with 8 and 9 year olds. 

| Receptive Vocabulary Scores Across Age | Receptive Vocabulary Sample Size by Age |
|----------------------------------------|-----------------------------------------|
| ![Screenshot 2025-05-10 at 6 56 08 PM](https://github.com/user-attachments/assets/aeb3521c-7172-4eec-bef8-354f188a1727) | <img width="376" alt="Screenshot 2025-05-12 at 9 24 15 PM" src="https://github.com/user-attachments/assets/5f0fdc13-1c41-4e48-b5e8-d705e6eb3172" /> |

## Pattern Reasoning
Here we have the scores for Pattern Reasoning. Items 1-9 have dichotomous responses, meaning the item can either be incorrect (0) or correct. The remaining items (11-36) have the possibility to earn an additional bonus point if the response was done under a specific amount of time. Thus for this dataset, some of the items will be scored using 2PL and the remaining with GRM. Additionally the bonus point system applies to all ages, thus every child was scored the same way. 

The distribution of scores for this data is very interesting. When looking at the mean performance across age, we see that performance looks similar 4-8 years old, followed by a slight increase in performance between 9-12, some more drastic increases between 13, 14 & 15 and then performance levels off up to 18. When looking at the variability in performance, we see that children 4-11 have less variability in performance compared to the older kids. 

Due to the narrow age ranges and small sample sizes within them- there are so far not enough children to use an IRT techniques. 


| Pattern Reasoning Scores Across Age | Pattern Reasoning Sample Size by Age |
|-------------------------------------|--------------------------------------|
| <img width="629" alt="Screenshot 2025-05-12 at 10 55 59 PM" src="https://github.com/user-attachments/assets/903f2133-d177-4815-9d26-5de6020f563a" /> |  <img width="458" alt="Screenshot 2025-05-12 at 11 10 50 PM" src="https://github.com/user-attachments/assets/b2252c32-21b1-4715-b765-e0d5dbbafa85" /> |


## Triangles
Triangles was very tricky to score and the scoring changes drastically if the child is 7 years or older. For children younger than 7, there is no influence of time in their scores. Thus, if they get an item correct they will always receive a score of 1 and if they get an item incorrect then they will receive a score of 0 (this was manually checked to be true). For children older than 7, code was written to score items 11-16, 17-22, and 23-27 differently from the younger kids and differently from each other. All of these items have a **max time threshold** that if exceeded will automatically get that item a score of 0. For items 17-22, there is an opportunity to win a bonus point if responded to correctly and under a specific time threshold. For items 23-27, there is an opportunity to win up to two bonus points if responded to correctly and under specific time thresholds. 


Because of this, there cannot be age groups where 6 year olds or younger are grouped with anyone older and vice versa. This also means that different IRT models will be used depending on the age groups, with the younger children data only being score with 2PL (if they meet the required sample size) since all of their scores are 0's and 1's. For the older kids, items could have the scores 0, 1, 2 & 3, thus GRM will be used in combination with 2PL for the items that are strictly 0's and 1's (items 1-16). 

Below is a visualization of mean performance for each age group. It looks like the younger groups will go through z-score performance but most of the older children have enough data to use IRT techniques. The age groups chosen were done so based on how similar mean performance was within these groups. Additionally, we can see some mean performance spikes between the ages 8 & 9 and 13 and 14, thus these were used as boundaries. 

| Triangles Scores Across Age | Triangles Sample Size by Age |
|-----------------------------|------------------------------|
| <img width="663" alt="Screenshot 2025-05-12 at 8 59 07 PM" src="https://github.com/user-attachments/assets/4f8abfbb-7686-44ce-97f0-664a65e149fb" /> |  <img width="466" alt="Screenshot 2025-05-12 at 9 32 48 PM" src="https://github.com/user-attachments/assets/2fe504b5-09cd-49ec-aa2a-0153e0615946" /> |

## Letter and Digit Span
This task is a measure of **short term and working memory**. The scores below represent the sum of items performed correctly for forward and backward questions- thus the performance represents both short term and working memory. Items are scored as 0's if performed incorrectly and 1's if scored correctly. Thus, for this data if the sample size is met we will use 2PL for scoring. 

We can see in the graph below a clear effect of Age, where as children get older performance on the task improves. There are also some clear spikes were performance improves pretty quickly, for example between age 6 & 7, 8 & 9, and a slight one from 12 to 13, thus we will use those spikes to justify creating boundaries for age grouping. 

| Letter and Digit Scores Across Age | Letter and Digit Sample Size by Age |
|------------------------------------|-------------------------------------|
| <img width="610" alt="Screenshot 2025-05-12 at 9 12 40 PM" src="https://github.com/user-attachments/assets/489b7a93-a50b-4efe-a0e1-92720c87a185" /> |  <img width="376" alt="Screenshot 2025-05-12 at 9 19 31 PM" src="https://github.com/user-attachments/assets/eca7228b-f1e2-4194-9df8-6e75e07028b0" /> |

