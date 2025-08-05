# Overview
Here we will briefly describe how we run welch's method on clean rsEEG data. This is the step that comes after the rsEEG data is cleaned. 

## Part 1: Setting up the Input and Output Directories
There are three pathways that need to be set to clean the dry-EEG data.

- Input Clean EEG pathway: Location to where the clean EEG data is saved (.set, .fdt)
- Output Power Values Struct: Location to where the outcome of processing the rsEEG data is aka power values (.mat)
- Output Channel, Hz, Power dataset: Location to where a dataset with channels, Hz, and power values are saved for plotting purposes (.txt)

All of these directories will be generated automatically by the script. All of these pathways will be located within MODIFIED_DS.

## Part 2: Specifying the parameters
This next section covers the additional parameters that are needed to run the custom function `extract_eeg_freqband_power_welchx()`. This really long named function is what runs welch's method on the clean rsEEG data and it saved all that information within a .mat file. It was done this way because this file type is like a list, containing vectors or datasets of different sizes within it. The saved structure is called (when loaded into MATLAB) 'current_awelchx'. It can be loaded into matlab by using the `load()` function. 

What we need to specify are:
- The frequency bands we want to calculate (their names)
- The range for the frequency bands that correspond with the names
- The pathway to where the clean dry-rsEEG data is
- The time window length in seconds (winsec)
- The percentage of overlap between time windows
- The pathway where we want to save the welch method structs
- The pathway where we want to save the dataset that contains information to generate plots

## Part 3: Creating the struct with Welch's Method Output
Below we see that this structure (one is created for each recording) contains an awful lot of information. The first three variables (not including 'filename') is what is saved separately to generate a plot, however it is still in this structure if that information wants to be used later. What is most important are the remaining fields (variables), which contain power values for different frequencies. 

**FB (fields)**: These fields contain the power values for delta, theta, alpha, beta across the frequencies (Hz) that make up these bands. That's why we can see that these fields have matrices since the x-axis is Hz and there are multiple power values across these Hz.
**abs (fields)**: This represents summing up the power values within frequency bands from the FB fields.
**avg (fields)**: This represents averaging the power values within frequency bands from the FB fields.
**rel (fields)**: This represents summing the power values within frequency bands from the FB fields, creating absolute power, and then dividing it by the sum of absolute power for all the frequency bands- thus generating proportions.

| current_awelchx |
|-----------------|
| <img width="359" height="392" alt="Screenshot 2025-08-05 at 2 53 11 AM" src="https://github.com/user-attachments/assets/9039f98f-af38-4c87-bdd9-63cea7025d0f" /> |

## Part 4: Channels, Hz, Power Dataset
As mention, an output of using the `extract_eeg_freqband_power_welchx()` function is that a .txt file is saved with channel, Hz, and power information. This text file is used in a later .R script to generate individual plots that show the power spectrum across Hz for all channels in the recordings. This is mostly for quality control purposes but good to have regardless. 