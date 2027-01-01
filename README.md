# Clinical state transitions in pneumonia from routinely collected ICU data

Do changes, variability and interactions of routine measurements add to current values when predicting deterioration in adults with pneumonia in intensive care?

- **Outcome:** first invasive ventilation, vasopressor or death within 24 h, predicted every 4 h
- **Models:** M1 current values; M2 adds change and slope; M3 adds variability; M4 adds pairwise interactions
- **Primary comparison:** explainable boosting machine, M4 minus M1, AUPRC, MIMIC-IV later-period test
- **External validation:** eICU-CRD 2.0, and NWICU 0.1.0 with a reduced model

## Main results

| Data | Patients | M4 minus M1 AUPRC (95% CI) |
|---|---|---|
| MIMIC-IV development, cross-validation | 5,402 | +0.021 (0.013, 0.029) |
| MIMIC-IV test (primary) | 754 | +0.017 (-0.002, 0.039) |
| MIMIC-IV test, average of ten seeds | 754 | +0.012 (-0.007, 0.033) |
| eICU | 7,273 | -0.002 (-0.008, 0.005) |
| NWICU, reduced model (supportive only) | 1,304 | +0.011 (-0.004, 0.028) |

The primary comparison was not statistically significant. The seed of the main analysis gave the highest of ten test estimates. Change and variability without interactions (M3 minus M1) gave +0.009 (-0.009, 0.027) in the MIMIC-IV test and +0.003 (-0.003, 0.008) in eICU. The step from M3 to M4 (interactions and a larger leaf size) raised AUPRC in the MIMIC-IV test (Holm-corrected p = 0.044) and lowered it in eICU (p = 0.025).

**Secondary outcome** (the same events or a move to high-level oxygen support): +0.001 (-0.019, 0.026) in the MIMIC-IV test and +0.026 (0.014, 0.039) in 25 eICU hospitals.

**Exploratory:**

- Vasopressor alone: +0.025 (0.015, 0.036) in eICU and +0.002 (-0.002, 0.010) in the MIMIC-IV test, which had 28 such patients. The rule for a gain (both datasets) was not met.
- Trends in SpO2/FiO2 and ROX: +0.006 (-0.001, 0.013) in the MIMIC-IV test and -0.001 (-0.003, 0.002) in eICU.
- Models trained on MIMIC-IV and eICU together: +0.012 (0.005, 0.018) in eICU hospitals left out of training.
- Bedside measurements only, every 8 hours: +0.018 (0.005, 0.035) in the MIMIC-IV test, +0.011 (0.005, 0.017) in eICU and +0.004 (-0.007, 0.015) in NWICU. The rule for a gain (both external databases) was not met.
- Transformer, history against current values only: +0.015 (0.002, 0.029) in the MIMIC-IV test and -0.004 (-0.008, -0.0003) in eICU.
- Events more than 6 hours away: +0.011 (-0.007, 0.028) in the MIMIC-IV test and -0.002 (-0.007, 0.003) in eICU. The rule for a gain (both datasets) was not met at any lead time.
- With recording features (how often values were recorded) in both models: +0.009 (-0.011, 0.028) in the MIMIC-IV test and -0.001 (-0.007, 0.005) in eICU.
- With the contribution of missing values set to 0: +0.006 (-0.011, 0.024) in the MIMIC-IV test and +0.007 (0.001, 0.013) in eICU. The rule was not met. The gain itself became larger in eICU, by 0.008 (0.003, 0.015), and smaller in cross-validation, by 0.010 (0.005, 0.016).

## Notebooks, in run order

Python on Google Colab, CPU with high memory. **Notebooks 21 and 22 give the main results used in the paper; notebooks 20 and 23 to 27 add checks on the same corrected data.** They repeat the analyses of notebooks 02 to 18 on the corrected data written by notebook 20. Notebook 20 also gives two sensitivity analyses and the vasopressor check without the eICU treatment list. The earlier notebooks are kept so that every correction can be traced; their numbers are superseded, except for the audit counts (19) and the eICU exclusion counts (06). After notebook 20, the eICU count of events in the first 4 hours is 94 higher than in notebook 06.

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
| 10_Device_Correction_Final_Results | Second correction (oxygen device names); repeats all analyses |
| 11_Groups_Transitions_Combined_Training | Patient groups, state transitions in eICU, training on combined databases |
| 12_Export_Final_Model | Writes the score tables of the final model |
| 13_Bedside_Measurements_Ward_Frequency | Bedside measurements only, every 1, 4, 8 or 12 hours, in all three databases |
| 14_Later_Times_COVID_Comorbidities | Prediction times from 12 h, missing trend features, excluded patients, COVID-19, models without comorbidities |
| 15_eICU_Without_PreICU_Values | eICU tested again without bedside values from before ICU admission |
| 16_Final_Checks | Trends separated from interactions, ten random seeds, a gap before the event, antibiotics from hospital prescriptions. Plan in `protocols/` |
| 17_Oxygen_Trends_and_Severity | Trends in SpO2/FiO2 and ROX, ventilation and vasopressors as separate outcomes, CURB-65, severity table. Plan in `protocols/` |
| 18_Last_Checks | Checks of the vasopressor gain, NWICU data checks, one Transformer. Plan in `protocols/` |
| 19_Data_Audit | Step-by-step audit of the data and labels, counts only |
| **20_Correction** | Corrects event times and change features (errors 4 and 5), and tests the main outcome again. Plan in `protocols/` |
| **21_Full_Run_Part_1** | All analyses again on the corrected data, part 1. Plan in `protocols/` |
| **22_Full_Run_Part_2** | Part 2 |
| 23_Definition_Check | Counts for event times set by tube items or ventilator settings, NWICU times of death, trends without interactions, p-values from more resamples. No model is trained. Plan in `protocols/` |
| 24_NWICU_Ventilation_Check | First check for missed ventilation events in NWICU. It looked for too few items (2.6% of patients without a ventilation order) |
| 25_NWICU_Ventilation_Check_2 | Second version with all matching orders and laboratory items (18.7%). By the rule set beforehand, NWICU is supportive evidence only. Plans in `protocols/` |
| 26_Lead_Time_and_Recording | Performance at least 2, 6, 12 and 24 hours before the event; recording features and missing values in the models. Plan in `protocols/` |
| 27_Gain_Change_Check | Interval for the change in the gain when the contribution of missing values is set to 0. No model is trained. Plan in `protocols/` |

