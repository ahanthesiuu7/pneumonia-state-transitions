# Clinical state transitions in pneumonia from routinely collected ICU data

Do changes, variability and interactions of routine measurements add to current values when predicting deterioration in adults with pneumonia in intensive care?

- **Outcome:** first invasive ventilation, vasopressor or death within 24 h, predicted every 4 h
- **Models:** M1 current values; M2 adds change and slope; M3 adds variability; M4 adds pairwise interactions
- **Primary comparison:** explainable boosting machine, M4 minus M1, AUPRC, MIMIC-IV later-period test
- **External validation:** eICU-CRD 2.0, and NWICU 0.1.0 with a reduced model

## Main results (corrected analysis)

| Data | Patients | M4 minus M1 AUPRC (95% CI) | M4 minus M1 AUROC (95% CI) |
|---|---|---|---|
| MIMIC-IV development, cross-validation | 5,453 | +0.027 (0.018, 0.036) | +0.015 (0.010, 0.020) |
| MIMIC-IV test (primary) | 789 | +0.008 (-0.013, 0.028) | +0.003 (-0.009, 0.016) |
| eICU | 7,367 | -0.002 (-0.010, 0.005) | +0.009 (0.003, 0.015) |
| NWICU, reduced model | 1,304 | +0.013 (-0.003, 0.030) | +0.038 (0.023, 0.052) |

The primary comparison was not statistically significant.

### Secondary outcome: the same events or a move to high-level oxygen support

| Data | Patients | M4 minus M1 AUPRC (95% CI) |
|---|---|---|
| MIMIC-IV test | 656 | +0.050 (0.031, 0.069) |
| eICU, 25 hospitals with oxygen support recorded at 70% or more of prediction times | 1,826 | +0.026 (0.015, 0.037) |

The eICU protocol was locked before prediction, but the idea came from the MIMIC-IV test result. For the original outcome in the same eICU rows there was no gain (-0.002; -0.010, 0.005). Without trends and variability of oxygen flow and FiO2, the gain was +0.001 (-0.019, 0.026) in MIMIC-IV and +0.016 (0.003, 0.029) in eICU.

## Which notebook makes which result

| Paper item | Notebook |
|---|---|
| Fig. 1, participant flow | 04, 05, 06, 03 |
| Fig. 2 and Table S4, added value | 05, 03, 07, 08 |
| Fig. 3 and Table 5, vital signs before an event | 05, 03 |
| Fig. 4, state transitions | 05 |
| Tables 2 and 3, Tables S2, S3, S5 and S6 | 05, 03 |
| Table 4, secondary outcome | 05, 07, 08 |
| Fig. S1, alerts, lead time and outcome components | 09 |

## Data

No data are included. MIMIC-IV 3.1, eICU-CRD 2.0 and NWICU 0.1.0 need credentialed access from [PhysioNet](https://physionet.org). Do not commit or share patient-level files, model caches or notebook outputs that show patient rows.

Expected folders inside the base folder (`BASE` in each notebook, or the `PNA_BASE` / `PNA_SRC` environment variable): `pnet.mimic -iv/`, `eicu/`, `nwicu/`.

## Run order

Python 3.13 on Google Colab, CPU with high memory.

1. `01_Data_Build.ipynb`: builds the MIMIC-IV and eICU cohorts and features, and tunes the models in development patients
2. `02_Original_Analysis.ipynb`: the analysis before the corrections, kept so the change can be traced
3. `03_NWICU_Validation.ipynb`: locks the NWICU protocol, builds its features and tests the reduced model
4. `04_Corrected_Main_Analysis.ipynb`: applies the two corrections below and repeats the primary analysis
5. `05_Corrected_All_Analyses.ipynb`: repeats every other analysis on corrected data; **use these results**
6. `06_eICU_Flow_Count.ipynb`: counts eICU exclusions by reason
7. `07_Oxygen_Outcome_eICU.ipynb`: locked eICU test of the secondary outcome
8. `08_Oxygen_Checks.ipynb`: two checks of that result. The locked protocol says "first" high-level support, but its code also counted returns to it; check S1 removes them
9. `09_Reviewer_Checks.ipynb`: stricter oxygen outcomes, outcome components, alerts, lead time, calibration and decision curves. **Results pending**

## Corrections

Notebooks 01 to 03 keep the original definitions, so the change can be traced. Two errors were found after the test results had been seen:

1. **Vasopressors:** only phenylephrine item 221749 was used. Items 229630, 229631 and 229632, and epinephrine item 229617, were added.
2. **Arterial oxygen:** item 50821 included venous and mixed samples. Only samples labelled arterial are now used.

The rule that the corrected result is primary, whatever it showed, was written before the rerun. Hyperparameters were not changed. The primary difference moved from +0.018 (-0.005, 0.041) to +0.008 (-0.013, 0.028).
