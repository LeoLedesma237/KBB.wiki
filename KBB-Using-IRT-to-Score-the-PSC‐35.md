# Overview
The following wikipage will be describing the process for scoring the PSC-35. There are some disclaimers, the purpose of the information below is to provide a scoring approach that will produce better estimates of child **psycho-social problems** than classic theory approach. This is no way considered to be the best approach, but it is more than justifiable in what our intended purpose is.

## Our PSC-40
We administered the PSC-35 to the parents or caregivers of children, except we introduced additional questions at the end. As of right now, these last 5 questions will **not** be included in the models nor will they be used to measure psycho-social problems. Reasons for this are that there is no reason to believe that their inclusion will produce better scores of psycho-social problems (but they may have the potential to do so), and that the original test was validated when administered as the PSC-17 or PSC-35 by the authors and several other papers. Thus this can be something to further explore on a different date.  

## Theoretical Structure of the PSC-35
This test was designed to measure psycho-social problems but it also includes items that can measure **attention**, **internalizing**, and **externalizing** problems. Additionally, 18 of the items do not correspond to any scale since they are too heterogeneous but are needed to measure psycho-social problems. Here is a screen shot of what the items look like and what scale (if any) they correspond to. Notice the response to each item is 0 = Never; 1 = Sometimes; 2 = Often:


