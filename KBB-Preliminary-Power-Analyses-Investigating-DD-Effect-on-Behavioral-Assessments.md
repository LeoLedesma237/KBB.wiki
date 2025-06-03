# Overview
This wikipage will outline the several power analyses implemented on models testing the effects of DD status on several behavioral assessments. This analysis used data up to May 31st, 2025. The assessments include:

1. The Zambian Achievement Test (ZAT)
2. The translated Vineland Adaptive Behavior Scales, Second Edition (Vineland-II)
3. Letter and Digit Span (LDS)
4. Pattern Reasoning (PR)
5. Triangles (TR)
6. BRIEF-2 Parent Form (BRP)
 

# Overall Findings

|Model | Assessment | Current Children # | Current HOH # | DD Adjusted Slope (Uni)| DD Adjusted Slope Sig (Uni) | DD Unadjusted Effect Size (Eta Sq) | Current Unadjusted DD Power | Children # for 80% Power | Power at n=1000 | Power at n = 2000 | Power at n = 3000 | Power at n = 4000 |
|-----|-----|----|-----|-----|-----|----|---|----|----|----|----|----|
| Univariate | ZAT | 663 | 356 | -10.753 | Yes | 0.02 | 72% | 148 more children | |
| Univariate | Vineland-II | 815 | 360 | -13.454 | Yes | ~0 | 18% | Unrealistic number |  |
| Univariate | LDS | 846 | 370 | -1.2505 | Yes | ~0 | 13% | Unrealistic number | 14% | 30% | 41% | 49% |
| Univariate | PR | 770 | 368 | -1.3803 | Yes | ~0 | 11% | Unrealistic number | 13% | 20% | 25% | 35% |
| Univariate | TR | 774 | 368 | -0.7053 | Yes | ~0 | 30% | ~2900 | 42% | 68%  | 93% | - | 
| Univariate | BRP | 787 | 369 | 5.3636 | Yes | 0.04 | 99% | We have met it | - | - | - | - |
| Multivariate | LDS & TR | 774 | 369 | 0.39919 | No | ~0 | 18.10% | ~2400 | 59% | 65% | 87% | - |
| Multivariate | LDS, TR & PR | 694 | 358 | -0.8167 | No | ~0 | 40.80% | ~1200 | 75% | 95% | -  | - |

# The Zambian Achievement Test (ZAT)

| Effect of DD on ZAT Composite Scores | Effect of DD on ZAT 4 Subtests | # of Households with Varying # of Children |
|--------------------------------------|--------------------------------|--------------------------------------------|
| <img width="709" alt="Screenshot 2025-05-31 at 5 22 42 AM" src="https://github.com/user-attachments/assets/f1060e6e-b5f7-40f1-a9fa-f7520e1e8922" /> | <img width="709" alt="Screenshot 2025-05-31 at 5 22 58 AM" src="https://github.com/user-attachments/assets/d1e0fac8-ce36-4320-bd0b-f1c80dd9cdbf" /> |  <img width="709" alt="Screenshot 2025-05-31 at 5 23 28 AM" src="https://github.com/user-attachments/assets/b7253af8-40f5-416a-b702-2c9e8aa2aa11" /> |

- There are 663 children with ZAT data from 356 households
- It appears that children with DD may have a lower mean ZAT composite score than nonDD
- The effect of DD on the composite score may be due to performance differences on P and RR
- Since only children between 7-18 are eligible for this assessment, there are more than 100 households that only have 1 child. This is important since this will weaken our power.

| Model with Covariates Output | Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|------------------------------|-----------------------|
| <img width="578" alt="Screenshot 2025-05-31 at 5 42 03 AM" src="https://github.com/user-attachments/assets/8d2538c2-d133-41fb-a693-64fa5d102504" /> | <img width="247" alt="Screenshot 2025-05-31 at 5 42 38 AM" src="https://github.com/user-attachments/assets/3d5ce891-2f8a-49de-8976-d1c4ad4ed98e" /> |  <img width="405" alt="Screenshot 2025-05-31 at 5 43 14 AM" src="https://github.com/user-attachments/assets/07d4a468-0110-4bbb-947b-2f97fa657ca3" /> |

- DD status was significant and had a negative effect on performance (slope = -10.753)
- The effect size of DD is very small (partial eta square = 0.02)
- The current power for DD status is 72%

