# Overview
To outline parental/guardian responses for school related items in the Home Environment Questionnaire by Proband (DD child) and their matched control (Sibling, Half-Sibling, Cousin). There are not many Half-Siblings and Cousins in our sample, so it would be better to just compare differences between Proband and Sibling.  

## Items
For the questions we decided to look at these following (11 Questions):
- **Q11**: How old was the child when he/she started school?
- **Q12**: How many years did the child attend school in total? (How many years was the child enrolled in the classroom)
- **Q13**: What is the highest grade the child has completed? (Enter grade number)
- **Q14**: Is the child currently attending school?
- **Q15**: Has the child ever been enrolled in school?
- **Q16**: What is the longest period of school the child has ever missed for being sick?
- **Q17**: What is the longest period of school the child has ever missed because he/she was needed for responsibilities around the home (e.g. working in the fields)?
- **Q18**: How many minutes per day does the child spend doing schoolwork in the home? (enter the number of minutes, or N/A if the caregiver does not know)
- **Q19**: Has the child had any problems in school?
- **Q20**: Has the child ever skipped a grade?
- **Q21**: Has the child ever repeated a grade?

## Results (Continuous Variables):
We will start with the questions that require a continuous response. Here we will show the means, standard deviations, min and max for the responses for each of the four groups. 

| Q11,  Q12,  Q13 & Q18 |
|-----------------------|
| <img width="1200" alt="Screenshot 2025-07-02 at 5 31 50 PM" src="https://github.com/user-attachments/assets/9d143975-7135-4353-9af4-f32384f8eeeb" /> |


Additionally we have the distribution of these scores for these items. Interestingly, a lot of responses were 0, which may mean the child did not go to school or it might be used as testers as a 'Not Applicable' (maybe they are too young). These 0's were removed when calculating the means above to give a more accurate representation of the data (not done for the time spent studying question).

| Q11,  Q12,  Q13 & Q18 Response Distribution |
|---------------------------------------------|
| <img width="954" alt="Screenshot 2025-07-02 at 5 35 33 PM" src="https://github.com/user-attachments/assets/67ad4ac4-1922-41d8-bce5-22dfa03719f2" />|


## Results (Categorical Variables):
Below are results for categorical questions asked to the parent/caregiver of the child. For the most part the results seem to follow what we would expect. 

**Probands** are:
- Slightly more likely to be currently attending school/be enrolled in school than siblings
- Much more likely to miss school due to being sick
- Equally likely to miss school due to work required at the home
- Much more likely to have problems at school (these are related to learning difficulties or school item expenses)
- Equally likely to skip a grade as siblings
- Much more likely to repeat a grade

| Q14, Q15, Q16, Q17  | Q19, Q20, Q21|
|---------------------|--------------|
| <img width="650" alt="Screenshot 2025-07-01 at 10 19 04 PM" src="https://github.com/user-attachments/assets/c8de9f67-f6be-41d2-99d8-49a3d004bf38" /> |  <img width="517" alt="Screenshot 2025-07-02 at 5 44 17 PM" src="https://github.com/user-attachments/assets/b526c6cc-402f-4bad-bdc2-51e7919919c4" /> |

## Further follow up (Qualifying by Age and Sex)
To identify how sex or age could influence the findings from above, we can plot the proportions of an event (ex: school attendance or problems at school) for the following four groups across age (3-18 years old):
1. Proband Males 
2. Proband Females
3. Sibling Males
4. Sibling Females

Additionally, we will be running logistic regressions to look for main effects of Relatedness (aka is there a significant difference between Probands and Siblings), while controlling for age and sex. We will also include interaction effects if appropriate. To do this, we will generate the following four logistic regression models and compare them to each other using the `anova()` function, with a Chi-squared test. The best fitting model will be the one that gets interpreted as the **final model**. 
- Mod1: y ~ Relatedness + Sex + Age
- Mod2: y ~ Relatedness + Sex + Age + Relatedness:Age
- Mod3: y ~ Relatedness + Sex + Age + Relatedness:Age + Relatedness:Sex
- Mod4: y ~ Relatedness + Sex + Age + Relatedness:Sex + Relatedness:Age + Sex:Age + Relatedness:Sex:Age

