# Overview
Here we will be examining the factor structure of the CBCL for 1.5-6 year olds and the CBCL for the 6-18 year olds. For our purposes, this will include children within the 3-18 years of age range. The goal is to identify whether the factor structure is uphold, which will then inform how multidimensional item response theory (MIRT) models will be specified when generating the parental reports. Due to the problematic factor structure discovered in the PSC, only the CBCL will be used to report psychosocial emotional problems to the parents.

## CBCL 3-6 Factor Structure
The CBCL3-6 has 7 scales which are: 
1. Emotionally Reactive
2. Anxious/Depressed
3. Somatic Complaints
4. Withdrawn
5. Sleep Problems
6. Attention Problems
7. Aggressive Behavior
- and Other Problems, which is not part of any scales. 

Additionally, the sums of the scales 1. Emotionally Reactive, 2. Anxious/Depressed, 3. Somatic Complaints, 4. Withdrawn make up Internalizing problems while the sum of the scales 6. Attention Problems and 7. Aggressive Behaviors makes up Externalizing Problems. Total Problems is made up from the sum of all scales including Other Problems. While the items are ordinal and a categorical CFA would be appropriate, for simplicity we decided to sum up the scores of all items that correspond to their respective scales. This then simplifies our model to have only 8 indicators and for us to use regular CFA. With this in mind, our hypothesize model will be a hierarchical model that contains a general factor and two first order factors, which corresponds with the claims of the assessment. The models that were specified for comparison are:
- **General Factor Model**: This model investigates the correlations of all items to one general construct that measures psychosocial emotional problems
- **Three Factor**: This model is technically wrong but it had to be created to incorporate 5. Sleep Problems and Other Problems since they do not have their own factor. 
- **Hierarchical Two Factor**: This model contains both a general factor and two specific factors. 5. Sleep Problems and Other Problems are directly loaded onto the general factor. The factors are not allowed to correlate with each other.
- **Hierarchical Two Factors Correlated**: Same as the previous model but in this instance the first order factors are allowed to correlate with each other (residual). 

## CBCL 3-6 Model Comparison
As evident by the NA's in the model comparison table below, both the Three Factor and the Hierarchical Two Factors Correlated model produced Heywood cases. These are instances where the variance of a first order factor or an indicator are negative, representing that more variance than possible was explained through the model. In other words, the models are failing to correctly capture the data- thus these models will be excluded from further comparison. When comparing the remaining two models, the Hierarchical Two Factor model produces the better fit by a long shot, which is a great thing! 

| Model Comparison Results (n=133) |
|----------------------------------|
| ![Screenshot 2025-07-01 at 12 42 41 AM](https://github.com/user-attachments/assets/837c4a53-682e-43b1-81f9-34e8dfb90c69) |


## Hierarchical Two Factor Model Visualization
Below we can see the visualization of the standardized factor loadings and standardized residual variance for the Hierarchical Two Factor Model. When looking at the factor loadings, they are all pretty high with the exception of the loading pointing to Somatic Complaints (SC), but overall not bad. The factor loadings pointing to the first order factors are also very good. Overall this shows that the model is pretty solid and a good choice to represent the data. 

| Hierarchical Two Factor Model |
|-------------------------------|
| ![Screenshot 2025-07-01 at 12 45 59 AM](https://github.com/user-attachments/assets/2be92507-d5dd-4ff7-aafa-4b52c2c2db07) |

## Takeaway
We were able to show that the factor structure for the CBCL3-6 was maintained, meaning that meaningful values for Internalizing, Externalizing, and Total Problem can be calculated from the data.

## CBCL 6-18 Factor Structure
The CBCL6-18 has 8 scales which are: 
1. Anxious Depressed
2. Withdrawn/Depressed
3. Somatic Complaints
4. Social Problems
5. Thought Problems
6. Attention Problems
7. Rule-Breaking Behavior
8. Aggressive Behavior
- and Other Problems, which is not part of any scales. 

Additionally, the sums of the scales 1. Anxious/Depressed, 2. Withdrawn/Depressed, and 3. Somatic Complaintsmake up Internalizing problems while the sum of the scales 7. Rule Breaking Behavior and 8. Aggressive Behaviors makes up Externalizing Problems. Total Problems is made up from the sum of all scales including Other Problems. While the items are ordinal and a categorical CFA would be appropriate, for simplicity we decided to sum up the scores of all items that correspond to their respective scales. This then simplifies our model to have only 9 indicators and for us to use regular CFA. With this in mind, our hypothesize model will be a hierarchical model that contains a general factor and two first order factors, which corresponds with the claims of the assessment. The models that were specified for comparison are:
- **General Factor Model**: This model investigates the correlations of all items to one general construct that measures psychosocial emotional problems
- **Three Factor**: This model is technically wrong but it had to be created to incorporate 5. Sleep Problems and Other Problems since they do not have their own factor. 
- **Hierarchical Two Factor**: This model contains both a general factor and two specific factors. 4. Social Problems, 5. Thought Problems, 6. Attention Problems and Other Problems are directly loaded onto the general factor. The factors are not allowed to correlate with each other.
- **Hierarchical Two Factors Correlated**: Same as the previous model but in this instance the first order factors are allowed to correlate with each other (residual). 

## CBCL 6-18 Model Comparison
Something interesting occurs when comparing the models specified for data of the older children. This time, there are no Heywood cases present, thus all models can be fairly compared to each other. However, the General Factor Model seems to be the obvious winner among the four models. This is obviously not good since this is good evidence that the factor structure for the CBCL6-18 is not being maintained. 

| Model Comparison Results (n = 830)|
|-----------------------------------|
| ![Screenshot 2025-07-01 at 1 00 04 AM](https://github.com/user-attachments/assets/a59c0ae3-dab5-4636-b6de-5eced8ba2251) |

## General Factor Model Visualization
Below we can see the standardized factor loadings of the general factor model. Since there is only one factor, there are no residual factor variances to worry about. With the exception of the factor loading for Rule Breaking (RB) the factor loadings overall are pretty good. Thus this shows that the General Factor Model fits the data well, but this is not what we were hoping to see. 

| General Factor Model  |
|-----------------------|
| ![Screenshot 2025-07-01 at 1 03 05 AM](https://github.com/user-attachments/assets/d2bce368-365d-44b8-81ce-7e34a556521b)|

## Takeaway
The General Factor Model being the best model indicates that the intended factor structure for the CBCL6-18 is not being maintained- thus interpretation of the values from these factors should not be done so. 