| Simulated Sample Size and DD Effect Power | Simulated Sample Size and DD Effect Power Plot |
|-------------------------------------------|------------------------------------------------|
| <img width="353" alt="Screenshot 2025-05-31 at 5 47 03 AM" src="https://github.com/user-attachments/assets/0da032a1-5624-434b-9057-ba5157c39832" /> | <img width="670" alt="Screenshot 2025-05-31 at 5 47 27 AM" src="https://github.com/user-attachments/assets/9c92fa8e-7a69-4941-bd00-b6eca2ba4db6" /> |

- Looking at the table, we will need around ~ 430 households or ~ 800 children to have 80% power
- The plot shows around 420-430 households the fixed effect will have 80% power

**Conclusion**: We will need 148 children from 74 households to have 80% power for DD

# Vineland-II

| Effect of DD on Vineland-II Composite Scores | Effect of DD on Vineland 8 Subtests | # of Households with Varying # of Children |
|----------------------------------------------|-------------------------------------|--------------------------------------------|
| <img width="692" alt="Screenshot 2025-05-31 at 5 59 20 AM" src="https://github.com/user-attachments/assets/22a8af22-1abf-4b36-84f5-c5e5467e0be4" /> | <img width="692" alt="Screenshot 2025-05-31 at 5 59 49 AM" src="https://github.com/user-attachments/assets/2caaa382-8026-45fb-a697-6b2d72a78ec6" /> | <img width="692" alt="Screenshot 2025-05-31 at 6 00 12 AM" src="https://github.com/user-attachments/assets/19d03444-f030-41d7-ab9b-4f7055ff97ab" /> |

- There are 815 children with Vineland-II data from 360 households
- It appears that children with DD and noDD have similar Vineland composite scores
- Maybe there is an effect of DD for the Daily Living Skills subtests but unlikely
- Since children between 3-18 are eligible for this assessment, the great majority of households have 2 or 4 children as expected.

| Model with Covariates Output | Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|------------------------------|-----------------------|
| <img width="624" alt="Screenshot 2025-05-31 at 6 04 44 AM" src="https://github.com/user-attachments/assets/17009509-d14a-48dd-84ea-eec9793ee631" /> | <img width="259" alt="Screenshot 2025-05-31 at 7 36 17 AM" src="https://github.com/user-attachments/assets/f42a4e76-a69b-48b4-8e3d-49502d09d78d" /> |  <img width="449" alt="Screenshot 2025-05-31 at 6 05 17 AM" src="https://github.com/user-attachments/assets/bec413b2-fd85-4e71-a8ea-dc6e3a1c205d" /> |

- DD status was significant and had a negative effect on performance (slope = -13.454)
- The effect size of DD is very small (partial eta square = 0)
- The current power for DD status is 18%

| Simulated Sample Size and DD Effect Power | Simulated Sample Size and DD Effect Power Plot |
|-------------------------------------------|------------------------------------------------|
| <img width="402" alt="Screenshot 2025-05-31 at 6 07 20 AM" src="https://github.com/user-attachments/assets/649b6093-ecfb-4094-b84a-a18fa58107c7" />| <img width="664" alt="Screenshot 2025-05-31 at 6 07 46 AM" src="https://github.com/user-attachments/assets/2b1135db-b913-4e13-bde0-2d14eba25414" /> |

- Looking at the table, having data from 500 households or 1,132 children still puts us nowhere near 80%
- The plot shows power seems to plateau around 20%

**Conclusion**: Realistically we will not be able to collect a sample size large enough to have 80% power

# Letter and Digit Span (LDS)

| Effect of DD on LDS Composite Scores | Effect of DD on LDS 4 Subtests | # of Households with Varying # of Children |
|--------------------------------------|--------------------------------|--------------------------------------------|
| <img width="670" alt="Screenshot 2025-05-31 at 6 18 05 AM" src="https://github.com/user-attachments/assets/0dbfa0f8-b599-42b3-8e39-1497cac0df82" /> | <img width="697" alt="Screenshot 2025-05-31 at 6 18 26 AM" src="https://github.com/user-attachments/assets/bcc0ebdc-6e00-4b44-b23f-8ecd4ea02a4c" /> |  <img width="697" alt="Screenshot 2025-05-31 at 6 18 41 AM" src="https://github.com/user-attachments/assets/93189cc5-412a-48b4-8c08-96a2275fb91f" /> |