Below we will plot descriptives of the data by creating groups with level combinations of Age (3-18), Sex (M,F), and Relatedness (Proband, Sibling), and calculate the proportion of the event being true for these groups. This will be followed by the results of the final model. Lastly, the `plot_model()` plot will be showed to look at the predicted probabilities of the event being true across age for both probands and their siblings. 

**Interpretation of the models:** The following models are all logistic regressions- thus all of the estimates are presented as log odds, which can then be exponentiated (along with their confident intervals), to produce odd ratios (OR). Since each final model will have the variables Relatedness, Sex, and Age (**not centered**), the interpretation of the intercept will represent the log-odds of the event occurring (ex: school attendance), for a child who is a sibling (not DD), who is a female, and who is 3 years old. However the main effects will apply to children across all ages. This is very important because if a significant age and relatedness interaction is present, then the **interpretation of the proband effect only applies to children who are 3 years old** and will vary at older ages. Thus, this is where the `plot_model()` graph and its standard errors will become very important for data interpretation. 

**Important note:** The output of these models are essentially better (more accurate) than the descriptives reported above. For example, if there is a **significant main effect of age and no age x relatedness interaction**, and if there is a bias in our sample where the proband group is made up of more older children than the sibling group- then when we control for the effect of age, the previously reported effects for a proband could change. This is what occurred to the effects of probands on **problems at school**- it is no longer significant since it was mostly being explained by age. 

Here are the descriptives of the number of children at different ages for probands and siblings. 

| Number of Proband and Sibling Children Across Age |
|---------------------------------------------------|
| <img width="718" height="88" alt="Screenshot 2025-07-20 at 9 28 52 PM" src="https://github.com/user-attachments/assets/0c15c34e-f349-4d9b-b563-fd8073675b03" />|

*We have two children that are the ages of 2 and three children that are the ages of 19- their data were dropped for the analyses below*

### Attending School

| Attending School Plot (Proportions) | Final Model Output |
|-------------------------------------|--------------------|
|  <img width="650" height="449" alt="Screenshot 2025-07-19 at 7 52 34 AM" src="https://github.com/user-attachments/assets/f05ba380-27ca-424f-97b0-95fadbb47c66" /> | <img width="601" height="540" alt="Screenshot 2025-07-20 at 9 01 59 PM" src="https://github.com/user-attachments/assets/6f58bb52-5a19-4862-b0a8-c6f7ec8a759f" />| 


There are main effects of Relatedness and Age in the model, but they are qualified by their interaction. Thus, these main effects only apply to children that are 3 years old but most likely not to older children. There is no main effect of sex.



| Predicted Probabilities Plot|
|-----------------------------|
| <img width="553" height="370" alt="Screenshot 2025-07-20 at 9 11 09 PM" src="https://github.com/user-attachments/assets/f4f77c4d-78c6-4053-b37e-f7c39a6ffa09" />|

Here we see that younger children who are probands are more likely to be attending school than their siblings, however, when looking at older children, we see that this relationship reverses. 


### Ever Enrolled in School

| Ever Enrolled in School Plot (Proportions) | Final Model Output |
|--------------------------------------------|--------------------|  
| <img width="842" height="447" alt="Screenshot 2025-07-19 at 7 56 22 AM" src="https://github.com/user-attachments/assets/8f88715b-02b2-4cdc-a095-954d64f46895" /> | <img width="610" height="540" alt="Screenshot 2025-07-20 at 8 28 42 PM" src="https://github.com/user-attachments/assets/02282188-a273-4951-b774-b25c57ed346e" /> |


There are main effects of Relatedness and Age in the model, but they are qualified by their interaction. Thus, these main effects only apply to children that are 3 years old but most likely not to older children. There is no main effect of sex.


