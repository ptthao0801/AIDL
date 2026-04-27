## Run on Google Colab
This notebook is designed to be executed in **Google Colab** to utilize its free GPU resources.

1.  **Upload Notebook:** Upload the `.ipynb` file to your [Google Colab](https://colab.research.google.com/) environment.
2.  **Enable GPU:** Navigate to `Runtime` > `Change runtime type` and select **T4 GPU** as the Hardware Accelerator.
3.  **Run All:** Select `Runtime` > `Run all`. 
    * **Total Runtime:** Approximately **15 minutes**.
    * **Setup:** The first cell (`Section 0`) automatically installs all required dependencies (`transformers`, `shap`, `datasets`, etc.).

---

### Dataset Information
* **Source:** Amazon Product Reviews Dataset (Electronics Category).
* **Data Content:** Over 50,000 customer reviews containing textual feedback, star ratings, and product metadata.

---

## 🛠️ Tech Stack
* **Deep Learning:** PyTorch, Hugging Face Transformers (DistilBERT).
* **Interpretability:** SHAP.
* **Data Science:** Pandas, Scikit-learn, Matplotlib.
