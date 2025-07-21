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

Additionally, we will be running logistic regressions to look for main effects of Proband status (Relatedness), while controlling for age and sex. We will also include interaction effects if appropriate. To do this we will generate the following four logistic regression models and compare them to each other using the `anova()` function using a Chi-squared test. The best fitting model will be the one that gets interpreted as the **final model**. 
- Mod1: y ~ Relatedness + Sex + Age
- Mod2: y ~ Relatedness + Sex + Age + Relatedness:Age
- Mod3: y ~ Relatedness + Sex + Age + Relatedness:Age + Relatedness:Sex
- Mod4: y ~ Relatedness + Sex + Age + Relatedness:Sex + Relatedness:Age + Sex:Age + Relatedness:Sex:Age

Below we will plot descriptives of the data by creating groups with level combinations of Age (3-18), Sex (M,F), and Relatedness (Proband, Sibling), and calculating the proportion of the event being true for these groups. This will be followed by the results of the final model. Lastly, the `plot_model()` function plot will be showed to look at the predicted probabilities of the event being true across age for both probands and their siblings. 

**Age was not centered**. There is not really a reason to center it, all this would do is change the estimates to represent differences when age is at the average instead of at 3 years old. The predicted probability graphs express the exact same information except across all levels of Age instead of one like the intercept does. The SE from the graphs should inform us at what ages we see differences between proband and sibling (if the interaction is significant). 

### Attending School


| Attending School Plot (Proportions) | Predicted Probabilities Plot |
|-------------------------------------|--------------------|
|  <img width="650" height="449" alt="Screenshot 2025-07-19 at 7 52 34 AM" src="https://github.com/user-attachments/assets/f05ba380-27ca-424f-97b0-95fadbb47c66" /> | <img width="592" height="540" alt="Screenshot 2025-07-20 at 7 44 15 PM" src="https://github.com/user-attachments/assets/669ef45c-8cf0-4ff7-a5c2-03cdf6599f42" /> | 

| Final Model Output |
|--------------------|
| 

<img width="538" height="348" alt="Screenshot 2025-07-20 at 7 45 32 PM" src="https://github.com/user-attachments/assets/2c62c09f-ab41-4d82-b006-9f74f3a0125a" />


| Ever Enrolled in School Plot (Proportions) | Final Model Output | Predicted Probabilities Plot |
|--------------------------------------------|-----------------------------------------|  
| <img width="842" height="447" alt="Screenshot 2025-07-19 at 7 56 22 AM" src="https://github.com/user-attachments/assets/8f88715b-02b2-4cdc-a095-954d64f46895" /> |  |     |


| Problems at School Plot (Proportions) | Final Model Output | Predicted Probabilities Plot |
|---------------------------------------|------------------------------------|  
| <img width="842" height="447" alt="Screenshot 2025-07-19 at 7 57 35 AM" src="https://github.com/user-attachments/assets/85299c76-7194-47d7-81f1-9277ccef711b" /> |  |     |

| Skipped Grade Plot (Proportions) | Final Model Output | Predicted Probabilities Plot |
|----------------------------------|-------------------------------|  
| <img width="842" height="447" alt="Screenshot 2025-07-19 at 7 59 02 AM" src="https://github.com/user-attachments/assets/2f76c9e6-252e-4bec-857c-56ee49da8764" /> |  |     |


| Repeated a Grade Plot (Proportions) | Final Model Output | Predicted Probabilities Plot |
|-------------------------------------|----------------------------------|
| <img width="861" height="447" alt="Screenshot 2025-07-19 at 8 05 16 AM" src="https://github.com/user-attachments/assets/c1ddf4f2-42c8-4730-97e3-5a43e7e070aa" /> |  |     |