## Where each table and figure comes from

The notebooks print the numbers to `RESULTS*.txt`. Tables were filled from these files. Figures 1, 2 and 4 and Figs. S3, S5, S6 and S7 were drawn again from the printed numbers; the drawing scripts are not in this repository.

| In the paper | Notebook |
|---|---|
| Table 1 | Definitions of the feature sets; no results |
| Fig. 1 | 20, 21 (eICU exclusion reasons: 06) |
| Table 2, Tables S22, S23 | 22 |
| Table 3, Fig. 2 | 21, 22 (ten seeds), 23 (p-values, M3 minus M1) |
| Table 4 | 22 |
| Table 5, Fig. 3 | 21 |
| Fig. 4 | 21 |
| Tables S3, S5, S6, S10 to S14, S17; Figs. S1, S4 | 21 |
| Table S4, Fig. S6 | 20, 21, 22 |
| Tables S7 to S9, S15, S18 to S21; Figs. S2, S3, S5 | 22 |
| Table S24 | 20, 21 |
| Table S25 | 20, 22 |
| Table S26 | 22 |
| Table S27 | 25 |
| Tables S28 to S30, Fig. S7 | 26 |
| Table S31 | 26, 27 |

Tables S1, S2 and S16 are a checklist, settings and a self-assessment.

## Corrections

Five errors were found after test results had been seen:

1. **Vasopressors:** only phenylephrine item 221749 was used. Items 229630, 229631 and 229632, and epinephrine item 229617, were added.
2. **Arterial oxygen:** item 50821 included venous and mixed samples. Only samples labelled arterial are now used.
3. **Oxygen devices:** the MIMIC-IV names of BiPAP and CPAP masks end in a space and were counted as low-flow oxygen. Some eICU spellings were also missed.
4. **Event times:** in some patients, a breathing tube item or set tidal volume was charted before the recorded event. The first event is now the earliest of these. Such a sign came before the recorded event in 317 MIMIC-IV patients (17.1%) and 106 eICU patients (6.1%), and was the only sign of ventilation in 52 and 77 others. NWICU has no tube items, so this could not be checked there. Some patients were dated only by a ventilator setting, which can also be charted during non-invasive ventilation; notebook 23 counts them and tests the result without them. In notebook 23, the output line for tracheostomy devices also counts endotracheal tubes and should not be used.
5. **Change features:** when the latest value was older than the comparison time, change compared it with itself and was 0. It now uses the previous measurement, or is missing. This was corrected in all three databases (notebook 20 for MIMIC-IV and eICU, notebook 21 for NWICU). Notebook 20 prints the share of values changed for each variable, from 0% for heart rate in eICU to 64% for bilirubin and lactate in eICU.

The corrected results are used whatever they show, and hyperparameters were not changed. The rule in `CORRECTION_PROTOCOL.json` did not require the last full rerun; `FULL_RUN_PROTOCOL.json` says why it was done. The primary difference was +0.018 (-0.005, 0.041), then +0.008 (-0.013, 0.028), +0.004 (-0.017, 0.024) and +0.017 (-0.002, 0.039).

The protocols in `protocols/` were written before each run but were not time-stamped publicly beforehand.

## Data and model

No data and no fitted models are included. MIMIC-IV 3.1, eICU-CRD 2.0 and NWICU 0.1.0 need credentialed access from [PhysioNet](https://physionet.org). PhysioNet asks that datasets and models derived from MIMIC-IV be treated as sensitive and shared only through PhysioNet under the same agreement as the source data. Do not commit patient-level files, model caches, exported model tables or notebook outputs that show patient rows.

Expected folders inside the base folder (`BASE` in each notebook, or the `PNA_BASE` / `PNA_SRC` environment variable): `pnet.mimic -iv/`, `eicu/`, `nwicu/`.
