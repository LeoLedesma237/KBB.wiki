# Overview
This wikipage will be describing the process of uncovering the best model specifications for the CBC6-18 data. We have collected this data from children of this age rage, just like the authors of the assessment have intended. The scoring is done differently on whether children are between the ages of 6-11 or 12-18. For both groups, we have well over the 200 observations needed to run the mirt model, thus this page will be describing the assessment, the scales, the items, and the models used to calculate theta values representing behavioral and emotional problems. 

## Our CBC6-18
This dataset is essentially the same as it would have been given to an american sample- thus there is not much to mention here.

## Theoretical Structure of the CBC6-18
There are 113 items that make up the CBC6-18. However, the last item (# 113) is more qualitative so we can ignore/remove it. This assessment is commonly used and is a standardized measure within the Achenbach System of Empirically Based Assessment (ASEBA). The items are inherently negative, asking questions about undesirable behaviors or though patterns. There are three response categories that represent if the negative behavior is done by the child and how frequently (ex: 0 = Not True; 1 = Somewhat or Sometimes True; 2 = Very True or Often True). There are 8 **syndrome scales** and 6 DSM-oriented scales. Interestingly, the score sheet I have only shows the items corresponding to the syndrome scales and not the DSM-oriented scales, however, we were able to find the latter through [resources online](https://www.mycasat.org/wp-content/uploads/2017/04/CBCL-scoring-profile-with-narrative.docx). Interestingly for the screenshot of the DSM-oriented scales, there are **C's** that are present that represent critical item, this likely means that these items should be considered or weighted differently than others. For our purposes, we will not be doing this with our modeling of the data. 

| Syndrome Scales |
|-----------------|
| <img width="853" alt="Screenshot 2025-05-24 at 5 40 55 PM" src="https://github.com/user-attachments/assets/f180a6aa-1a0d-41f1-92ec-93e73bc946d7" /> |

| DSM-Oriented Scales |
|---------------------|
| <img width="792" alt="Screenshot 2025-05-24 at 5 50 28 PM" src="https://github.com/user-attachments/assets/886ab5db-6e3b-49f8-a3ef-5c669b2e2cbe" /> |

| Other Problems | Scoring the Scales by Combining Them |
|----------------|--------------------------------------|
| <img width="183" alt="Screenshot 2025-05-24 at 6 17 29 PM" src="https://github.com/user-attachments/assets/c1961cbf-79c7-4985-a8ea-adefe82891f5" /> | <img width="230" alt="Screenshot 2025-05-24 at 6 18 09 PM" src="https://github.com/user-attachments/assets/598d14c6-4c49-4bc9-9d3b-eaece8222f0c" /> |

## Modeling Approach
We start off by noting that only 112 items will be included- this is because item # 113 is open ended in nature. The remaining 112 items should make up a general factor, which represents emotional and behavioral problems. Additionally, we also need to account for the specific factors, which are the 8 **syndrome scales**, most items correspond to exactly one syndrome scales, but there are also 17 items that do not, and they make up the **other problems** category. Lastly, there are **broadband scales** that need to be considered. These are scales where in the original assessment are the sums of responses for specific syndrome scales, so we can think of these of higher order factors of the syndrome scales, but we need to establish that this is the case based on how well our different models explain the data.

Even though we will be using multidimensional IRT models, we will be taking the SEM approach in picking the best model for our data. Therefore, we will be creating several models, each with a different purpose or different explanation of the data, and the model with the best fit indices will be the one that we will interpret.

Here are models that we will be specifying to then compare
1. **Unidimensional model**: This will be our most basic model, where there is only one factor and all items load onto it. This will represent measuring emotional and behavioral problems while ignoring information from the specific factors. Thus, if no model can better fit the data than this model, then by default this will be the one we interpret.
2. **Bifactor MIRT model**: This model will have all items load onto a single general factor like the unidimensional model but will also have items load onto the 8 specific factors, which represent the 8 syndrome scales. Items for **other problems** will **not** be used to create a specific factor. The broadband scales in this context will not be specified, so they can be calculate in post by summing estimated theta values.
3. **Bifactor second order factor MIRT model**: This model builds on the bifactor mirt model except now we introduce the broadband scales as second order factors of the 8 syndrome scales. We will only introduce Internal and External broadband scales as second order factors since they are cleanly represented through scales I, II, III, VII, and VIII- this is to contrast how we will not be creating some second order factor that represents the sum of scales IV, V, VI and other problems- mainly because this does not make sense and it's existence in the original assessment is to be used to calculate total problems. Again, total problems is the direct outcome of the general factor anyway- so it is not needed I don't think.

As Grok questions about the models- specifically about their specification because they are weird, like about not creating an OtherProblem scale in the code, what does multiplying factors together mean in the code? (does that make them orthogonal)? What about code for the third order factor MIRT model, where the general factor predicts the second order factors + the items from other problems?




 




