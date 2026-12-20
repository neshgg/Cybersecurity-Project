# ML-Based Network Intrusion Detection & Prevention System (CDK Global Case Study)

This repository contains the proof-of-concept **Machine Learning Network Intrusion Detection and Prevention System (ML-NIDS/IPS)** developed for **Task 3** of our **CSC-30057 Cyber Security** group project. It models how a flow-based detector could have helped mitigate the **BlackSuit ransomware attack on CDK Global**, using the **UNSW-NB15** benchmark dataset (`UNSW_NB15_training-set.csv` and `UNSW_NB15_testing-set.csv`).

---

## Why This System Was Chosen

During the June 2024 attack on CDK Global, the biggest impact wasn't just the initial breach—it was the **loss of availability** across roughly 15,000 car dealerships when BlackSuit encrypted systems and launched a second wave of attacks. 

We chose a **flow-based ML-NIDS/IPS (using a Random Forest classifier)** rather than a traditional signature-based IDS for three main reasons:

* **Encrypted traffic & zero-day behaviour:** Static signature tools (like legacy Snort rules) rely on known hashes or packet payloads. Because this system looks at lightweight NetFlow/Zeek metadata (byte counts, packet rates, TTLs, TCP timings, and connection states), it can flag suspicious staging, scanning, and command-and-control (C2) behaviour even when payloads are encrypted.
* **Protecting availability:** Running a lightweight model on flow summaries scales easily across dealership VPN concentrators without needing heavy Deep Packet Inspection (DPI) or slowing down legitimate DMS/CRM traffic.
* **Stronger baseline performance:** We compared **Random Forest** against a **Logistic Regression** baseline and kept Random Forest as our main detector because it handled non-linear network patterns much better (**0.9793 ROC-AUC** and **98.72% overall attack recall** at the default threshold).

---

## Why We Modified the Base Code

The starting code (adapted from our module's ML-IDS/IPS lab exercises) is a good proof of concept, but it stops at printing overall binary metrics at a default **0.50** decision threshold.

On its own, that isn't safe to put in front of a real enterprise network. At `0.50`, the Random Forest flags **27.59%** of normal traffic as malicious (10,209 false alarms out of 82,332 test flows). If you plugged that straight into an inline IPS for CDK Global, it would cut off thousands of legitimate dealership connections—effectively causing a self-inflicted Denial of Service.

We modified the base script to turn it from a simple "attack vs. normal" classifier into something that actually accounts for **false-positive risk**, **specific attack types**, and **SOC analyst workload**.

---

## How This Helps Prevent the Attack from Happening Again

While a network IDS cannot fix an already compromised host encrypting files locally, it directly helps break the attack chain before things escalate across the wider network:

1. **Catching early-stage activity:** It flags `Reconnaissance` (**99.97%** recall at `0.50`), `Exploits` (**99.67%**), and `Backdoor` (**100.00%**) flows—giving defenders a chance to spot lateral movement and persistence before a second encryption wave hits.
2. **Risk-proportional blocking:** By raising the automated block threshold to **0.85**, false blocks drop by **77.9%** (down to a **6.09% FPR**) while still keeping **94.79% precision**. Legitimate dealership traffic stays online.
3. **Prioritising human response:** Instead of dumping raw probabilities on a security team, the tiered policy routes uncertain flows (`0.60–0.85`) to a sorted **security alerts table** so SOC analysts can focus on the highest-risk sessions first.

---

## Summary of the 8 Changes Made to the Base Code

1. **Operational threshold sweep (`0.30` to `0.90`):** Replaced the single default `0.50` test with a loop checking precision, recall, F1, false positive rate, missed attacks, and false alarms across seven thresholds so we could justify our `0.85` block threshold with real numbers.
2. **Per-attack family recall breakdown:** Kept the `attack_cat` column aside (strictly excluded from training so there's no data leakage) to measure how well the model catches individual attack types like `Exploits`, `Backdoor`, `Reconnaissance`, and `Fuzzers` instead of hiding blind spots inside one overall score.
3. **Tiered IPS policy engine (`evaluate_ips_policy`):** Mapped raw probabilities to three realistic network actions: `ALLOW` (`< 0.60`), `ALERT_SOC_TRIAGE` (`0.60–0.85`), and `BLOCK_AND_ISOLATE` (`>= 0.85`).
4. **Isolated preprocessor factory (`create_preprocessor()`):** Wrapped the `ColumnTransformer` in a function so Logistic Regression and Random Forest each get their own independent preprocessor instead of sharing one object and overwriting its fitted state.
5. **Model saving (`joblib.dump`):** Added model serialisation to save the trained Random Forest pipeline (`cdk_ml_nids_rf.joblib`) to disk so it could be loaded later without retraining from scratch. *(Note: `.joblib` and `.csv` files are ignored in `.gitignore` because they exceed GitHub's 100 MB file limit.)*
6. **Input loading & label validation (`load_partition`, `validate_binary_labels`):** Added checks to load the CSVs reliably and fail loudly if the `label` column contains missing values or anything other than `0` and `1`.
7. **Top-10 security alerts table:** Kept `record_id` aside to build a ranked triage queue showing the highest-risk alerts with severity levels (`LOW`, `MEDIUM`, `HIGH`), `attack_family`, `attack_score`, and the recommended `policy_action`.
8. **Evaluation plots (`fig_3_4a` & `fig_3_4b`):** Added `matplotlib`/`seaborn` code to export side-by-side confusion matrices and ROC/threshold sensitivity curves at 300 DPI for Section 3.4 of the report.

---

## Running the Project Locally

1. Place `UNSW_NB15_training-set.csv` and `UNSW_NB15_testing-set.csv` in the project root (or a `data/` subfolder).
2. Install the required packages:
   ```bash
   pip install numpy pandas scikit-learn joblib matplotlib seaborn
