# Overview
This wiki page will be presenting preliminary results of the Pediatric Symptom Checklist (PSC-35). The goal of this page is to examine the psychometric properties of this assessment. No code will be present in this wiki, just outputs from a script that was used to analyze of this information. The analysis itself is available in the Github Analysis folder inside 'Analyzing.PSC_17_and_PSC_35.RMD'. 

## PSC-17 Factor Structure Analysis
Several models were generated to try and investigate the factor structure of the PSC-17. This subset of items from the PSC-35 can working independently and produce scores that represent problems in attention, internalizing, and externalizing behavior. Additionally, all items within these 17 items can be summed to produce a general psychosocial emotional problem score. Thus, we should be able to assess whether the factor structure in which these scales are assumed to be true are present or not. To do this, we can run **categorical CFA**, where there is one model specification that we hypothesize will fit the data the best, and to prove this we can compare its model fit indices to hypothetically inferior but valid models. 

These are the models that we can specify from our data- with the nested (hierarchical) models being the ones of most interest to us.
- **General Model**: Assumes that all items are correlated with each other and that they describe a general factor related to overall psychosocial problems.
- **First Order Factors**: Makes a **strong** claim that there are 3 scales within the data that are not correlated with each other\
- **First Order Factors Correlated**: Makes a reasonable claim that there are 3 factors within the data and that they are correlated
- **Hierarchical Model**: Tests whether there are 3 factors within the data and whether these factors can be best explained through one general factor.
- **Bifactor Model**: Similar to the hierarchical model except the 3 factors and the general factor are perceived to be not correlated with each other. 

| General Model | First Order Factors | First Order Factors Correlated |
|---------------|---------------------|--------------------------------|
| ![Screenshot 2025-06-30 at 10 18 11 PM](https://github.com/user-attachments/assets/33700257-bbbd-409a-8133-4dc11849de03) |  ![Screenshot 2025-06-30 at 10 18 30 PM](https://github.com/user-attachments/assets/1f5d5eac-56f9-46a1-b699-89f0044f7798) | ![Screenshot 2025-06-30 at 10 18 50 PM](https://github.com/user-attachments/assets/b0d36c6e-b16a-487e-af66-41323577d478) |

| Hierarchical Model | Bifactor Model |
|--------------------|----------------|
| ![Screenshot 2025-06-30 at 10 19 11 PM](https://github.com/user-attachments/assets/e4bb1166-2a97-4110-ac46-8a2ef1024ecc) |  ![Screenshot 2025-06-30 at 10 19 28 PM](https://github.com/user-attachments/assets/94471bfb-f961-4735-8c8f-64af809e469d) |

## PSC-17 Model Comparison
Once these models are created, we can then compare them against each other to see which is the best one- that will be the model that we will interpret. There are two approaches to this- the first is to identify the model that produces the best model fit indices, which are Chi-Square, CFI, TLI, RMSEA, and SRMR- these values essentially tell us how well the model was able to reproduce the sample correlations among the items. When looking at the models below, there is a **red x** for both the hierarchical model and the bi-factor model. This x corresponds to these models producing **Heywood cases**, which mean that the models are not doing a good job in explaining the data. This disqualifies them- which then leaves the 'Three factor model' as the best model and the one that we will interpret.

| Model Comparison Results |
|--------------------------|   
| ![Screenshot 2025-06-30 at 10 22 43 PM](https://github.com/user-attachments/assets/d8b6b0b9-4c8f-462a-8a76-47f1b4faac59) |

## Three Factor Model Visualization
The best fitting model from the model comparison above is the 'Three Factor Model', however this is not good because we were hypothesizing that a general factor would be confirmed through the CFA. This is bad because the assessment generates a composite score of general psychosocial emotional problems and our results indicate that the values they do produce are not good. To make matters worse, we can visually inspect the factor loadings and the correlations among the factors. The factor loadings for the most part okay, with maybe the one pointing to PSC_27 being a little weak. However, what is not okay is the high correlations among the factors. We would ideally expect them to be closer to 0.4 - 0.5. This indicates that items of the PSC-17 that are intended to measure attention is also correlating very highly with items that are supposed to be measuring internalizing and externalizing problems. 

| Three Factor Model |
|--------------------|
| ![Screenshot 2025-06-30 at 10 28 44 PM](https://github.com/user-attachments/assets/e7e3c9fb-c5eb-43b0-a84c-e74db7ca23db) | 

## Three Factor Model as a CFA-EFA Hybrid
We can further follow up what items are being problematic in this dataset by running a CFA-EFA hybrid model, recommended by a paper that found the same issues we did with the PSC-17 in a low SES sample. Essentially, we would expect attention items to be statistically significant and large only for the attention column and not for any other column. This appears **not to be the case** since 'Daydreams too much' and 'Has trouble concentrating' are both loading well into Internalizing and Externalizing factors. Additionally, items that should load onto Internalizing and items that should load on to Externalizing are also loading on to attention. However, we do see that for the most part that items that load onto Internalizing are **not** loading onto Externalizing, which is a good thing, but not good enough to save this model. 

| Visualizing Problematic Items |
|-------------------------------|
| ![Screenshot 2025-06-30 at 10 34 52 PM](https://github.com/user-attachments/assets/4427b639-7055-4c34-abb1-95d58addbebf) |

## Takeaway
Overall the categorical CFA analysis indicates that the **factor structure is not supported**, thus causing concerns on what exactly the assessment is actually measuring. In terms of measuring psychosocial problems, another measuring tool should be used. 