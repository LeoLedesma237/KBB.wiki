# Overview
Here we will briefly discuss the quality control measure, which is to plot the rsEEG data- specifically for each individual for eyes open and closed, separately.

## Part 1: Setting Up Important Information
This part is tricky and that is because we want to create the plots in R. This gives us much more control over the plots and will become more important when we try to plot ERP data after removing incorrect trials. Anyway, we need to essentially **pass down** pathways specified within MATLAB into R, and that is what makes this difficult. There are several inputs that have to be addressed to get this code to work properly, some of them are:

- The location to where your R software is saved (executable files)
- The location to where your R packages are saved 
- The location to where the generated rsEEG power plots will be saved

## Part 2: System Command
This section is tricky, but literally what we are trying to do is to create a vector of strings, and we can do that with the `sprintf()` function. These strings however have a very specific purpose, and that is to run the .R script that already exists that has code to generate plots. Here are the inputs that we need to introduce into our vector of strings.

- The location of where the R software is saved (executable files)
- The location and name of what the .R script is that generates the plots
- The location to where your R packages are saved
- The location to where the datasets with channels, Hz, and power are saved (output from the Welch method custom function)
- The location to where the generated plots will be saved

Once this information is saved within the vector of strings, we can run that through the `system()` function. This is basically equivalent to running the code in Command Window, so basically this is how we can run an .R script through MATLAB because it uses the Command Window. All the arguments that we included after the .R script name is basically saved within R and can be used within the script- super cool.

Additionally, there is error control so if something goes wrong, an error message will let you know exactly what that is. 

## Part 3: Generating the Plots
Within the .R script there is a novel but important function named `commandArgs(trailingOnly = TRUE)`. This is used to retrieve command line arguments. Thus, the vector of strings that we specified and wrote into the Command Window through `system()` is able to be loaded within the global environment of the .R script.

One of these arguments is the location to save the generated plots. Here we will use the `unlink()` function to delete all previously generated .png files. This is to keep everything orderly, especially if we make changes to the parameters of cleaning the dry EEG. Next, one by one a dataset with channel, Hz, and power information is loaded into R and `ggplot()` is used to generate plots of the power spectrum. These are then saved one by one into the folder.

| Example of a Generated Plot |
|-----------------------------|
| <img width="743" height="652" alt="Screenshot 2025-08-05 at 3 36 27 AM" src="https://github.com/user-attachments/assets/46f4ecb3-0bc7-4453-8ed1-620e7140a3ee" /> |





