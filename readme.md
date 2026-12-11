# 🧬 SOAI DataLab Datathon Journey

This repository documents my solutions and key takeaways from the SOAI DataLab challenges. 
This 24-hour datathon featured **5 distinct challenges**. Since our team consisted of only two members, we split the work: I worked on 3 of the challenges (documented here), while my teammate tackled the other 2. We collaborated whenever one of us got stuck.

![What is DataLab](datalab.png)

*You can check my official certificate of participation [here](datalab_cert.pdf).*

## ❄️ Challenge 1: Superconductor Critical Temperature Prediction
**Task:** Supervised Regression (Predicting continuous values)

**Evaluation Metric:** Root Mean Squared Error (RMSE)

### Overview
The goal was to predict a material's critical temperature (Tc) ranging from 0 to 185 Kelvin using 81 atomic features. 

*   **My Contribution (Baseline):** Performed EDA (discovering 4,424 duplicate rows), established a robust 5-Fold Cross-Validation pipeline, and tuned the Random Forest baseline. Applied physical constraints (clipping predictions to [0, 185]) to secure an initial public leaderboard RMSE of **9.194**.
*   **Team Improvement (Ensembling):** To push the score further, my teammate built a VotingRegressor ensemble combining Random Forest, ExtraTrees, HistGradientBoosting, and XGBoost. Mixing these different models canceled out their individual errors and lowered the final Private Score to **8.46785**.

**Final Kaggle Submission:**

![Kaggle Leaderboard](challenge_01_superconductor_kaggle.png)


## 💬 Challenge 3: PROTEUS (Conversational Debugging)

### Overview
Unlike the other challenges, this was a purely conversational AI challenge. I acted as a lead researcher debugging a failed bioinformatics ML project by interviewing an AI bot named "Yani." With a strict 30-message budget, I had to diagnose the flaws in his protein-family classification model and explain the ML concepts in my own words to earn flags.

*   **Result:** Secured 5 out of 6 flags (500 points) before the message limit ended the session, successfully diagnosing supervised learning, class imbalance, flawed feature engineering, data leakage, and group-based splitting.

![Project PROTEUS Final Score](challenge_03_proteus.png)



## 🦠 Challenge 5: Data-Centric AI Cleaning

### Overview
The goal here was to act as a Data Engineer. I cleaned a highly corrupted, multi-source dataset of microscopic microbe colonies to maximize the performance of a locked Logistic Regression model (evaluated via Macro F1 Score).

*   **Data Repair:** Resolved European number formats, converted units (nm to um), and replaced sensor error codes (-999, 9999) with imputed medians.
*   **Targeted Corrections:** Discovered a mechanical lens failure in Station B (applied 1.25x/1.5625x scaling corrections to affected rows) and identified a bad dye cartridge causing systematic mislabeling during the night shift.
*   **Leakage & Noise Removal:** Dropped "cheat code" features (technician IDs, room sensors) that caused the model to memorize human handlers instead of microbe shapes. Resolved duplicate conflicting labels by keeping the most recent timestamp. Built a surrogate model to confidently relabel the corrupted night data.

### 🏆 Final Placement
**Ranked #7 Overall** on the official leaderboard with a final score of **0.9577**.

![Challenge 5 Leaderboard](challenge_05_microbes_score.png)
