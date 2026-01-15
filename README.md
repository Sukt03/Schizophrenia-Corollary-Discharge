# Schizophrenia-Corollary-Discharge
# EEG Corollary Discharge Analysis in Schizophrenia

## Overview

This project explores **corollary discharge mechanisms** in the human brain using EEG data from a basic sensory prediction task involving **button presses and auditory tones**. The analysis focuses on understanding how **self-generated vs externally generated sounds** are processed differently in healthy individuals and individuals with schizophrenia.

Rather than treating EEG as a black-box machine learning problem, this project emphasizes **mechanistic interpretation**, **ERP analysis**, and **biologically meaningful features**, with machine learning used only as a secondary, explanatory tool.The human brain normally suppresses its response to sensory consequences of its own actions.  
This process is known as **corollary discharge** (or efference copy).

Example:
- When you press a button to produce a sound, your brain predicts the sound and suppresses its auditory response.
- When the same sound is externally generated, the auditory response is stronger.

In schizophrenia, this predictive suppression is thought to be **impaired or unstable**, potentially contributing to symptoms such as hallucinations and difficulty distinguishing internal from external stimuli.

This project investigates:
- Whether EEG responses reflect this suppression
- How suppression differs across groups
- Whether deficits are best described by **reduced amplitude**, **timing instability**, or **increased neural variability**

## Dataset

- Source: Kaggle — *EEG data from basic sensory task in schizophrenia*
- Subjects: 81 human participants
- Task conditions:
  - Button press producing a tone (self-generated sound)
  - Passive listening to the same tone
- Data type:
  - Preprocessed EEG
  - Event-Related Potentials (ERPs)
  - Trial-level derived features (N100 amplitude, baseline measures)

Preprocessing (already applied in the dataset):
- Re-referencing
- High-pass filtering
- Epoching
- Baseline correction
- Artifact removal (CCA + ICA)
- Trial rejection

This project addresses the following questions:

1. **Do self-generated sounds produce suppressed auditory ERPs compared to passive sounds?**
2. **Is this suppression reduced in one group compared to the other?**
3. **Is the deficit primarily one of:**
   - Reduced response strength (amplitude)?
   - Altered response timing (latency)?
   - Increased neural instability (variability)?
4. **Are these effects spatially asymmetric (C3 vs C4)?**
5. **Can any single EEG feature reliably classify individuals?**

---

## Methods

### ERP Analysis
- Focused on the **N100 (N1) component** (~80–120 ms)
- Key electrodes:
  - Fz, FCz, Cz (midline)
  - C3, C4 (sensorimotor)
- Grand-average and group-wise ERP visualizations

### Feature Extraction
For each subject and condition:
- **N100 amplitude** (minimum voltage in 80–120 ms window)
- **N100 latency** (time of minimum voltage)
- **Trial-to-trial variability** (standard deviation of N100 across trials)
- **Suppression indices**:
  - ΔN100 = passive − self-generated
  - ΔLatency = passive − self-generated
- **Sensorimotor asymmetry**:
  - C3 − C4 suppression difference

### Machine Learning (Interpretability-first)
- Logistic regression
- Cross-validated ROC-AUC
- Single-feature and low-dimensional models
- No hyperparameter tuning
- Emphasis on *why* models fail or succeed

---

## Findings

### 1. ERP Suppression Exists
- Self-generated tones produce a **reduced N100** compared to passive tones
- This confirms intact corollary discharge at the group level

### 2. Group Differences Are Subtle but Consistent
- One group shows **weaker suppression**
- Effects are clear in averaged ERPs but overlap heavily at the individual level

### 3. Amplitude Alone Is a Weak Biomarker
- ΔN100 amplitude shows group differences
- Individual-level classification performance is near chance
- High inter-subject variability limits predictive power

### 4. Latency Reveals Temporal Instability
- Self-generated tones tend to produce **earlier N100 responses**
- One group exhibits **greater latency variability**
- Timing differences are present but noisy

### 5. Variability Is the Strongest Signal
- Trial-to-trial variability of N100 is consistently higher
- Suggests **reduced precision of prediction**, not absence of prediction
- Supports theories of schizophrenia as a disorder of predictive instability

### 6. Sensorimotor Asymmetry Matters
- Suppression effects differ between **C3 and C4**
- Suggests lateralized motor-prediction involvement
- Deficits are not spatially uniform

- Single-feature classifiers (amplitude, latency, asymmetry) perform at or near chance
- This is **expected and meaningful**, not a failure
- EEG group differences do not trivially translate to individual diagnosis

> The value of EEG in psychiatry lies in **mechanistic insight**, not high classification accuracy.



## Conclusions

This analysis suggests that corollary discharge abnormalities in schizophrenia are best characterized as:

- **Unstable and noisy prediction**, rather than
- Complete absence of predictive mechanisms
