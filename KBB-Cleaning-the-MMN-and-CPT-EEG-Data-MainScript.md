# Overview
This wikipage is going to detail the code that is involved in cleaning the MMN and CPT EEG data for the KBB project. This is EEG data that we plan to use to investigate event related potentials (ERPs). We will cover the different functions that are involved, parameters that have been set (subject to change to take with caution) and pathways that are used to organized the data.

## Part 1: Setting up 'DryEEGParameters.m'
Within the 'Preprocessing' folder for the Github code, there is a matlab filed named 'DryEEGParameters.m'. This script essentially will create a structure labeled **preprocParams**, which will contain different thresholds or settings that will be incorporated as arguments to EEG cleaning functions. The arguments are organized by the order of how the EEG data is cleaned. For example, for filtering, the researcher can set a band pass filter between 1-30 Hz by writing these values into 'preproceParams.filt.low = 1' and 'preprocParams.filt.high = 30'. There are many more arguments for bad channel detection, ASR, re-referencing, downsampling, ICA, and IC Label. View this file to know exactly how the EEG data was cleaned. Additionally for ERP data there is a section where marker names within the EEG data can be specified. 

To view these parameters visit: [dryEEGParameters.m](https://github.com/LeoLedesma237/KBB/blob/main/Preprocessing/DryEEGParameters.m)

## Part 2: Setting up the Input and Output Directories
There are three pathways that need to be set to clean the dry-EEG data.
1. Input Raw EEG pathway: Location to where the raw EEG data is saved (.eeg, .vmrk, .vhdr)
2. Output Cleaned EEG pathway: Location to where the cleaned EEG data is saved (.set, .fdt) 
3. Output Cleaned EEG QC pathway: Location to where the individual QC reports for the EEG data are saved (.csv)

All of this information is saved within 'KBB > Data', where we have REPORTS, RAW_DATA, MODIFIED_DS, and FINAL_DS. The rsEEG data is saved within their own condition folders (ex: 01_Eyes_Open_Inscapes, 02_Eyes_Closed) in all of the folders previously mentioned. There is a difference for the MODIFIED_DS folder, here the cleaned rsEEG data is saved within a nested folder named '01_Cleaned_EEG_Data'. This was done because more EEG information files also need to be saved in 'MODIFIED_DS' and it's nice to have things organized.

**Example of the current directories (code snippet)**
```
ERPDestiation = {'03_MMN_Inscapes\', '04_CPT_Inscapes\'};

% Set up pathways 
EEG_Pathway = append(KBB, 'KBB\Data\RAW_DATA\', ERPDestiation{ii});
EEG_save_path = append(KBB, 'KBB\Data\MODIFIED_DS\', ERPDestiation{ii},'01_Cleaned_EEG_Data\');
EEG_csv_save_path = append(KBB, 'KBB\Data\REPORTS\', ERPDestiation{ii});
``` 

## Part 3: Filtering out Bad Names
Custom functions were created to load in all the EEG file names from a directory (`load_EEG_names()`) and to separate correctly named EEG files from those that were incorrectly named (`filter_bad_EEG_names()`). If at least one file was named incorrectly then a message will be present indicating that. If all files were named correctly then the message 'All files were named correctly' will be printed. Only correctly named EEG files will be cleaned. This is to prevent debugging issues with the cleaning dry EEG script, which is comprehensive and complicated. 

## Part 4: Cleaning the ERP EEG data
Cleaning the ERP EEG data was done through a custom function named `clean_dry_erp()`. This function is nearly identical to the function that was developed to clean resting-state EEG data (`clean_dry_rseeg()`). The biggest distinction is that the ERP function takes in arguments related to marker information, which are present down below (This is from 'DryEEGParameters.m'):

```
preprocParams.markerNames = {'S  1',  'S  2', 'S  3', 'S  4'};
preprocParams.markerLatThresh = 1000;
preprocParams.baselineLat = 100; % The very first marker type!
preprocParams.postStiLat = 900; % The very last marker type!
```

Essentially the information above is used within `clean_dry_erp()` for a custom functions labeled `keep_marker_EEG_segments()`. This latter function basically removes the EEG data that **do not contain markers**. This is important since EEG QC reports should describe the EEG data that contains marker information and not the EEG data recording during breaks or in between tasks!

This function (as of right now) requires several inputs to work such as:
1. EEG file names without the pathway
2. Input Raw EEG pathway:
3. Output Cleaned EEG pathway:
4. Output Cleaned EEG QC pathway: 
5. The 'DryEEGParameters.m' set (must have the marker information correctly specified)
6. The batch size (how many files can it run through parallel processing)

Basically, this script parallel processes EEG data in manageable chunks and does the following (This may be slightly off so make sure to check the code inside this custom function):
1. Load in the EEG data
2. Converts the EEG data into double (doubling the data)
3. Obtain the date the recording was collected on
4. Keep only the EEG segments with marker information within them
5. Count the number of trials present for the remaining EEG recording
4. Band-Pass filter
5. Average amplitude range (before cleaning)
6. Bad channel detection and interpolation
7. Artifact Subspace Reconstruction (ASR)
8. Re-referencing
9. Downsampling
10. ICA
11. IC Label & Component Classification
12. Ranking after data cleaning
13. Average amplitude range (after cleaning)
14. Saving the cleaned EEG data
15. Saving the cleaned EEG data QC report

Additionally the saving of the QC report is possible because a struct labeled 'result' is created in each iteration that keeps track of QC reports after each cleaning function within `clean_dry_rseeg()` is used. Lastly, there is a `try` and `catch` chunk of code that basically functions as an if and else statement. This chunk is awesome because if any error occurs within an iteration, the messaged is logged within the QC report and it prevents the par for loop from crashing. 