## Brief Introduction into BVR EEG Files

BrainVision Recorder creates **3 files** after each recording. These are the:

- 0859_EC.eeg (contains EEG data)
- 0859_EO.vhdr (contains channel information like their location)
- 0859_EO.vmrk (contains marker information)

Additionally, these file names are also saved **within** the text files created (.vmrk and .vhdr files).

## Example: Renaming an EEG file

1. Identify the file names that were named incorrectly

| Incorrectly Named Files |
|-----------------------|
| <img width="583" alt="Screenshot 2025-03-11 at 3 44 02 PM" src="https://github.com/user-attachments/assets/12390e7c-3425-4cc4-b790-36ee556090f4" /> |

2. Change the names of all three files to the correct file name

| Corrected File Names (Outside) |
|--------------------------------|
| <img width="583" alt="Screenshot 2025-03-11 at 3 45 38 PM" src="https://github.com/user-attachments/assets/2fd4d95f-fbce-44ca-867b-aca77674e9aa" /> |


3. Open the `.VHDR` file. Change the file names there to match the file names on the outside

| `.VHDR ` (before; incorrect) | `.VHDR ` (after; corrected) |
|----------------|---------------|
|<img width="583" alt="Screenshot 2025-03-11 at 3 47 45 PM" src="https://github.com/user-attachments/assets/68743369-ab18-4af3-8eb7-d4281ac09b4a" /> | <img width="583" alt="Screenshot 2025-03-11 at 3 53 28 PM" src="https://github.com/user-attachments/assets/76f324e3-06c4-43f4-a031-a292b1c1d9d8" /> |


4. Open the `.VMRK` file. Change the file name there to match the file name on the outside

| `.VMRK ` (before; incorrect) | `.VMRK ` (after; corrected) |
|----------------|---------------|
| <img width="583" alt="Screenshot 2025-03-11 at 3 52 59 PM" src="https://github.com/user-attachments/assets/424eb487-9442-4bbe-9f97-3a84e1f59e3d" /> | <img width="583" alt="Screenshot 2025-03-11 at 3 52 38 PM" src="https://github.com/user-attachments/assets/fd0533ab-276c-4ca3-ad68-126f736f7a16" />|