| Predicted Probabilities Plot|
|-----------------------------|
| <img width="549" height="358" alt="Screenshot 2025-07-20 at 8 22 47 PM" src="https://github.com/user-attachments/assets/ee4a86db-6c71-4910-808d-b580b498e1ab" /> |


Here we see that younger children who are probands are more likely to be ever enrolled in school than their siblings, however, when looking at older children, we see that this relationship reverses. 


### Problems at School 

| Problems at School Plot (Proportions) | Final Model Output | 
|---------------------------------------|--------------------|  
| <img width="842" height="447" alt="Screenshot 2025-07-19 at 7 57 35 AM" src="https://github.com/user-attachments/assets/85299c76-7194-47d7-81f1-9277ccef711b" /> |  <img width="579" height="510" alt="Screenshot 2025-07-20 at 8 29 26 PM" src="https://github.com/user-attachments/assets/0c4779dd-4046-4521-b1e9-3505b16763dc" /> |

There is a main effect of age and no main effects of relateness or sex. We see that as age increases, there is a higher probability of the child having problems at school. 

| Predicted Probabilities Plot|
|-----------------------------|
| <img width="549" height="337" alt="Screenshot 2025-07-20 at 8 26 37 PM" src="https://github.com/user-attachments/assets/00e73f3f-c0f3-4f38-abac-abfa009f8842" /> |

Here we see that older children, irrespective of being proband or not, are more likely to have problems at school than younger children. 

### Skipped a Grade

| Skipped Grade Plot (Proportions) | Final Model Output | 
|----------------------------------|--------------------|  
| <img width="842" height="447" alt="Screenshot 2025-07-19 at 7 59 02 AM" src="https://github.com/user-attachments/assets/2f76c9e6-252e-4bec-857c-56ee49da8764" /> |  <img width="588" height="510" alt="Screenshot 2025-07-20 at 8 30 03 PM" src="https://github.com/user-attachments/assets/841c31d5-2d72-4d9e-b951-ba29b6e50633" /> |

There are no main effects of relatedness, sex, or age on repeating a grade. However, it is unlikely overall for a child to skip a grade based on the estimate of the intercept. 


| Predicted Probabilities Plot|
|-----------------------------|
| <img width="538" height="332" alt="Screenshot 2025-07-20 at 8 27 09 PM" src="https://github.com/user-attachments/assets/a9db0119-22f3-4779-8282-8dcd4d25dbf7" />  |
 
This graph is not very meaningful since there are no significant main effect, but we can kinda see that the probability of skipping a grade seems to be higher when children are older than younger, which makes sense. 

### Repeated a Grade

| Repeated a Grade Plot (Proportions) | Final Model Output |
|-------------------------------------|--------------------|
| <img width="861" height="447" alt="Screenshot 2025-07-19 at 8 05 16 AM" src="https://github.com/user-attachments/assets/c1ddf4f2-42c8-4730-97e3-5a43e7e070aa" /> | <img width="601" height="510" alt="Screenshot 2025-07-20 at 8 30 29 PM" src="https://github.com/user-attachments/assets/699fc33f-3198-4c9b-aec9-98fc55fb58bf" /> |

There is a main effect of relatedness and age. There is no main effect of sex nor did including an age by relatedness interaction include model fit. Thus, the estimates here should apply to children of all ages. The main effect of relatedness shows that probands are more likely to repeat a grade than their siblings (OR = 1.44 = odds are 44% more likely). Additionally, older children are also more likely to repeat a grade than younger children (OR = 1.31 = odds are 33% more likely for each increase in age by 1 year). 

| Predicted Probabilities Plot|
|-----------------------------|
| <img width="536" height="339" alt="Screenshot 2025-07-20 at 8 27 58 PM" src="https://github.com/user-attachments/assets/158ba1c9-d7e6-4e19-b0df-2a6eb3094220" /> |

Here we see that probands tend to be more likely to repeat a grade compared to siblings across all ages. Interestingly, older children are more than 50% likely to repeat a grade, showing that this is common. 
