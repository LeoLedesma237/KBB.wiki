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

Additionally, we will be running logistic regressions to look for main effects of Relatedness (aka is there a significant difference between Probands and Siblings), while controlling for age and sex. We will also include interaction effects if appropriate. To do this, we will generate the following four logistic regression models and compare them to each other using the `anova()` function, with a chi-squared test. The best fitting model will be the one that gets interpreted as the **final model** (Age is centered). 
- Mod1: y ~ Relatedness + Sex + Age_c
- Mod2: y ~ Relatedness + Sex + Age_c + Relatedness:Age_c
- Mod3: y ~ Relatedness + Sex + Age_c + Relatedness:Age_c + Relatedness:Sex
- Mod4: y ~ Relatedness + Sex + Age_c + Relatedness:Age_c + Relatedness:Sex + Age_c:Sex + Relatedness:Age_c:Sex

Below we will plot the proportions of an event being true for the four groups mentioned above across the levels of age (3-18). These proportions will have a line going through them that represents linear or nonlinear relationships between age and the probability of the event occurring. The plots will be faceted to show females on the left side and males on the right. Siblings will be represented as full lines while probands will have dashed lines. This will be followed by the estimates of the final model as logits as well as their odd ratio and 95% confidence intervals (95% CI) counterpart. Lastly, the `plot_model()` figures will produce the predicted probabilities of the event occurring with age for both probands and their siblings. 

**Interpretation of the models:** The following models are all logistic regressions- thus all of the estimates are log odds (logits), which can then be exponentiated (along with their 95% CI), to produce odd ratios (OR). Since each final model will have the variables Relatedness (sibling, proband), Sex (male, female), and Age (centered), the interpretation of the intercept will represent the log odds of the event occurring (ex: school attendance), for a child who is a sibling (not DD), who is a female, and at the mean age of the sample (11 years old). However, significant main effects will apply to children across all ages as long as there are no significant interaction effects. If there are significant interactions, like one with age, then the estimated logits may only apply to children at the mean of age in the sample. 

**Quadratic Terms:** The plots below indicate that there is likely a quadratic relationship between age and school attendance. This is also present between age and ever enrolled in school. Thus, additional models will be specified to include a quadratic term for age and then compare it to the best fitting model from above to see if can produce a better fit. Here are examples of what these models would be:

- Mod1a: y ~ Relatedness + Sex + Age_c + I(Age_c^2)
- Mod2a: y ~ Relatedness + Sex + Age_c + I(Age_c^2) + Relatedness:Age_c + Relatedness:I(Age_c^2)

**Important note:** The output of these models are essentially better (more accurate) than the descriptives reported above. For example, if there is a significant main effect of age and no age x relatedness interaction, and if there is a bias in our sample where the proband group is made up of more older children than the sibling group- then when we control for the effect of age, the previously reported effects for a proband could change. This is what occurred to the effects of probands on 'problems at school' - it is no longer significant since it was mostly being explained by age. 

Here are the descriptives of the number of children at different ages for probands and siblings. 

| Number of Proband and Sibling Children Across Age |
|---------------------------------------------------|
| <img width="718" height="88" alt="Screenshot 2025-07-20 at 9 28 52 PM" src="https://github.com/user-attachments/assets/0c15c34e-f349-4d9b-b563-fd8073675b03" />|

*We have two children that are the ages of 2 and three children that are the ages of 19- their data were dropped for the analyses below*

### Attending School

| Attending School Plot (Proportions) | Final Model Output |
|-------------------------------------|--------------------|
|  <img width="650" height="449" alt="Screenshot 2025-07-19 at 7 52 34 AM" src="https://github.com/user-attachments/assets/f05ba380-27ca-424f-97b0-95fadbb47c66" /> | <img width="737" height="550" alt="Screenshot 2025-07-29 at 12 27 38 AM" src="https://github.com/user-attachments/assets/201f359d-d020-477c-bd3c-44c7d4bffa69" />| 

There are main effects of Relatedness and Age (linear and quadratic) in the model, no main effect of Sex and no significant interaction effects. Thus, after controlling for the effects of the covariates, the **odds of probands attending school is 40% less likely than their siblings**. 

| Predicted Probabilities Plot|
|-----------------------------|
| <img width="624" height="450" alt="Screenshot 2025-07-29 at 12 30 39 AM" src="https://github.com/user-attachments/assets/75eff580-4291-4533-acf1-621053210c83" /> |

Here we see that for most of the age ranges there is a lower probability that probands will attend school, this seems to occur around the age of 10 and continuous until the age of 18. 

### Ever Enrolled in School

