# Overview

This following page is to slowly organize the pages dedicated to KBB related work.


# Protocols

- dry-EEG data collection protocol: [KBB Dry-EEG Data Collection Protocol](https://github.com/LeoLedesma237/KBB/wiki/KBB-Dry%E2%80%90EEG-Data-Collection-Protocol)
- KBB renaming EEG files: [KBB renaming EEG files](https://github.com/LeoLedesma237/KBB/wiki/KBB-renaming-EEG-files)
- Matching Siblings, Half-Siblings, and Cousins Protocol: [KBB Matching Children Protocol](https://github.com/LeoLedesma237/KBB/wiki/KBB-Matching-Children-Protocol)

---


<img width="1200" alt="Screenshot 2024-09-24 at 1 00 58 AM" src="https://github.com/user-attachments/assets/eced5ed8-fd57-478c-aa35-0403bdd30873">


---

- Most behavioral data is collected through tablets and then uploaded to KoboToolBox (cloud)
- An R script downloads the data directly from KoboToolBox to a TIMES server
- These data are then scored/preprocessed, however, some data require manual inspection (screener data)
- The following behavioral data are **not** available through KoboToolBox:
    - Auditory Attention
    - Response Set
    - Narrative Task
- Receptive Vocabulary is in KoboToolBox, but is unable to be downloaded automatically due to conflicting versions in the questionnaire
- Physical Data is also in KoboToolBox, but is unable to be downloaded automatically as well. 
- EEG and Genetic data are not saved on KoboToolBox

# Part 1: Main Scripts (Screener + Behavioral)
There are **four main scripts** used to organize, process and score screener and behavioral data in the KBB project. These are the following:
1. `MainScript_ImportingAllDatafromKoboToolBoxandScoringIt.R`: Here we able to use code to go into KoboToolBox and extract screener and behavioral data that were collected on tablets from testers out on the field. As long as the tester uploads the data they collected to the website, we should be able to access and extract it. Once saved within the R Global Environment as a dataset, we can save the raw data locally on the TIMES sever and call for other functions that score each of the behavioral data separately. The processed (cleaned) and scored datasets are also saved on the TIMES sever.  
2. `MainScript_ScoringAndMatchigCFM.R`: This script is used to identify children that were screened that are eligible to participate in the study. This script is partially automatic, meaning that the pair matching of children who are eligible and giving IDs is all done manually but relies partly on code. Eligible pairs are given an ID and saved on a separate excel file. 
3. `MainScript_CreatingMasterSheetofScoredAssessments.R`: This script loads in all scored behavioral files that were saved separately and combines them into one dataset called 'full_dataxlsx'  
4. `MainScript_GeneratingChildIndividualizedReports.R`: This is a for loop that automatically generates an individualized report using code within an Rmarkdown file for child IDs specified within an excel file. 

# Screening

This section covers all of the scripts used to get through the screening scoring process. The **WorkFlow Part 2** script calls several of the scripts above, thus you can start at that code and go from there. 


- A general summary of the scripts below and what they are doing:

- In depth CFM2-4 and Birbeck Epilepsy Scoring: [KBB CFM2-4 and Birbeck Scoring](https://github.com/LeoLedesma237/KBB/wiki/KBB-CFM2%E2%80%904-and-Birbeck-Epilepsy-Scoring)

- In depth CFM5-17 and Birbeck Epilepsy Scoring: [KBB CFM5-17 and Birbeck Scoring](https://github.com/LeoLedesma237/KBB/wiki/KBB-CFM5%E2%80%9017-and-Birbeck-Epilepsy-Scoring)

- In depth CFM2-4 and CFM5-17 cleaning before matching: [KBB CFM2-4 and CFM5-17 DD Data WorkFlow Part 1](https://github.com/LeoLedesma237/KBB/wiki/KBB-CFM2%E2%80%904-and-CFM5%E2%80%9017-DD-Data-Work%E2%80%90Flow-Part-1)

- Fuzzy Matching HOH IDs for quality control purposes: [KBB Fuzzy Matching HOH IDs](https://github.com/LeoLedesma237/KBB/wiki/KBB-Fuzzy-Matching-HOH-IDs)

- Manually matching procedure: [KBB CFM2-4 and CFM5-17 Matching WorkFlow Part 2](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CFM2%E2%80%904-and-CFM5%E2%80%9017-Matching-Work%E2%80%90Flow-Part-2)

- Incorrect Tester Error: [KBB Screener Tester Error](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Screener-Tester-Error)


# Scoring Functions

- Overview of Scoring Function1 [KBB Scoring Function1](https://github.com/LeoLedesma237/KBB/wiki/KBB-Scoring-Function1)



# Behavioral Measures:

- Scoring Pattern Reasoning: [KBB Scoring Pattern Reasoning](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Scoring-Pattern-Reasoning)



# Physical Data

- Scoring Physical Data: [Physical Data Scoring](https://github.com/LeoLedesma237/LeoWebsite/wiki/Physical-Data-Scoring)


# Resting State

- To learn an overview of rsEEG [KBB Resting-state EEG](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Resting%E2%80%90state-EEG)

# Mismatch Negativity (MMN)

- To learn an overview of the MMN [KBB MMN](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN)

- To lean more in depth about the creation of the MMN [KBB MMN (In depth)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN-(In-depth))

- To learn about the trigger codes used for the MMN [KBB MMN Triggers (PsychoPy)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN-Triggers-(PsychoPy))

# Continuous Performance Task (CPT)

- To learn an overview of the CPT [KBB CPT](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CPT)

- To lean more in depth about the creation of the CPT [KBB CPT (In depth)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CPT-(In-depth))

- To learn about the trigger codes used for the CPT [KBB CPT Triggers (PsychoPy)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CPT-Triggers-(PsychoPy))

# Final Trigger Codes (MMN & CPT in Zambia)

- The MMN & CPT trigger code used in Zambia [KBB MMN & CPT Triggers used in Zambia](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN-&-CPT-Triggers-used-in-Zambia)

# Neuroimaging Pilot

## Resting-state EEG (Eyes Open and Closed)

- Preprocessing resting-state EEG data: [KBB rsEEG Preprocessing (Manually)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-rsEEG-Preprocessing-(Manually))

- Running FFT on the clean rsEEG data: [KBB rsEEG FFT](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-rsEEG-FFT)

- Visualizing the rsEEG power spectrum: [KBB rsEEG Power Spectrum](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-rsEEG-Power-Spectrum)

## Mismatch Negativity (MMN)

- Preprocessing MMN EEG data: [KBB MMN Preprocessing (Manually)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN-Preprocessing-(Manually))

- Developing the MMN ERPs: [KBB Developing MMN ERPs](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Developing-MMN-ERPs)

- Visualizing the MMN in R: [KBB Visualizing the MMN](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Visualizing-the-MMN) 


# Full KBB Dry EEG Cleaning and Processing

The following links cover the sections or chunks of code that are present in the main script that cleans and processes the EEG data for the KBB project. 
- **Part 1:** Cleaning the resting-state EEG data: [KBB Cleaning resting state EEG MainScript](https://github.com/LeoLedesma237/KBB/wiki/KBB-Cleaning-resting-state-EEG-MainScript)
- **Part 2:** Running Welch's method to Process the rsEEG: [KBB Running Welch's Method on resting state EEG MainScript](https://github.com/LeoLedesma237/KBB/wiki/KBB-Running-Welch's-Method-on-resting-state-EEG-MainScript)
- **Part 3:** Plotting Power Spectrum of the rsEEG: [KBB Plotting the Power Spectrum of the resting state EEG MainScript](https://github.com/LeoLedesma237/KBB/wiki/KBB-Plotting-the-Power-Spectrum-of-the-resting-state-EEG-MainScript) 


- Cleaning the MMN and CPT EEG data: [KBB Cleaning the MMN and CPT EEG Data MainScript](https://github.com/LeoLedesma237/KBB/wiki/KBB-Cleaning-the-MMN-and-CPT-EEG-Data-MainScript)
- Generating comprehensive EEG QC reports for EEG condition (eyes-open, eyes-closed, MMN, CPT): [KBB Generating Main EEG QC Reports for all Conditions MainScript](https://github.com/LeoLedesma237/KBB/wiki/KBB-Generating-Main-EEG-QC-Reports-for-all-Conditions-MainScript)

# Identifying EEG Sample

- This is the first attempt to identify who from our recruited subjects is eligible for dry-EEG: [KBB dry-EEG Sample Redesign](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-dry%E2%80%90EEG-Sample-Redesign)


# Creating the Parent Reports

- This is a guide for how the parent reports are constructed: [KBB Parent Reports Outlined](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Parent-Reports-Outlined)
- Pipeline for scoring tasks listed in the parent report: [KBB Assessment Scoring Pipeline and Justification](https://github.com/LeoLedesma237/KBB/wiki/KBB-Assessment-Scoring-Pipeline-and-Justification)
- Using IRT to produce theta values for the pediatric symptom checklist: [KBB Using IRT to Score the PSC-35](https://github.com/LeoLedesma237/KBB/wiki/KBB-Using-IRT-to-Score-the-PSC%E2%80%9035)
- Using IRT to produce theta values for the child behavior checklist 3-6: [KBB Using IRT to Score the CBC3-6](https://github.com/LeoLedesma237/KBB/wiki/KBB-Using-IRT-to-Score-the-CBC3%E2%80%906)
- Using IRT to produce theta values for the child behavior checklist 6-18: [KBB Using IRT to Score the CBC6-18](https://github.com/LeoLedesma237/KBB/wiki/KBB-Using-IRT-to-Score-the-CBC6%E2%80%9018)

# Psychometric Properties of Assessments
Many of these pages will directly relate to the creation of the parent reports
- Background information on the PSC-17 and the CFA techniques used: [KBB Background Information on PSC-17 CFA](https://github.com/LeoLedesma237/KBB/wiki/KBB-Background-Information-on-PSC%E2%80%9017-CFA)
- Categorical CFA of the PSC data: [KBB categorical CFA of PSC](https://github.com/LeoLedesma237/KBB/wiki/KBB-categorical-CFA-of-PSC)
- Categorical CFA of the CBCL1.5-6 and CBCL6-18: [KBB categorical CFA results of both CBCLs](https://github.com/LeoLedesma237/KBB/wiki/KBB-categorical-CFA-results-of-both-CBCLs)

# Home Environment Preliminary Analysis
- Here is a preliminary analysis of the Home Environment Questionnaire: [KBB Home Environment Questionnaire Preliminary Descriptives](https://github.com/LeoLedesma237/KBB/wiki/KBB-Home-Environment-Questionnaire-Preliminary-Descriptives)


# Behavioral Data Power Analyses
- This section will be used to detail power analyses used on certain assessments to see if we should still collect on them or not: [KBB Preliminary Power Analyses Investigating DD Effect on Behavioral Assessments](https://github.com/LeoLedesma237/KBB/wiki/KBB-Preliminary-Power-Analyses-Investigating-DD-Effect-on-Behavioral-Assessments)

# Analyses

- Different types of CFM data analyses: [KBB Analyzing CFM data](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Analyzing-CFM-data)