- There are 846 children with LDS data from 370 households
- It appears that children with DD and noDD have similar LDS composite scores
- There seems to be no effect of DD on any of the LDS subtests
- Since children between 3-18 are eligible for this assessment, the great majority of households have 2 or 4 children as expected.

| Model with Covariates Output | Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|------------------------------|-----------------------|
| <img width="610" alt="Screenshot 2025-05-31 at 6 22 43 AM" src="https://github.com/user-attachments/assets/715a466b-54ba-46ba-986c-3232e87d67b4" /> | <img width="259" alt="Screenshot 2025-05-31 at 7 37 43 AM" src="https://github.com/user-attachments/assets/6262febf-8954-46c0-b58c-9e81b618b256" /> | <img width="393" alt="Screenshot 2025-05-31 at 6 23 26 AM" src="https://github.com/user-attachments/assets/860be958-4fb6-4515-948c-c42169acf578" /> |

- DD status was significant and had a negative effect on performance (slope = -1.2505)
- The effect size of DD is very small (partial eta square = 0)
- The current power for DD status is 13%

| Simulated Sample Size and DD Effect Power | Simulated Sample Size and DD Effect Power Plot |
|-------------------------------------------|------------------------------------------------|
| <img width="375" alt="Screenshot 2025-05-31 at 6 24 37 AM" src="https://github.com/user-attachments/assets/2a332525-4104-49c0-b72a-636410b60ac6" /> | <img width="665" alt="Screenshot 2025-05-31 at 6 25 00 AM" src="https://github.com/user-attachments/assets/4d2ff6ab-b26e-4254-ada7-a0a91195de53" /> |

- Looking at the table, having data from 500 households or 1,145 children still puts us nowhere near 80%
- The plot shows power seems to plateau around 17%

**Conclusion**: Realistically we will not be able to collect a sample size large enough to have 80% power

# Pattern Reasoning (PR)

| Effect of DD on PR Composite Scores | # of Households with Varying # of Children |
|-------------------------------------|--------------------------------------------|
| <img width="687" alt="Screenshot 2025-05-31 at 7 08 41 AM" src="https://github.com/user-attachments/assets/404ccaf8-71ac-4a40-a670-e10116056d4d" />| <img width="687" alt="Screenshot 2025-05-31 at 7 09 34 AM" src="https://github.com/user-attachments/assets/b8ad0986-d45e-4436-9532-82cef1e4d54c" /> |

- There are 770 children with PR data from 368 households
- It appears that children with DD and noDD have similar pattern reasoning performance scores
- Since only children between 7-18 are eligible for this assessment, there are about 70 households that only have 1 child. This is important since this will weaken our power.


| Model with Covariates Output | Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|------------------------------|-----------------------|
| <img width="584" alt="Screenshot 2025-05-31 at 7 11 31 AM" src="https://github.com/user-attachments/assets/0a834abc-b611-4ea2-9611-a3e51d95442f" />|  <img width="258" alt="Screenshot 2025-05-31 at 7 39 01 AM" src="https://github.com/user-attachments/assets/ebff3ee9-61f6-4439-b134-b01ba855d0d8" /> | <img width="397" alt="Screenshot 2025-05-31 at 7 12 02 AM" src="https://github.com/user-attachments/assets/036bedf1-ab94-42b3-ad7c-e395eca67bd5" /> |

- DD status was significant and had a negative effect on performance (slope = -1.3803)
- The effect size of DD is very small (partial eta square = 0)
- The current power for DD status is 11%

| Simulated Sample Size and DD Effect Power | Simulated Sample Size and DD Effect Power Plot |
|-------------------------------------------|------------------------------------------------|
| <img width="365" alt="Screenshot 2025-05-31 at 7 13 13 AM" src="https://github.com/user-attachments/assets/96660ba5-60a2-4534-a1ab-375f34864482" /> | <img width="669" alt="Screenshot 2025-05-31 at 7 13 33 AM" src="https://github.com/user-attachments/assets/47da843f-0346-4015-b126-b6eafd712dc2" /> |

- Looking at the table, having data from 500 households or 1,048 children still puts us nowhere near 80%
- The plot shows power seems to plateau around 10%