| Ever Enrolled in School Plot (Proportions) | Final Model Output |
|--------------------------------------------|--------------------|  
| <img width="842" height="447" alt="Screenshot 2025-07-19 at 7 56 22 AM" src="https://github.com/user-attachments/assets/8f88715b-02b2-4cdc-a095-954d64f46895" /> | <img width="763" height="657" alt="Screenshot 2025-07-29 at 12 37 20 AM" src="https://github.com/user-attachments/assets/5a3f6a2f-0114-4cb0-b999-32e447f7ea56" /> |

There are main effects of Age (linear and quadratic) in the model, **no main effects of Relatedness** or Sex and no significant interaction effects. Thus, after controlling for the effects of the covariates, the odds of ever enrolling in school between siblings and probands is the same. 


| Predicted Probabilities Plot|
|-----------------------------|
| <img width="653" height="457" alt="Screenshot 2025-07-29 at 12 40 22 AM" src="https://github.com/user-attachments/assets/6319705d-ea72-4547-a68a-e902809f7e9f" />|

There are no differences between probands and siblings present in the predicted probabilities, but it does seem like it is less for probands for when they are older. 


| Contingency Table |
|-------------------|
| <img width="1095" height="125" alt="Screenshot 2025-07-29 at 12 59 01 AM" src="https://github.com/user-attachments/assets/cbc67209-5f62-4699-a2c4-e22a0a9937e7" /> |

### Problems at School 

| Problems at School Plot (Proportions) | Final Model Output | 
|---------------------------------------|--------------------|  
| <img width="842" height="447" alt="Screenshot 2025-07-19 at 7 57 35 AM" src="https://github.com/user-attachments/assets/85299c76-7194-47d7-81f1-9277ccef711b" /> |  <img width="579" height="510" alt="Screenshot 2025-07-20 at 8 29 26 PM" src="https://github.com/user-attachments/assets/0c4779dd-4046-4521-b1e9-3505b16763dc" /> |

There is a main effect of Age and **no main effects of Relateness** or Sex. We see that as age increases, there is a higher probability of the child having problems at school. 

| Predicted Probabilities Plot|
|-----------------------------|
| <img width="643" height="442" alt="Screenshot 2025-07-29 at 12 42 46 AM" src="https://github.com/user-attachments/assets/971cf67c-743b-4d3c-ad2a-b79d5bb49ae8" /> |

Here we see that older children, irrespective of being proband or not, are more likely to have problems at school than younger children. 

### Skipped a Grade

| Skipped Grade Plot (Proportions) | Final Model Output | 
|----------------------------------|--------------------|  
| <img width="842" height="447" alt="Screenshot 2025-07-19 at 7 59 02 AM" src="https://github.com/user-attachments/assets/2f76c9e6-252e-4bec-857c-56ee49da8764" /> |  <img width="588" height="510" alt="Screenshot 2025-07-20 at 8 30 03 PM" src="https://github.com/user-attachments/assets/841c31d5-2d72-4d9e-b951-ba29b6e50633" /> |

There are **no main effects of relatedness**, sex, or age on repeating a grade. However, it is unlikely overall for a child to skip a grade based on the estimate of the intercept. 


| Predicted Probabilities Plot|
|-----------------------------|
| <img width="642" height="437" alt="Screenshot 2025-07-29 at 12 45 19 AM" src="https://github.com/user-attachments/assets/2b7f7527-5b15-4517-a990-de3421ec6b45" /> |
 

This graph is not very meaningful since there are no significant main effects, but we can kinda see that the probability of skipping a grade seems to be higher when children are older than younger, which makes sense. 

| Contingency Table |
|-------------------|
| <img width="1095" height="125" alt="Screenshot 2025-07-29 at 12 59 39 AM" src="https://github.com/user-attachments/assets/342c4ed1-1697-4d59-9733-45a6cf670f6b" /> |


### Repeated a Grade

| Repeated a Grade Plot (Proportions) | Final Model Output |
|-------------------------------------|--------------------|
| <img width="861" height="447" alt="Screenshot 2025-07-19 at 8 05 16 AM" src="https://github.com/user-attachments/assets/c1ddf4f2-42c8-4730-97e3-5a43e7e070aa" /> | <img width="601" height="510" alt="Screenshot 2025-07-20 at 8 30 29 PM" src="https://github.com/user-attachments/assets/699fc33f-3198-4c9b-aec9-98fc55fb58bf" /> |

There is are main effects of Relatedness and Age and no main effects of Sex. Interaction terms were not included into the model. After controlling for the covariates, **the odds of a proband repeating a grade is 44% higher than their sibling.**

| Predicted Probabilities Plot|
|-----------------------------|
| <img width="675" height="472" alt="Screenshot 2025-07-29 at 12 53 29 AM" src="https://github.com/user-attachments/assets/d31fe31c-04a5-4866-8891-76fe393b2487" /> |

Here we see that probands tend to be more likely to repeat a grade compared to siblings across all ages. Interestingly, older children are more than 50% likely to repeat a grade, showing that this is common. 
