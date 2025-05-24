# Overview
The following wiki page will be describing the process of scoring the CBC3-6. Due to the current small sample size, we will just stick with calculating z-scores. However, when the sample size is met to run multidimensional IRT, we will have information here that explains how to structure that model and interpret it.

## Our CBC3-6
So the actual assessment is the Child Behavior Checklist for Ages 1.5 - 5. We however are calling it the CBC3_6 because that is the age range we are giving it too, it is however exactly the same. This assessment is long and complicated, comprised of many scales and 100 items. Additionally, while all the items have three category responses, there are some lines in the assessment for further description for some items, which is weird. 

## Theoretical Structure of the CBC3-6
This test was design to measure emotional, behavior and social problems. As we can see below, there are 7 **syndrome scales** and 5 **DSM-orientated scales**- additionally there are 33 items that do not fit into any scales and are a part of **other problems**. By viewing the questions below, we can see that the questions are inherently negative and that the responses are 0 = Not True; 1 = Somewhat or Sometimes True; 2 = Very True or Often True. As mentioned, some of the items also ask for additional qualitative information and this can be used for qualitative analyses down the line. There are also **broad band scales*** to consider, and they are basically just the sum of sub-scales, specifically the syndrome scales with the other problem score. 

The 100 items (but the last item does not really count so it can be excluded) all fit nicely in the 7 **syndrome scales** + the **other problems**. Therefore, the items of the DSM-Orientated Scales and the syndrome scales are not mutually exclusive, they are shared! However, 11 items from the DSM-Orientated Scales are also in the **other problems** category. Therefore, the structure of this data in terms of factors, both first and second order, is pretty complex!


| Syndrome Scales |
|-----------------|
|  <img width="1067" alt="Screenshot 2025-05-23 at 2 55 46 PM" src="https://github.com/user-attachments/assets/83a0ff04-71da-443d-a03a-a2edf8e8a27a" /> |


| DSM-Oriented Scales | 
|---------------------|
| <img width="1067" alt="Screenshot 2025-05-23 at 2 56 31 PM" src="https://github.com/user-attachments/assets/5965e374-c413-419b-9d04-b05f67649c30" /> |

| Other Problems | Scoring the Scales by Combining Them |
|----------------|--------------------------------------|
| <img width="171" alt="Screenshot 2025-05-23 at 2 57 10 PM" src="https://github.com/user-attachments/assets/cf13a600-9f07-4964-9c68-eaf3ee009130" /> | <img width="178" alt="Screenshot 2025-05-23 at 2 58 06 PM" src="https://github.com/user-attachments/assets/8fd3fb07-9de8-4036-9e29-42ef63029edf" /> | 


## Modeling Approaches
Obviously, we will be using a multidimensional item response theory approach, implementing a model that is graded response due to the three response categories for each item. We will be excluding item 100, due to its more qualitative nature. We do expect all remaining 99 items to have something in common, to measure some general construct of child behavior/emotional problems, thus we can establish that there will be a general factor in our model. Next, we are aware that there are specific factors, this is evident from the syndrome and DSM-orientated scales, therefore they need to be introduced in our model specification as well. Additionally, we need to be mindful that items between syndrome and DSM-orientated scales overlap, but items within these scale types do not! 

A modeling approach we can take is a **Bifactor MIRT Model**, this is recommended by Grok. This model will allow each item to load into one general factor (overall behavioral problems) and their corresponding specific factors (e.g., a syndrome or DSM scale), which will capture shared variance across all items and unique variance of specific scales. There are also broad band scales!

It seems our options are to create the following three models:
1. Unidimensional model
2. 

As of right now it is hard to say- it would be better to test this on the CBC6-18 since there are enough observations within the data to run these complex models. 



