<!-- Header Banner (Capsule Render - Red Gradient matching your profile) -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:b91c1c,50:991b1b,100:450a0a&height=160&section=header&text=SMS%20Spam%20Detection&fontSize=42&fontColor=ffffff&fontAlignY=45&desc=Logistic%20Regression%20%E2%80%A2%20TF-IDF%20%E2%80%A2%20NLP&descAlignY=70&descSize=16" width="100%" />
</p>

<!-- Centered Subtitle -->
<h4 align="center">
  <b>End-to-End Natural Language Processing & Binary Classification Pipeline</b>
</h4>

<!-- Action & Metric Badges (Matching your flat-square dark/red palette) -->
<p align="center">
  <img src="https://img.shields.io/badge/ACCURACY-99.2%25-b91c1c?style=for-the-badge" alt="Accuracy" />
  <img src="https://img.shields.io/badge/F1--SCORE-%3E0.99-1f2937?style=for-the-badge" alt="F1-Score" />
  <img src="https://img.shields.io/badge/PYTHON-3.x-b91c1c?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SCIKIT--LEARN-ML-1f2937?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn" />
</p>

<br/>

<!-- Section: Overview -->
<p>
  <img src="https://img.shields.io/badge/OVERVIEW-b91c1c?style=for-the-badge" alt="Overview" />
</p>

This project is an end-to-end **Natural Language Processing (NLP)** solution designed to classify SMS messages as either **spam** or **ham** (legitimate). Built with Python and Scikit-learn, the pipeline handles class imbalance, extracts meaningful bi-gram textual features using TF-IDF, achieves **99.2% test accuracy**, and provides interpretable visual insights into the exact words driving spam classifications.

---

<!-- Section: Problem Statement & Dataset -->
<p>
  <img src="https://img.shields.io/badge/PROBLEM%20%26%20DATASET-b91c1c?style=for-the-badge" alt="Problem and Dataset" />
</p>

Spam messages remain a persistent noise and security vector in digital communication. The objective is to build a lightweight, interpretable binary classification model that filters spam automatically while surfacing the linguistic patterns most associated with it.

* **Dataset:** Classic *SMS Spam Collection Dataset* (**5,572** labeled messages).
* **Classes:** `ham` (legitimate, mapped to `0`) and `spam` (unwanted, mapped to `1`).
* **Handling:** Loaded and preprocessed via Pandas with missing-value removal and column standardization.

---

<!-- Section: Methodology -->
<p>
  <img src="https://img.shields.io/badge/METHODOLOGY%20%26%20PIPELINE-b91c1c?style=for-the-badge" alt="Methodology" />
</p>

| Stage | Technique / Configuration | Purpose |
| :--- | :--- | :--- |
| **Preprocessing** | Null removal, binary encoding (`0`/`1`), `sklearn.utils.resample` | Clean text and balance the minority (`spam`) class via upsampling |
| **Feature Extraction** | `TfidfVectorizer(ngram_range=(1, 2), stop_words='english')` | Capture unigrams & bi-grams while filtering out low-signal stop words |
| **Model** | Logistic Regression (80/20 Train–Test Split) | Fast, interpretable linear classifier with strong generalization |
| **Inference** | Custom `predict_message()` pipeline | Classifies any unseen SMS string as `"Spam"` or `"Ham"` in real time |
| **Explainability** | TF-IDF score ranking + Seaborn Bar Plot + WordCloud | Visualizes the top 20 spam-indicative terms (e.g., *"free"*, *"win"*, *"claim"*) |

---

<!-- Section: Performance Metrics -->
<p>
  <img src="https://img.shields.io/badge/EVALUATION%20RESULTS-b91c1c?style=for-the-badge" alt="Evaluation Results" />
</p>

Evaluated on the held-out **20% test split**, the model demonstrates minimal overfitting and strong generalization across both classes:

| Metric | Score |
| :--- | :--- |
| **Overall Accuracy** | **99.2%** |
| **Precision (Ham & Spam)** | **> 0.99** |
| **Recall (Ham & Spam)** | **> 0.99** |
| **F1-Score (Ham & Spam)** | **> 0.99** |

---

<!-- Section: Tech Stack -->
<p>
  <img src="https://img.shields.io/badge/TECH%20STACK-b91c1c?style=for-the-badge" alt="Tech Stack" />
</p>

<p>
  <img src="https://img.shields.io/badge/Python-1f2937?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-1f2937?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-1f2937?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-1f2937?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-1f2937?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Seaborn-1f2937?style=for-the-badge" />
  <img src="https://img.shields.io/badge/WordCloud-1f2937?style=for-the-badge" />
</p>

---

<!-- Section: Future Scope -->
<p>
  <img src="https://img.shields.io/badge/FUTURE%20SCOPE-b91c1c?style=for-the-badge" alt="Future Scope" />
</p>

- [ ] Deploy the inference pipeline as a live web app using **Flask** or **Streamlit**.
- [ ] Integrate with messaging platforms via webhooks/APIs for real-time spam filtering.
- [ ] Benchmark against **Naive Bayes**, **SVM**, and deep learning architectures (e.g., **LSTM**).

---

<!-- Footer -->
<p align="center">
  <img src="https://img.shields.io/badge/AUTHOR-Shanmukha%20Narayana%20Sarpangala-1f2937?style=for-the-badge" />
  <a href="https://orcid.org/0009-0008-8446-8618">
    <img src="https://img.shields.io/badge/ORCID-0009--0008--8446--8618-b91c1c?style=for-the-badge&logo=orcid&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/shanmukha-narayana">
    <img src="https://img.shields.io/badge/LINKEDIN-CONNECT-1f2937?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
</p>
