# Task B3: Imbalanced SMS Spam and Phishing Detection via Deduplicated N-Gram Learning

* **Dataset:** Deduplicated UCI SMS Spam Collection ($n = 5{,}169$ unique messages, $12.63\%$ spam prevalence)
* **Best Model:** Calibrated Linear SVM ($C = 1.0$, $(1,2)$ TF-IDF) & Multinomial Naive Bayes ($\alpha = 0.2$)
* **Test Performance:** Val PR-AUC `0.9694` | Test PR-AUC `0.9773` (`0.9864` NB) | Test Acc `0.9858` | Spam F1 `0.9442` (`0.9462` NB)

### Files Included
* `70177717_B3_Report.pdf` — IEEE 2-column technical report
* `B3_notebook.ipynb` — Complete reproducible Google Colab notebook
* `B3_eda.png` — Exploratory Data Analysis figure
* `B3_results.png` — Test Precision-Recall curves and confusion matrix figure
