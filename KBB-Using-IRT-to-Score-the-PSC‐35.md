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

The following script is available in: `C:\Users\lledesma.TIMES\Documents\GitHub\KBB\Scoring\identifying_best_IRT_model`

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
# Define the unidimensional and bi-factor models
model_uni <- 'F = 1-35'
model_bi <- '
  General = 1-35
  Attention = 1-5
  Internalizing = 6-10
  Externalizing = 11-17
'

# Fit unidimensional GRM and bifactor GRM with QMCEM method (speeds up the process)
fit_uni <- mirt(dat, model_uni, itemtype = 'graded', SE = TRUE)
fit_bi <- mirt(dat, model_bi, itemtype = 'graded', SE = TRUE, method = 'QMCEM', QMC = TRUE, QMC.points = 1000)

# Compare model fit
m2_stats_uni <- M2(fit_uni)
print(round(m2_stats_uni,3))
m2_stats <- M2(fit_bi, QMC= TRUE)
print(round(m2_stats,3))
mirt::anova(fit_uni, fit_bi)
```

| Model Comparison |
|------------------|
| ![Screenshot 2025-05-19 at 7 18 19 PM](https://github.com/user-attachments/assets/e613a330-454d-463b-a640-70d36af90351) |

**Bi-Factor is the better model**: We see that by comparing fit statistics and also running the `anova()` function, that overall the bi-factor model is the better fitting model- thus that is what we will be using. 

## Inspecting Items of the Bi-Factor Model
We can now inspect each individual items of the bi-factor model to identify if any items produce misfit, aka do not respond in a good way. We can do this with the functions `itemfit()`, `coef()`, and `summary()`. For the output of the first function, we are interested in the p-values, which correspond to a null hypothesis of a good fitting item. Therefore, if items are producing p-values less than 0.05 then that can be problematic. For the second function, it produces the unstandardized factor loadings for each item, similar to a hierarhical categorical CFA, but they do not take into account the correlations between scales, so we will ignore them. What we are really from the output are the theta thresholds representing item response difficulty at 50%. Lastly, we can use the summary() function to obtain the correct standardized factor loadings and h^2 which in this contexts functions as r^2. 

```
# Item performance
itemfit_stats <- itemfit(fit_bi, QMC = TRUE)

# Visualize the difficulty thresholds
item_params <- coef(fit_bi, simplify = TRUE)$items
difficulty_thresholds <- data.frame(item_params[,c("d1", "d2")])
mutate(difficulty_thresholds, diff = d2 - d1) %>% round(2)

# Standardized Factor loadings and h2
fit_bi_sum <- summary(fit_bi)
cbind(fit_bi_sum$rotF, fit_bi_sum$h2) %>% round(2)
```

| Item Fit | Difficulty Thresholds | Correct Standardized Factor Loadings and h^2 |
|----------|-----------------------|----------------------------------------------|
| ![Screenshot 2025-05-19 at 8 34 10 PM](https://github.com/user-attachments/assets/f52f3759-64a4-489c-991b-8b3ad08ae0bc) | <img width="220" alt="Screenshot 2025-05-20 at 2 18 25 AM" src="https://github.com/user-attachments/assets/d6d73134-58fa-4a4b-b714-315dc03fd337" />| <img width="466" alt="Screenshot 2025-05-20 at 2 21 59 AM" src="https://github.com/user-attachments/assets/2c58a04a-7302-49e2-bcab-3e6838e24d43" /> |


**Takeaway**: There are three different ways above that we can use to identify poorly fitting items, this is inspecting the p-values associated with how well the item fits the data, the thresholds representing item difficulty, and the h^2 of each item.
- Item fit: Items **PSC_7** and **PSC_18** have significant p-values, indicating poor fit.
- Difficulty thresholds: Each item seems to have a decent distance between their theta thresholds and all d2's are smaller than d1's as expected.
- h^2: Items **PSC_20** and **PSC_PSC_23** have ridiculously low h^2, with the former at 0 and the latter at 0.02- this indicates that nearly none of their variance are being explained by the model.

**Conclusion**: Three items should be removed: **PSC_18**, **PSC_20**, **PSC_23**. Since **PSC_7** had a decent h^2 (.73), maybe we should keep it.

## Creating the final model
We can now use the knowledge from above to create the final model for this dataset. The model specification will essentially be the same, a multidimensional bi-factor model, except with the removal of 3 items.

```
final_model <- '
  General = 1-32
  Attention = 1-5
  Internalizing = 6-10
  Externalizing = 11-17