**Conclusion**: Realistically we will not be able to collect a sample size large enough to have 80% power

# Triangles (TR)

| Effect of DD on TR Composite Scores | # of Households with Varying # of Children |
|-------------------------------------|--------------------------------------------|
| <img width="669" alt="Screenshot 2025-05-31 at 7 15 50 AM" src="https://github.com/user-attachments/assets/8d0aa1cb-df8a-4c3b-969e-302c72cc537b" /> | <img width="693" alt="Screenshot 2025-05-31 at 7 17 18 AM" src="https://github.com/user-attachments/assets/0d9c5216-803a-4d0c-b587-4cac3d037220" />|


- There are 774 children with TR data from 368 households
- It appears that children with DD and noDD have similar triangles performance scores
- Children between the ages of 3-18 are eligible to do this task- thus it is a bit odd that we have around 50 households with only one child that gave data.


| Model with Covariates Output | Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|------------------------------|-----------------------|
| <img width="586" alt="Screenshot 2025-05-31 at 7 19 12 AM" src="https://github.com/user-attachments/assets/13aeabff-aade-4070-9d7f-3a028d9b46aa" />| <img width="258" alt="Screenshot 2025-05-31 at 7 39 52 AM" src="https://github.com/user-attachments/assets/602f8f57-8033-44fc-bcb5-4602e67291c8" /> | <img width="394" alt="Screenshot 2025-05-31 at 7 19 36 AM" src="https://github.com/user-attachments/assets/c41d3c0d-090d-42d9-a0ab-85fe4a7f48c1" />|

- DD status was significant and had a negative effect on performance (slope = -0.7053)
- The effect size of DD is very small (partial eta square = 0)
- The current power for DD status is 30%

| Simulated Sample Size and DD Effect Power | Simulated Sample Size and DD Effect Power Plot |
|-------------------------------------------|------------------------------------------------|
| <img width="356" alt="Screenshot 2025-05-31 at 7 20 40 AM" src="https://github.com/user-attachments/assets/cbb8c86b-4553-4b00-8a71-6cde38b24688" /> | <img width="666" alt="Screenshot 2025-05-31 at 7 21 08 AM" src="https://github.com/user-attachments/assets/f56865ea-22ad-4949-98d8-3d7ec7f9bb06" /> |

- Looking at the table, having data from 500 households or 1,080 children still puts us nowhere near 80%
- The plot shows power seems to plateau around 40%

**Conclusion**: Realistically we will not be able to collect a sample size large enough to have 80% power

# BRIEF2 Parent Form (BRP)

| Effect of DD on BRP Composite Score | Effect of DD on BRP 9 Scales | # of Households with Varying # of Children |
|-------------------------------------|------------------------------|--------------------------------------------|
| <img width="679" alt="Screenshot 2025-05-31 at 7 27 10 AM" src="https://github.com/user-attachments/assets/c3375c8e-17bd-4c74-a0de-8b6b84247f1e" /> | <img width="720" alt="Screenshot 2025-05-31 at 7 27 27 AM" src="https://github.com/user-attachments/assets/aab64ec4-9892-46ce-8c2c-8650bb04b957" /> | <img width="720" alt="Screenshot 2025-05-31 at 7 27 58 AM" src="https://github.com/user-attachments/assets/41ed274a-cf64-4194-aa08-3baa6aa2bb01" /> |

- There are 787 children with ZAT data from 369 households
- It appears that children with DD may have higher BRIEF2 composite scores than nonDD
- The effect of DD on the composite score may be due to performance differences on Emotional Control, Shift, Task Monitor, and Working Memory.
- Since only children between 5-18 are eligible for this assessment, there are around 70 households that only have 1 child. This is important since this will weaken our power.

| Model with Covariates Output | Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|------------------------------|-----------------------|
| <img width="571" alt="Screenshot 2025-05-31 at 7 31 08 AM" src="https://github.com/user-attachments/assets/72b8979e-f2c3-4a56-94f6-7f4578f62f2e" />| <img width="258" alt="Screenshot 2025-05-31 at 7 40 49 AM" src="https://github.com/user-attachments/assets/d42f3c6e-cd9f-4eb1-b3ec-75995d7ac351" /> |  <img width="402" alt="Screenshot 2025-05-31 at 7 31 38 AM" src="https://github.com/user-attachments/assets/ff28c87c-0e5c-4aba-8738-dd8a0527932f" />|

