# Overview
Here we will layout detailed steps to correctly give children that meet criteria eligibility IDs.

- **Step 1**: Open 'MainScript_ScoringAndMatchingCFM.R'
- **Step 2**: Source 'MainScript_ImporatingAllDatafromKoboToolBoxandScoringIt.R'
    - Do this by running the first 23 lines of code
    - Wait for all behavioral assessments (including the CFM Screeners) to be scored by the code
- **Step 3**: Run the first 20 lines of code in 'MainScript_ScoringAndMatchingCFM.R' (this is to reset the working directory)
- **Step 4**: Run all the lines of code after the 'REST OF SCRIPT IS AUTOMATIC' message
- **Step 5**: Open 'Subjects_that_need_an_ID.xlsx' and 'Final_ID_Tracker.xlsx'
- **Step 6**: Carefully categorize children into 'Siblings', 'Half-Siblings', 'Cousins', 'Other'
- **Step 7**: Double check to make sure children were categorize correctly, afterwards confirm this by modifying the 'Overall.Summary' variable for each tab, update 'Date_Manually_Matched' variable, then save and close the excel. 
- **Step 8**: Rerun all the lines after 'REST OF SCRIPT IS AUTOMATIC' to produce updated 'Relatedness_ID' values saved within 'Copy_relatedness_ID_to_Final_ID_Tracker.xlsx'
- **Step 9**: "ctrl a" each tab in 'Copy_relatedness_ID_to_Final_ID_Tracker.xlsx' and paste it into 'Final_ID_Tracker.xlsx'
- **Step 10**: Copy and paste the newly matched siblings, half-siblings, and cousins into the 'MatchedIDs' then save and close the excel.
- **Step 11**: Rerun the lines after the 'REST OF SCRIPT IS AUTOMATIC' message to check for discrepancies (if so fix them)
- **Step 12**: Upload 'Final_ID_Tracker_send_to_A.xlsx' in TEAMS (rename the older version and move it into the Outdated folder)
- **Step 13**: Update ID Errors (if any)
 