'

# Fit the final bifactor GRM with QMCEM method (Increase iterations to 5000)
fit_final_bi <- mirt(dat2, final_model, itemtype = 'graded', SE = TRUE, method = 'QMCEM', 
                           QMC = TRUE, QMC.points = 2000, technical = list(NCYCLES = 5000))

# Compare the model fit indices
print(round(m2_stats,3))
m2_final_stats <- M2(fit_final_bi, QMC= TRUE)
print(round(m2_final_stats,3))
```
| Bi-factor vs Final Model (Bi-factor) |
|--------------------------------------|
| <img width="490" alt="Screenshot 2025-05-20 at 2 25 44 AM" src="https://github.com/user-attachments/assets/b1c017bf-5021-4d4d-8026-2eeabd2dc0d5" /> |

We see that the removal of these items did produce a model with better fit indices than the former. 

## Final Bi-Factor Model Item Fit
Below we are running the same code for item that we used prior.

| Item Fit | Difficulty Thresholds | Correct Standardized Factor Loadings and h^2 |
|----------|-----------------------|----------------------------------------------|
|<img width="352" alt="Screenshot 2025-05-20 at 2 39 32 PM" src="https://github.com/user-attachments/assets/e5983b06-31c6-4850-9c81-1175ad9f44c8" /> | <img width="212" alt="Screenshot 2025-05-20 at 2 40 08 PM" src="https://github.com/user-attachments/assets/4c0f8fc7-77ca-470a-aabc-61944328f7f1" /> | <img width="467" alt="Screenshot 2025-05-20 at 2 40 44 PM" src="https://github.com/user-attachments/assets/898f139e-75d4-42bf-aa6d-9646c8bf8916" /> |

**Takeaway**: It is expected for new items to have some misfit after removing problematic ones and rerunning the model. This is because a new matrix had to be constructed, thus these analyses are starting over. Another important point is that an analysis is being done for each individual item, and there are 32 of them. Thus, what we see here could also just be type 1 errors. When looking at the other item fit metrics, **PSC_16** has a decent h^2 and overall fits well to its specific factor and the general factor.

**Conclusion:** No items will be removed further:

## Producing Theta Values
Now that we have created a final model and have investigated it thoroughly, we can now use it to produce theta values. We can do this using this using the `fscores()` function on the final model of interest. This will produce theta values and we can also plot them to check their distribution.

```
# Extract theta scores for general factor (psychosocial dysfunction)
thetas <- fscores(fit_final_bi, method = 'EAP', QMC = TRUE)
theta_df <- data.frame(Observation = 1:nrow(dat), Theta = thetas)

# Plot the theta distributions
data.frame(thetas) %>%
  pivot_longer(cols = c(General:Externalizing), names_to = "Construct", values_to = "Theta") %>%
  ggplot(aes(x = Theta)) +
  geom_histogram(bins = 30) +
  facet_grid(~Construct) +
  theme_classic()
