# Task C2: Abstractive News Summarisation via Attention-Guided Sequence-to-Sequence Models

* **Dataset:** BBC News Summarisation Corpus ($n = 1{,}900$ articles, $10.12\%$ mean compression ratio, $11.01\%$ novel bigrams)
* **Best Model:** BiGRU Encoder-Decoder with Bahdanau Additive Attention (trained on NVIDIA Tesla T4 GPU)
* **Test Performance:** ROUGE-1 `18.56` | ROUGE-2 `7.41` | ROUGE-L `18.53` | Latency `0.25 ms/doc`

### Files Included
* `70177717_C2_Report.pdf` — IEEE 2-column technical report
* `C2_notebook.ipynb` — Complete reproducible Google Colab notebook
* `C2_eda.png` — Exploratory Data Analysis figure
* `C2_results.png` — Training/validation loss curves and test ROUGE comparison figure
