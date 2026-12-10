# Study Protocol Synopsis: MP-NEUR-150/300

## 1. Study Overview
- **Protocol-ID:** MP-NEUR-001 (Simulated data - 100% Synthetic)
- **Title:** A Phase II, Randomized, Double-Blind, Placebo-Controlled, Parallel-Study to Evaluate the Efficacy and Safety of Neurocalm (150mg and 300mg) Subcutaneous Injection in Adults with High-Frequency Episodic Migraine. 
- **Indication:** Adults with high-frequency Episodic Migraines.
- **Primary Objective:** Evaluate the efficacy of Neurocalm (150mg and 300mg) compared with placebo in reducing mean number and severity of Monthly Migraine Days (MMD) from Baseline to Week 12 in adults with high-frequency Episodic Migraines.

## 2. Study Design & Treatment Arms
- **Design:** Double-blind, randomized (1:1:1), parallel-group, 12 week treatment period.
- **Treatment Arms:**
  - **Arm A:** Neurocalm 150mg SC Q2W
  - **Arm B:** Neurocalm 300mg SC Q2W
  - **Arm C:** Matching Placebo SC Q2W
- **Subject-D Convention:** `SITE-SUBJ` (e.g., `101-001`, where `101` is the Site ID and `001` is the Subject Number.

## 3. Schedule of Activities (Visit Windows)
| Visit Code | Visit Name | Target Study Day | Allowed Window | Key Assessments |
| :--- | :--- | :--- | :--- | :--- |
| **V1** | Screening | Day -14 | Day -28 to Day -1 | Informed Consent, Demographics, Eligibility Criteria, Medical History, Prior Medications |
| **V2** | Baseline / Randomization | Day 1 | Day 1 | First Dose, Eligibility Criteria Confirmation, Randomization, Vital Signs, Adverse Events, ConMeds, MIDAS, HIT-6, mTOC-4, MFIQ |
| **V3** | Week 2 | Day 14 | +/- 2 days | Dose, Vital Signs, Adverse Events, ConMeds, MIDAS, HIT-6, mTOC-4, MFIQ |
| **V4** | Week 4 | Day 28 | +/- 2 days | Dose, Vital Signs, Adverse Events, ConMeds, MIDAS, HIT-6, mTOC-4, MFIQ |
| **V5** | Week 6 | Day 42 | +/- 2 days | Dose, Vital Signs, Adverse Events, ConMeds, MIDAS, HIT-6, mTOC-4, MFIQ |
| **V6** | Week 8 | Day 56 | +/- 2 days | Dose, Vital Signs, Adverse Events, ConMeds, MIDAS, HIT-6, mTOC-4, MFIQ |
| **V7** | Week 10 | Day 70 | +/- 2 days | Dose, Vital Signs, Adverse Events, ConMeds, MIDAS, HIT-6, mTOC-4, MFIQ |
| **V8** | Week 12 / End of Treatment | Day 84 | +/- 2 days | Last Dose, Vital Signs, Adverse Events, ConMeds, MIDAS, HIT-6, mTOC-4, MFIQ |
| **FU1** | Week 20 | Day 140 | +/- 2 days | Vital Signs, Adverse Events, ConMeds,  MIDAS, HIT-6, mTOC-4, MFIQ |
| **FU2** | Week 28 | Day 196 | +/- 2 days | Vital Signs, Adverse Events, ConMeds, MIDAS, HIT-6, mTOC-4, MFIQ |

###### MIDAS = Migraine Disability Test, HIT-6 = Headache Impact Test, mTOC-4 = Migraine Treatment Optimization Questionnaire, MFIQ = Migraine Functional Impact Questionnaire 
# Scope of Simulated eCRFs
This database build models five core CDASH-aligned forms:
1. **Demographics (DM):** Collected once at screening (`V1`).
2. **Vital Signs (VS):** Collected at every visit (`V1` - `V8`, `FU1`, `FU2`).
3. **Adverse Events (AE):** Event driven log capturing injection-site reactions and systemic events.
4. **Concomitant Medications (CM):** Continuous log.
5. **Questionnaires (QS):** Collected at every visit starting at Baseline (`V2` - `V8`, `FU1`, `FU2`).