```

| Theta Distribution |
|--------------------|
| ![Screenshot 2025-05-21 at 1 31 46 PM](https://github.com/user-attachments/assets/a1c06651-669d-4eda-8617-f604919cb55a) |

According to AI, even though these distributions do not look normal, they are still good representations of theta values. A reason for the spike around zero is due to a) the EAP method of estimating theta and b) the fact that this made up most of the responses in the raw data. 

## Running a categorical CFA
Now we want to test whether we can get the same standardized factor loadings using the categorical CFA approach. We hypothesize that we can! First we need to specify the model like we did below. 
```
bifactor_model <- '
  # specific factors (fixed = 0; free = 17,)
  A =~ NA*PSC_4 + PSC_7 + PSC_8 + PSC_9 + PSC_14
  I =~ NA*PSC_11 + PSC_13 + PSC_19 + PSC_22 + PSC_27
  E =~ NA*PSC_16 + PSC_29 + PSC_31 + PSC_32 + PSC_33 + PSC_34 + PSC_35

  # general factor (fixed = 0; free = 32)
  P  =~ NA*PSC_4 + PSC_7 + PSC_8 + PSC_9 + PSC_14 + PSC_11 + PSC_13 + PSC_19 + PSC_22 + PSC_27 + PSC_16 + PSC_29 + PSC_31 + PSC_32 + PSC_33 + PSC_34 + PSC_35 + PSC_1 + PSC_2 + PSC_3 + PSC_5 + PSC_6 + PSC_10 + PSC_12 + PSC_15 + PSC_17 + PSC_21 + PSC_24 + PSC_25 + PSC_26 + PSC_28 + PSC_30
  
  # fix variance of the specific factors (fixed = 3; free = 0)
  A ~~ 1*A
  I ~~ 1*I
  E ~~ 1*E
  
  # fix the variance of the general factor (fixed = 1; free = 0)
  P ~~ 1*P
  
  # fix the covariances of the factors to 0 (fixed = 6; free = 0)
  A ~~ 0*I
  A ~~ 0*E
  E ~~ 0*I
  
  P ~~ 0*A
  P ~~ 0*E
  P ~~ 0*I
  
  # We will not specify residual variances because it will cause the model to fail
'
```

Now we can run the model and print out the standardized factor loadings

```
# Fit the model
bifactor_fit <- cfa(bifactor_model, data = dat2, estimator = "WLSMV", parameterization = "theta", ordered = names(dat2))
standardizedSolution(bifactor_fit)
```


| `mirt` standardized factor loadings | categorical CFA factor loadings |
|-------------------------------------|---------------------------------|
|<img width="467" alt="Screenshot 2025-05-20 at 2 40 44 PM" src="https://github.com/user-attachments/assets/898f139e-75d4-42bf-aa6d-9646c8bf8916" /> | ![Screenshot 2025-05-22 at 10 49 46 PM](https://github.com/user-attachments/assets/937f249e-d278-455f-a4a2-1973841b3158) |

We see that overall the produced standardized factor loadings between the models are very similar but **not** identical. This is due to the following reasons:
- **Link function**: the GRM from mirt uses a logistic link function that models the cumulative probability of the response categories while the CFA in lavaan uses a probit link, which is the default for categorical data.
- **Estimation method**: the GRM model uses the quasi-Monte Carlo expectation-maximization (QMCEM), which is like a full-information maximum likelihood approach, while the CFA uses WLSMV, an information estimator that relies on polychoric correlations and thresholds. 

```
stand_fl_mirt$model <- "mirt"
stand_fl_mirt <- rename(stand_fl_mirt, r2 = h2)
stand_fl_cfa$model <- "cfa"


rbind(stand_fl_mirt, stand_fl_cfa) %>%
  mutate(items = rep(row.names(stand_fl_mirt), 2)) %>%
  pivot_longer(cols = c(General, Attention, Internalizing, Externalizing, r2),
               names_to = "cat",
               values_to = "value") %>%
  pivot_wider(names_from = model,
              values_from = value,
              names_glue = "{model}") %>%
  select(items, cat, mirt, cfa) %>%
  mutate(mirt = round(mirt, 2),
         cfa = round(cfa, 2)) %>%
  ggplot(aes(x = mirt, y = cfa)) +
  geom_point() +
  facet_grid(~cat, scale = "free_x") +
  geom_smooth(method = "lm", se = F) +
  theme_classic() +
  labs(title = "Comparing standardized factor loadings and r2 between\n multidimensional IRT GRM and categorical CFA")
