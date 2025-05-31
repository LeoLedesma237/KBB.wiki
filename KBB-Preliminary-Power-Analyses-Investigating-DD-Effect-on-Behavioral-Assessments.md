# Overview
This wikipage will outline the several power analyses implemented on models testing the effects of DD status on several behavioral assessments. This analysis used data up to May 31st, 2025. The assessments include:

1. The Zambian Achievement Test (ZAT)
2. The translated Vineland Adaptive Behavior Scales, Second Edition (Vineland-II)
3. Letter and Digit Span (LDS)
4. Pattern Reasoning (PR)
5. Triangles
6. BRIEF-2 Parent Form
 
# The Zambian Achievement Test (ZAT)

| Effect of DD on ZAT Composite Scores | Effect of DD on ZAT 4 Subtests | # of Households with Varying # of Children |
|--------------------------------------|--------------------------------|--------------------------------------------|
| <img width="709" alt="Screenshot 2025-05-31 at 5 22 42 AM" src="https://github.com/user-attachments/assets/f1060e6e-b5f7-40f1-a9fa-f7520e1e8922" /> | <img width="709" alt="Screenshot 2025-05-31 at 5 22 58 AM" src="https://github.com/user-attachments/assets/d1e0fac8-ce36-4320-bd0b-f1c80dd9cdbf" /> |  <img width="709" alt="Screenshot 2025-05-31 at 5 23 28 AM" src="https://github.com/user-attachments/assets/b7253af8-40f5-416a-b702-2c9e8aa2aa11" /> |

- There are [x] children with ZAT data from [x] households
- It appears that children with DD may have a lower mean ZAT composite score than nonDD
- The effect of DD on the composite score may be due to performance differences on P and RR
- Since only children between 7-18 are eligible for this assessment, there are more than 100 households that only have 1 child. This is important since this will weaken our power.

| Model with Covariates Output | Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|------------------------------|-----------------------|
| <img width="578" alt="Screenshot 2025-05-31 at 5 42 03 AM" src="https://github.com/user-attachments/assets/8d2538c2-d133-41fb-a693-64fa5d102504" /> | <img width="247" alt="Screenshot 2025-05-31 at 5 42 38 AM" src="https://github.com/user-attachments/assets/3d5ce891-2f8a-49de-8976-d1c4ad4ed98e" /> |  <img width="405" alt="Screenshot 2025-05-31 at 5 43 14 AM" src="https://github.com/user-attachments/assets/07d4a468-0110-4bbb-947b-2f97fa657ca3" /> |

- DD status was significant and had a negative effect on performance (slope = -10.753)
- The effect size of DD is very small (partial eta square = 0.02)
- The current power for DD status is 72%

| Simulated Sample Size and DD Effect Power | Simulated Sample Size and DD Effect Power Plot |
|-------------------------------------------|------------------------------------------------|
| <img width="353" alt="Screenshot 2025-05-31 at 5 47 03 AM" src="https://github.com/user-attachments/assets/0da032a1-5624-434b-9057-ba5157c39832" /> | <img width="670" alt="Screenshot 2025-05-31 at 5 47 27 AM" src="https://github.com/user-attachments/assets/9c92fa8e-7a69-4941-bd00-b6eca2ba4db6" /> |

- Looking at the table, we will need around ~ 430 households or ~ 800 children to have 80% power
- The plot shows around 420-430 households the fixed effect will have 80% power

**Conclusion**: We will need [x] children from [x] households to have 80% power for DD

# Vineland-II

| Effect of DD on Vineland-II Composite Scores | Effect of DD on Vineland 8 Subtests | # of Households with Varying # of Children |
|----------------------------------------------|-------------------------------------|--------------------------------------------|
| <img width="692" alt="Screenshot 2025-05-31 at 5 59 20 AM" src="https://github.com/user-attachments/assets/22a8af22-1abf-4b36-84f5-c5e5467e0be4" /> | <img width="692" alt="Screenshot 2025-05-31 at 5 59 49 AM" src="https://github.com/user-attachments/assets/2caaa382-8026-45fb-a697-6b2d72a78ec6" /> | <img width="692" alt="Screenshot 2025-05-31 at 6 00 12 AM" src="https://github.com/user-attachments/assets/19d03444-f030-41d7-ab9b-4f7055ff97ab" /> |