| Attention | Internalizing | Externalizing |
|-----------|---------------|---------------|
| ![Screenshot 2025-05-19 at 6 36 04 PM](https://github.com/user-attachments/assets/5b2fba04-b409-4372-8bf6-70ffcd0e02eb) | ![Screenshot 2025-05-19 at 6 36 17 PM](https://github.com/user-attachments/assets/617a04cf-872f-4780-a919-7412882f573f) | ![Screenshot 2025-05-19 at 6 36 33 PM](https://github.com/user-attachments/assets/df404fbb-ab8c-48f2-a31a-365ceed47956)|

| Other (Not a Scale) |
|---------------------|
| ![Screenshot 2025-05-19 at 6 37 10 PM](https://github.com/user-attachments/assets/041739b3-970b-46d1-aa73-8703bb9b6432) |


## Interpretation of General and Specific Scores
Overall the questions above represent negative behaviors. The responses represent the frequency of that negative behavior. Therefore, general and specific scores represent how much difficulty a child has regulating their emotions.

## Our data
```
rbind(
  mutate(pivot_longer(Attention, cols= PSC_4:PSC_14), scale = "Attention"),
  mutate(pivot_longer(Internalizing, cols= PSC_11:PSC_27), scale = "Internalizing"),
  mutate(pivot_longer(Externalizing, cols= PSC_16:PSC_35), scale = "Externalizing"),
  mutate(pivot_longer(Other, cols= PSC_1:PSC_30), scale = "Other")
  ) %>%
  group_by(name, value) %>%
  reframe(count = length(value),
          scale) %>%
  unique() %>%
  mutate(name = gsub("PSC_","", name)) %>%
  ggplot(aes(x = name, y = count, fill = value)) +
  geom_bar(stat = "identity") +
  coord_flip() + 
  theme_classic() +
  facet_grid(scale~., scale = "free_y", space = "free_y") +
  labs(x = "Items", y = "Count",
       title = "Count of Responses by Item for each Scale in the PSC-35")
```

| Distribution of Responses |
|---------------------------|
| ![Screenshot 2025-05-19 at 7 23 15 PM](https://github.com/user-attachments/assets/26fb02d8-a063-466f-b5ae-5c649ff39dd3) |

From a sample size of **833** children ages (3-18), we see that for almost all items that the responses are mostly 0's, followed by a few 1's and a few 2's. There is one item that is pretty interesting, and that is item 23, where there are more responses for 2's than there are for the others. This question is `wants to be more with you than before`. This question at face value honestly does seem odd when it comes to measuring some type of problematic behavior- thus that could be a reason for seeing this difference in the response distribution. 


## The IRT Models to be used (Multidimensional Graded Response Model)
The models that we will be used are a bit more advanced, due to the fact that there are 3 response categories (**polytomous**) and that there are multiple scales being measured within the assessment (the three scales). Thus, we hypothesize the best model to use to handle this data is a **bi-factor multidimensional item graded response model**. Essentially, we will be categorizing items by what scales they are associated with and we will have both a higher order factor (psycho-social problems) and three first order factors (attention, internalizing, externalizing). The bi-factor aspect indicates that all items will load onto the higher order factor, which is essentially a general order factor, and those items will also load onto their respective specific factors/scales. 

To test whether this model is the best model, we will compare its fit indices to a simpler model where there is only a one dimensional factor specified, the general factor. We will do this in R using the `mirt` package. Additionally, we will compare models through the fit indices: M2, RMSEA, SRMS, TLI, CFI, AIC, logLik. Additionally we can use the `anova()` function which will produce a p-value indicating if the comparing model significantly explains more of the outcome variance than the former. 

## Fitting the models
Here is some R code that was used to fit both models on cleaned PSC-35 data. Again, the 5 additional items will not be used in the creation of these models.
```
# Load in package to do IRT analyses
library(mirt)

# Define the unidimensional and bi-factor models
model_uni <- 'F = 1-35'
model <- '
  General = 1-35
  Attention = 1-5
  Internalizing = 6-10
  Externalizing = 11-17
'

# Fit unidimensional GRM and bifactor GRM with QMCEM method (speeds up the process)
fit_uni <- mirt(dat, model_uni, itemtype = 'graded', SE = TRUE)
fit_bifactor <- mirt(dat, model, itemtype = 'graded', SE = TRUE, method = 'QMCEM', QMC = TRUE, QMC.points = 1000)

# Compare model fit
m2_stats_uni <- M2(fit_uni)
print(round(m2_stats_uni,3))
m2_stats <- M2(fit_bifactor, QMC= TRUE)
print(round(m2_stats,3))
mirt::anova(fit_uni, fit_bifactor)
```

| Model Comparison |
|------------------|
| ![Screenshot 2025-05-19 at 7 18 19 PM](https://github.com/user-attachments/assets/e613a330-454d-463b-a640-70d36af90351) |

**Bi-Factor is the better model**: We see that by comparing fit statistics and also running the `anova()` function, that overall the bi-factor model is the better fitting model- thus that is what we will be using. 

## Inspecting Items of the Bi-Factor Model
We can now inspect each individual items of the bi-factor model to identify if any items produce misfit, aka do not respond in a good way. We can do this with the functions `itemfit()` and `coef`. For the output of the first function, we are interested in the p-values, which correspond to a null hypothesis of a good fitting item. Therefore, if items are producing p-values less than 0.05 then that can be problematic. For the second function, it produces the unstandardized factor loadings for each item, similar to a hierarhical categorical CFA- and it provides the theta thresholds representing item response difficulty. We can also use code to change the unstandardized factor loadings into standardized factor loadings- making interpretation much easier plus that can also be used to calculate r^2 for each item!

```
# Item performance
itemfit_stats <- itemfit(fit_bifactor, QMC = TRUE)
coef(fit_bifactor, simplify = TRUE)

# Visualize factor loadings
item_params <- coef(fit_bifactor, simplify = TRUE)$items

# Standardized loadings: a / sqrt(1 + Sigma a^2)
factors_only <- data.frame(item_params[,c("a1", "a2", "a3", "a4")])
den <- transmute(factors_only, denominator = sqrt(1 + a1^2 + a2^2 + a3^2 + a4^2))
factor_loadings <- sweep(factors_only, 1, den$denominator, "/")
factor_loadings$r2 <- rowSums(factor_loadings^2) 
round(factor_loadings, 3)
```

| Item Fit | Unstandardized Factor Loadings | Standardized Factor Loadings + R^2 |
|----------|--------------------------------|------------------------------------|
| ![Screenshot 2025-05-19 at 8 34 10 PM](https://github.com/user-attachments/assets/f52f3759-64a4-489c-991b-8b3ad08ae0bc) | ![Screenshot 2025-05-19 at 8 34 57 PM](https://github.com/user-attachments/assets/348fd8e8-0c7f-4cd9-8acf-64f5fb7cf3b7) | ![Screenshot 2025-05-19 at 8 35 25 PM](https://github.com/user-attachments/assets/f25d8f13-9cd7-4171-935a-81921619e7d6) |

**Takeaway**: There are three different ways above that we can use to identify poorly fitting items, this is inspecting the p-values associated with how well the item fits the data, the thresholds representing item difficulty, and the r^2 of each item.
- Item fit: Items **PSC_7** and **PSC_18** have significant p-values, indicating poor fit.
- Difficulty thresholds: Each item seems to have a decent distance between their theta thresholds and all d2's are smaller than d1's as expected.
- r^2: Items **PSC_20** and **PSC_PSC_23** have ridiculously low r^2, with the former at 0.01 and the latter at 0.05- this indicates that nearly none of their variance are being explained by the model.

**Conclusion**: Three items should be removed: **PSC_18**, **PSC_20**, **PSC_23**. Since **PSC_7** had a pretty large r^2 (.885), maybe we should keep it.