- DD status was significant and led to more problems being reported (slope = 5.3636)
- The effect size of DD is very small (partial eta square = .04)
- The current power for DD status is 99%

| Simulated Sample Size and DD Effect Power | Simulated Sample Size and DD Effect Power Plot |
|-------------------------------------------|------------------------------------------------|
| <img width="377" alt="Screenshot 2025-05-31 at 7 33 05 AM" src="https://github.com/user-attachments/assets/2535da1f-fd99-4cef-bda9-6b620e09d46e" /> | <img width="676" alt="Screenshot 2025-05-31 at 7 33 24 AM" src="https://github.com/user-attachments/assets/ae8a7628-975f-4e42-a7cb-8ec4a5ef237a" /> |

- Looking at the table, already surpassed the number of children needed to have 80% power
- The plot shows we are already in the high 90's for power

**Conclusion**: We have all the power we need, maybe we do not need to collect any more data for this assessment.

# Letter and Digit Span (LDS) and Triangles (TR) Multivariate

**ESTIMATES ARE EXPECTED TO CHANGE EVERY TIME THE MODEL IS RAN IF SEED NOT SET**
| Bayesian Model Output |
|-----------------------|
| <img width="813" alt="Screenshot 2025-06-02 at 11 51 06 PM" src="https://github.com/user-attachments/assets/97af4102-a00f-4b01-a217-3632dcc92023" /> | 


The model above is the correct way to run a multivariate model in R, which uses Bayesian statistics.

G-structure (Children)
- The variance of the outcome attributed to child performance for Letter and Digit Span is 28.664371
- The variance of the outcome attributed to child performance for Triangles is 12.853216
- The covariance of the random intercepts between Letter and Digit Span and Triangles is 16.458750 (which is pretty strong)

G-structure (Household)
- The variance of the outcome attributed to household for Letter and Digit Span is 10.358663
- The variance of the outcome attributed to household for Triangles is 4.316929
- The covariance of the household random intercepts between Letter and Digit Span and Triangles is 4.941248 

R-structure
- 19.987946 of the variance in Letter and Digit Span was unexplained by the fixed and random effects in the model
- 4.568366 of the variance in Triangles was unexplained by the fixed and random effects in the model
- The covariance of the residuals is 4.759025

Fixed-effects
- The expected average performance for a child in Letter and Digit Span is 19.7854
- The expected average performance for a child in Triangles is 11.4515
- The effect of DD on Letter and Digit is 0.4423 (not significant)
- The effect of DD on Triangles is 0.4589 (not significant)

This shows that there is no fixed effect of DD on either Letter and Digit Span and Triangles

| `lmer()` Model Output |
|-----------------------|
| <img width="705" alt="Screenshot 2025-06-03 at 12 02 21 AM" src="https://github.com/user-attachments/assets/9e4b0f8c-9dc1-4388-ad31-4b2d12413f37" /> |

Random Effects
- 19.174 of the variance is attributed to differences across children
- 7.008 of the variance is attributed to differences in households
- 14.204 is unexplained variance after controlling for random and fixed effects

Fixed Effects
- The expected performance for someone without DD on Letter and Digit Span is 19.82549
- The expected performance for someone without DD on Triangles is 19.82549 - 8.38601 = 11.43948
- The expected effect of DD on Letter and Digit Span is 0.39919
- The expected effect of DD on Triangles is 0.39919 + 0.04323  = 0.44242
- Notice that these fixed effects also are the same as those produced from the Bayesian Model, indicating this was done correctly.


| Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|-----------------------|
| <img width="379" alt="Screenshot 2025-06-03 at 12 18 42 AM" src="https://github.com/user-attachments/assets/9dc07403-4606-4393-b94a-140ee93613c9" /> |  <img width="605" alt="Screenshot 2025-06-03 at 12 17 19 AM" src="https://github.com/user-attachments/assets/2a14c100-0f49-40da-904f-02270b3ba18e" />|

We used the help of AI to generate data that has the same structure as our initial dataset. Since our new dataset was quite large, with 500 cluster samples, there was very little **sampling error** present when generating it- thus the random effects and the fixed effects came out very similar to the original model without anything needing to be modified in post with functions from 'simr'. From this model, we were able to calculate the power of the fixed effects and found that it was 58.80%, which is very much under powered. 