```
| Plotted Standardized Factor Loadings Between Models |
|-----------------------------------------------------|
| ![Screenshot 2025-05-22 at 11 34 28 PM](https://github.com/user-attachments/assets/1ae7d0d5-01c5-4168-acb3-2ea5fc99519f) |

## Comparing Z-scores and Theta values
Now we can investigate the exact impact that running these `mirt` models had on calculating standardized values of performance. What we can do is take the raw scores of items associated with their corresponding scales and all items that make up the assessment and average them. Once we have these averages for each subject, we can calculate z-scores using the `scale()` function. Then we can use the `fscores()` function to calculate the theta values for the original and final multivariate bi-factor models (they differ by 3 items).

```
# Print out histograms to get the distribution
h1 <- all_stand_df %>%
  ggplot(aes(x = z_scores)) +
  geom_histogram() +
  facet_grid(~name) +
  theme_classic()

h2 <- all_stand_df %>%
  ggplot(aes(x = theta_original)) +
  geom_histogram() +
  facet_grid(~name) +
  theme_classic()

h3 <- all_stand_df %>%
  ggplot(aes(x = theta_final)) +
  geom_histogram() +
  facet_grid(~name) +
  theme_classic()


# combine
(h1 | h2) /
  h3
```

| Distribution of Standardized Performance Scores Across Scoring Approaches |
|---------------------------------------------------------------------------|
| <img width="898" alt="Screenshot 2025-05-23 at 11 28 22 AM" src="https://github.com/user-attachments/assets/4d83b073-c8f4-4151-8d00-e695e02906f0" /> |

Above we see something very interesting, and that is how the distribution of scores between z-scores and theta values look. For z-scores, we see that most performance is around zero or slightly below it- additionally the distribution is highly skewed to the right, indicating a fewer percentage of this sample has extreme scores while most do not. This pretty accurate captures the distribution of 0's, 1's, and 2's in our raw data. The theta values on the other hand look much more normally distributed and their range is much more even between -2 and 3. 

```
# scatter 1: z_scores vs theta_original
p1 <- all_stand_df %>%
  ggplot(aes(x = z_scores, y = theta_original)) +
  geom_point() +
  labs(x = "Z-scores", y = "Theta (original)") +
  facet_grid(~name) +
  geom_smooth() + 
  theme_minimal()

# scatter 2: z_scores vs theta_final
p2 <- ggplot(all_stand_df, aes(x = z_scores, y = theta_final)) +
  geom_point() +
  labs(x = "Z-scores", y = "Theta (final)") +
  facet_grid(~name) +
  geom_smooth() + 
  theme_minimal()

# scatter 3: theta_original vs theta_final
p3 <- ggplot(all_stand_df, aes(x = theta_original, y = theta_final)) +
  geom_point() +
  labs(x = "Theta (original)", y = "Theta (final)") +
  facet_grid(~name) +
  geom_smooth() + 
  theme_minimal()

# combine
(p1 | p2) /
  p3
```

| Scatter Plots of Z-scores and Theta values |
|--------------------------------------------|
| <img width="991" alt="Screenshot 2025-05-23 at 11 32 24 AM" src="https://github.com/user-attachments/assets/72b71cd5-cca2-4f68-a991-0059b91173cb" /> |

So now when we look at the relationship between the z-scores and the theta values, we do see a lot of variation in their relationship. However, when comparing theta values to each other, it looks almost like a perfect correlation. I think there are two main takeaways from this graph- the first is (assuming that the theta values better capture performance than z-scores, which seems reasonable) that theta values drastically improved how to capture performance compared to z-scores. The next is that the original and final model, while the latter being significantly better at fitting the data, both capture theta values almost the same way. Thus the removal of items is better in terms of creating a more accurate assessment but overall the model is pretty robust in producing these values.  

## Conclusion
The final bi-factor multidimensional IRT model will be used in a separate R script to score the PSC-35 in our KBB study.