- There are [x] children with Vineland-II data from [x] households
- It appears that children with DD and noDD have similar Vineland composite scores
- Maybe there is an effect of DD for the Daily Living Skills subtests but unlikely
- Since children between 3-18 are eligible for this assessment, the great majority of households have 2 or 4 children as expected.

| Model with Covariates Output | Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|------------------------------|-----------------------|
| <img width="624" alt="Screenshot 2025-05-31 at 6 04 44 AM" src="https://github.com/user-attachments/assets/17009509-d14a-48dd-84ea-eec9793ee631" /> |  |  <img width="449" alt="Screenshot 2025-05-31 at 6 05 17 AM" src="https://github.com/user-attachments/assets/bec413b2-fd85-4e71-a8ea-dc6e3a1c205d" /> |

- DD status was significant and had a negative effect on performance (slope = -13.454)
- The effect size of DD is very small (partial eta square = x)
- The current power for DD status is 18%

| Simulated Sample Size and DD Effect Power | Simulated Sample Size and DD Effect Power Plot |
|-------------------------------------------|------------------------------------------------|
| <img width="402" alt="Screenshot 2025-05-31 at 6 07 20 AM" src="https://github.com/user-attachments/assets/649b6093-ecfb-4094-b84a-a18fa58107c7" />| <img width="664" alt="Screenshot 2025-05-31 at 6 07 46 AM" src="https://github.com/user-attachments/assets/2b1135db-b913-4e13-bde0-2d14eba25414" /> |

- Looking at the table, having data from 500 households or 1,132 children still puts us nowhere near 80%
- The plot shows power seems to plateau around 20%

**Conclusion**: Realistically we will not be able to collect a sample size large enough to have 80% power

# Letter and Digit Span (LDS)

| Effect of DD on LDS Composite Scores | Effect of DD on LDS 4 Subtests | # of Households with Varying # of Children |
|--------------------------------------|--------------------------------|--------------------------------------------|
| <img width="670" alt="Screenshot 2025-05-31 at 6 18 05 AM" src="https://github.com/user-attachments/assets/0dbfa0f8-b599-42b3-8e39-1497cac0df82" /> | <img width="697" alt="Screenshot 2025-05-31 at 6 18 26 AM" src="https://github.com/user-attachments/assets/bcc0ebdc-6e00-4b44-b23f-8ecd4ea02a4c" /> |  <img width="697" alt="Screenshot 2025-05-31 at 6 18 41 AM" src="https://github.com/user-attachments/assets/93189cc5-412a-48b4-8c08-96a2275fb91f" /> |

- There are [x] children with LDS data from [x] households
- It appears that children with DD and noDD have similar LDS composite scores
- There seems to be no effect of DD on any of the LDS subtests
- Since children between 3-18 are eligible for this assessment, the great majority of households have 2 or 4 children as expected.

| Model with Covariates Output | Unadjusted Effect Size of DD | DD Fixed Effect Power |
|------------------------------|------------------------------|-----------------------|
| <img width="610" alt="Screenshot 2025-05-31 at 6 22 43 AM" src="https://github.com/user-attachments/assets/715a466b-54ba-46ba-986c-3232e87d67b4" /> |   | <img width="393" alt="Screenshot 2025-05-31 at 6 23 26 AM" src="https://github.com/user-attachments/assets/860be958-4fb6-4515-948c-c42169acf578" /> |

- DD status was significant and had a negative effect on performance (slope = -1.2505)
- The effect size of DD is very small (partial eta square = x)
- The current power for DD status is 13%

| Simulated Sample Size and DD Effect Power | Simulated Sample Size and DD Effect Power Plot |
|-------------------------------------------|------------------------------------------------|
| <img width="375" alt="Screenshot 2025-05-31 at 6 24 37 AM" src="https://github.com/user-attachments/assets/2a332525-4104-49c0-b72a-636410b60ac6" /> | <img width="665" alt="Screenshot 2025-05-31 at 6 25 00 AM" src="https://github.com/user-attachments/assets/4d2ff6ab-b26e-4254-ada7-a0a91195de53" /> |

- Looking at the table, having data from 500 households or 1,145 children still puts us nowhere near 80%
- The plot shows power seems to plateau around 17%

**Conclusion**: Realistically we will not be able to collect a sample size large enough to have 80% power

# Pattern Reasoning (PR)