| Simulated `lmer()` Model Output (Cluster n=500) | DD Fixed Effect Power |
|-------------------------------------------------|-----------------------|
<img width="720" alt="Screenshot 2025-06-03 at 12 32 44 AM" src="https://github.com/user-attachments/assets/3617e82f-f477-457f-a0cb-a3b1b560b5cb" /> |<img width="632" alt="Screenshot 2025-06-03 at 12 37 18 AM" src="https://github.com/user-attachments/assets/9193a2c7-c80e-4cde-b079-7e1d8b9a7b30" /> |

**Additionally Tests**
| Cluster Size | Children Size | Power |
|--------------|---------------|--------|
| 995  | 2090  |   66%  |
| 1430  |  3003  |  87.30%   |

# Letter and Digit Span (LDS), Triangles (TR), and Pattern Reasoning Multivariate
Since the output of the multivariate model is extensive from the addition of a third outcome, we will just share the fixed effects and ignore the output of the random effects.

| Bayesian Model Output (Fixed Effects Only)|
|-------------------------------------------|
| <img width="886" alt="Screenshot 2025-06-03 at 1 02 54 AM" src="https://github.com/user-attachments/assets/1f52bc3a-46e8-4664-a5d6-9575a529ed27" /> |

Fixed Effects:
- The expected average performance for a child in Letter and Digit Span is 21.65910
- The expected average performance for a child in Triangles is 12.55141
- The expected average performance for a child in Pattern Reasoning is 10.16278
- The effect of DD on Letter and Digit is -0.82821 (not significant)
- The effect of DD on Triangles is -0.20823 (not significant)
- The effect of DD on Pattern Reasoning is -0.52670 (not significant)


| `lmer()` Model Output |
|-----------------------|
|<img width="712" alt="Screenshot 2025-06-03 at 1 06 32 AM" src="https://github.com/user-attachments/assets/4e26d678-ca61-4217-a969-2ac0528bdd78" /> |

Random Effects
- 16.429 of the variance is attributed to differences across children
- 6.302 of the variance is attributed to differences in households
- 20.172 is unexplained variance after controlling for random and fixed effects

Fixed Effects
- The expected performance for someone without DD on Letter and Digit Span is 21.6587
- The expected performance for someone without DD on Triangles is 21.6587 - 9.1315 = 12.5272
- The expected performance for someone without DD on Pattern Reasoning is 21.6587 - 11.5199 = 10.1388
- The expected effect of DD on Letter and Digit Span is -0.8167 
- The expected effect of DD on Triangles is -0.8167 + 0.6113  = -0.2054
- The expected effect of DD on Pattern Reasoning is -0.8167 + 0.2827  = -0.534
- Notice that these fixed effects also are the same as those produced from the Bayesian Model, indicating this was done correctly.


| Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|-----------------------|
| <img width="370" alt="Screenshot 2025-06-03 at 1 12 02 AM" src="https://github.com/user-attachments/assets/7a3e850f-d093-4acc-8857-58028414a788" /> |  <img width="630" alt="Screenshot 2025-06-03 at 1 17 25 AM" src="https://github.com/user-attachments/assets/87cf17b9-1bff-4e47-881d-0d7f2530165e" /> |

Below we have the output of a model from a dataset that was generated to have 500 cluster samples. The output of the model produce a KBB_DD_StatusYes estimate that was quite bigger than expected, which is more likely to be a sign of sampling error- therefore, the `fixef()` function was used to weaken it to -.85, thus providing a less inflated power value. The justification is that when recreating the dataset with 450 cluster samples, the power for the fixed effect dropped from 87% down to 63%, which is too dramatic of a jump fomr just 50 clusters. 

| Simulated `lmer()` Model Output (Cluster n=500) | DD Fixed Effect Power |
|-------------------------------------------------|-----------------------|
| <img width="732" alt="Screenshot 2025-06-03 at 9 17 07 AM" src="https://github.com/user-attachments/assets/2651b15c-83f3-4389-b79e-5d3b6e35c146" /> | <img width="579" alt="Screenshot 2025-06-03 at 9 23 13 AM" src="https://github.com/user-attachments/assets/276ae4c2-e642-42c2-9ae4-8d12c8067b42" /> |


