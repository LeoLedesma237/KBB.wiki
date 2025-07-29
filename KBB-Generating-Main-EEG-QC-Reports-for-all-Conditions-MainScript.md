# Overview
This wikipage will describe how the dry-EEG Quality Control (QC) Reports are generated for each of the four conditions.


## Brief Explanation
Using the custom made functions like `clean_dry_rseeg()` or `clean_dry_erp()` will automatically generate QC reports for each of the EEG files. These files are saved in their own respective directories, thus the first goal is to identify where these individual QC reports are located and save that as an input directory,

Next, we will need to create an output directory for the combined dry-EEG QC reports. We will use the custom functions `organizing_QC()` and `struct2log()` to create this excel file. Basically, the excel file with the QC reports contains two tabs. The first tab has an EEG QC report for each recording on a separate row. The second tab contains the exact information from 'DryEEGParameters.m'. Therefore, the researcher will always know exactly what cleaning parameters were used for all of the data

| Example of Tab 1 |
|------------------|
| <img width="1171" height="282" alt="Screenshot 2025-07-29 at 4 31 48 AM" src="https://github.com/user-attachments/assets/df8f2fe8-4770-43ac-a578-ca847c40b0dd" /> |


| Example of Tab 2 |
|------------------|
| <img width="416" height="644" alt="Screenshot 2025-07-29 at 4 32 30 AM" src="https://github.com/user-attachments/assets/c8d8fdaf-b4a8-4465-bdea-4d9780abd625" /> |
