# Overview

This wiki breaks down 'Scoring Function1' which is used to score the following tasks:

- Pattern Reasoning 
- Pediatric Symptom Checklist 
- Receptive Vocabulary 
- Triangles 
- LetterDigitSpan

## View the code
- [Scoring Function1](https://github.com/LeoLedesma237/KBB/blob/main/Scoring/scoring_functions/Scoring_FUNCTION1.R)

## Inputs

#### 1. dataframe
- A dataframe with **scored** items only (no IDs, demographics, or any other variables) must be specified as the first argument
- Scored items are variables with numeric values that can be added to calculate a performance score
- Each row must represent the data of one child

#### 2. Stop Rule
- A stop rule must be provided 
- This stop rule has two functions:
    - Sums the numeric values of items before the stop rule
    - Indicate if the stop rule was violated by testers

## Output
The scored dataframe is returned with the addition of the following variables:
- `StopRule_Num`: The stop rule number parameter used
- `CDK`: The number of 'child does not know' (CDK) for each row
- `NRG`: The number of 'no response given' (NRG) for each row
- `SR_Met`: Indicator of the stop rule being met (yes/no)
- `SR_items`: The number of items given **before** reaching the stop rule for each row
- `SR_Violated`: Indicator of the stop rule being violated ('Yes' = violated; 'No' = Not violated; '-' = Stop Rule Not Met)
- `NA_num`: The number of NA's **before** the stop rule for each row
- `Performance`: The sum of the values for each row **before** the stop rule- representing their raw score for the task. This converts 'CDK', 'NRG', and 'NAs' into 0's. 
