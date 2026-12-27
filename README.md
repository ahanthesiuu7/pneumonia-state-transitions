# Clinical state transitions in pneumonia from routinely collected ICU data

Do changes, variability and interactions of routine measurements add to current values when predicting deterioration in adults with pneumonia in intensive care?

- **Outcome:** first invasive ventilation, vasopressor or death within 24 h, predicted every 4 h
- **Models:** M1 current values; M2 adds change and slope; M3 adds variability; M4 adds pairwise interactions
- **Primary comparison:** explainable boosting machine, M4 minus M1, AUPRC, MIMIC-IV later-period test
- **External validation:** eICU-CRD 2.0, and NWICU 0.1.0 with a reduced model

## Main results

| Data | Patients | M4 minus M1 AUPRC (95% CI) |
|---|---|---|
| MIMIC-IV development, cross-validation | 5,453 | +0.024 (0.015, 0.033) |
| MIMIC-IV test (primary) | 789 | +0.004 (-0.017, 0.024) |
| eICU | 7,367 | -0.001 (-0.008, 0.006) |
| NWICU, reduced model | 1,304 | +0.013 (-0.003, 0.030) |

The primary comparison was not statistically significant.

**Secondary outcome** (the same events or a move to high-level oxygen support): +0.003 (-0.019, 0.027) in the MIMIC-IV test and +0.025 (0.012, 0.038) in 25 eICU hospitals. Three stricter definitions are in notebook 10. Gains under those definitions were not clear without oxygen trends.

**Exploratory:** models trained on MIMIC-IV and eICU together gave +0.015 (0.009, 0.021) in eICU hospitals left out of training (notebook 11). With only bedside measurements every 8 hours, the difference was +0.021 (0.008, 0.036) in the MIMIC-IV test, +0.012 (0.006, 0.018) in eICU and +0.002 (-0.009, 0.013) in NWICU, so the pre-set rule for a gain (both external databases) was not met (notebook 13).

## Notebooks, in run order

Python on Google Colab, CPU with high memory. **Notebooks 10, 11 and 13 give the results used in the paper.** Notebooks 02 to 09 are kept so that every correction can be traced; their numbers are superseded, except for NWICU (03) and the exclusion counts (06).

| Notebook | What it does |
|---|---|
| 01_Data_Build | Builds the MIMIC-IV and eICU cohorts and features, and tunes the models in development patients |
| 02_Original_Analysis | Analysis before any correction |
| 03_NWICU_Validation | Locks the NWICU protocol, builds its features and tests the reduced model |
| 04_Corrected_Main_Analysis | First correction (vasopressors and arterial pO2), primary analysis |
| 05_Corrected_All_Analyses | First correction, all other analyses |
| 06_eICU_Flow_Count | Counts eICU exclusions by reason |
| 07_Oxygen_Outcome_eICU | Locked eICU test of the secondary outcome |
| 08_Oxygen_Checks | Two checks of that result |
| 09_Reviewer_Checks | Stricter oxygen outcomes, alerts, lead time, calibration, decision curves |
| **10_Device_Correction_Final_Results** | Second correction (oxygen device names); repeats all analyses |
| **11_Groups_Transitions_Combined_Training** | Patient groups, state transitions in eICU, training on combined databases |
| 12_Export_Final_Model | Writes the score tables of the final model |
| **13_Bedside_Measurements_Ward_Frequency** | Bedside measurements only, every 1, 4, 8 or 12 hours, in all three databases |

## Corrections

Three errors were found after test results had been seen:

1. **Vasopressors:** only phenylephrine item 221749 was used. Items 229630, 229631 and 229632, and epinephrine item 229617, were added.
2. **Arterial oxygen:** item 50821 included venous and mixed samples. Only samples labelled arterial are now used.
3. **Oxygen devices:** the MIMIC-IV names of BiPAP and CPAP masks end in a space and were counted as low-flow oxygen. Some eICU spellings were also missed.

Before each rerun, the rule was written down that the corrected result would be used whatever it showed. Hyperparameters were not changed. The primary difference moved from +0.018 (-0.005, 0.041) to +0.008 (-0.013, 0.028) and then to +0.004 (-0.017, 0.024).

## Data and model

No data and no fitted models are included. MIMIC-IV 3.1, eICU-CRD 2.0 and NWICU 0.1.0 need credentialed access from [PhysioNet](https://physionet.org). PhysioNet asks that datasets and models derived from MIMIC-IV be treated as sensitive and shared only through PhysioNet under the same agreement as the source data. Do not commit patient-level files, model caches, exported model tables or notebook outputs that show patient rows.

Expected folders inside the base folder (`BASE` in each notebook, or the `PNA_BASE` / `PNA_SRC` environment variable): `pnet.mimic -iv/`, `eicu/`, `nwicu/`.
