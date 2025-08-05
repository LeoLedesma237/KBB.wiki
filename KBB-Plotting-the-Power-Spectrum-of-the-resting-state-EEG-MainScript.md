# Overview
Here we will briefly discuss the quality control measure, which is to plot the rsEEG data- specifically for each individual for eyes open and closed, separately.

## Part 1: Setting Up Important Information
This part is tricky and that is because we want to create the plots in R. This gives us much more control over the plots and will become more important when we try to plot ERP data after removing incorrect trials. Anyway, we need to essentially **pass down** pathways specified within MATLAB into R, and that is what makes this difficult. There are several inputs that have to be addressed to get this code to work properly, this includes:

- The location to where your R software is saved 
- The location to where your R packages are saved 
