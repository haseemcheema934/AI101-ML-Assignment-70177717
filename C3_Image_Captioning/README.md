# Task C3: Visual Image Captioning via Frozen ResNet-18 Encoders and Recurrent LSTM Decoders

* **Dataset:** Multi-Scene Visual Captioning Benchmark ($1{,}200$ RGB scenes $\times 5$ captions/image $= 6{,}000$ captions)
* **Best Model:** Frozen ResNet-18 Encoder + Merge CNN-LSTM Decoder (Greedy Decoding)
* **Test Performance:** BLEU-1 `98.59` | BLEU-2 `98.24` | BLEU-3 `97.81` | BLEU-4 `97.23` | Distinct Words `42` | Latency `2.62 ms/img`

### Files Included
* `70177717_C3_Report.pdf` — IEEE 2-column technical report
* `C3_notebook.ipynb` — Complete reproducible Google Colab notebook
* `C3_eda.png` — Exploratory Data Analysis figure
* `C3_results.png` — Training/validation loss curves and test BLEU comparison figure
* 
