
# 🌐 Satyanetra

**AI-Powered Sentiment Analysis of Government Portal Comments**

---

## 📌 Overview

Satyanetra is a sentiment analysis system designed to process and analyze **citizen feedback from government portals** such as *MCA21* and  *MyGov* . The project aims to automate large-scale comment analysis, reduce manual review effort, and provide actionable insights for policymakers.

---

## 🎯 Problem Statement

Government portals receive thousands of comments from citizens. Manually analyzing this data is:

* Time-consuming and prone to oversight
* Difficult to scale for multiple languages
* Challenging to summarize meaningfully

---

## 🚀 Proposed Solution

Satyanetra introduces an **end-to-end automated pipeline** for analyzing government portal comments:

1. **Data Collection** → Scrape comments via  *n8n workflow* .
2. **Storage & Preprocessing** → Store in Google Sheets, clean and preprocess using Python.
3. **AI/LLM Labeling** → Auto-classify sentiments and generate summaries.
4. **Custom Model (SatyanetraNet)** → BiLSTM + Attention-based deep learning model for sentiment classification.
5. **Visualization** → Word clouds, sentiment trends, and dashboards.
6. **Deployment** → Web-based platform for policymakers.

---

## 🛠️ Tech Stack

* **Languages** : Python, JavaScript
* **Frameworks/Tools** : n8n (workflow automation), Flask, TensorFlow, Hugging Face Transformers
* **Data Storage** : Google Sheets API, CSV datasets from Kaggle
* **Visualization** : Matplotlib, WordCloud, HTML/CSS/JS dashboards
* **Hosting** : AWS / Cloud (S3, EC2, or similar)

---

## 🧑‍💻 Development Phases

### 1. Data Collection

* n8n workflows for scraping comments
* Google Sheets API for structured storage

### 2. Preprocessing

* Text cleaning (lowercasing, punctuation removal)
* Tokenization & Lemmatization
* Multilingual support

### 3. Feature Engineering

* TF-IDF vectors for baseline models
* Word2Vec/GloVe embeddings
* Transformers (BERT, DistilBERT)

### 4. Model Development

* **Baselines** : Logistic Regression, Naïve Bayes, SVM
* **Custom Model – SatyanetraNet** :
* Embedding Layer
* BiLSTM Layer
* Attention Mechanism
* Dense Softmax Output (Positive / Negative / Neutral)

### 5. Training & Evaluation

* Metrics: Accuracy, Precision, Recall, F1-score
* Human-in-the-loop validation for edge cases

### 6. Deployment & Visualization

* Flask/Streamlit web app
* Dashboards for policymakers
* Word cloud + sentiment trend charts

---

## 🔎 Feasibility & Uniqueness

* **Low-cost & scalable** → uses open-source tools (n8n, Hugging Face, Python).
* **Multilingual adaptability** → covers Indian languages.
* **Governance-focused** → unique workflow automation + AI synergy.

---

## 🌍 Impact & Benefits

* **For Society** → Ensures every citizen’s voice is considered.
* **For Government** → Saves time, enhances decision-making.
* **For Economy** → Reduces costs through automation.
* **For Future** → Extendable to multiple government platforms.

---

## 📚 Research & References

* *Sentiment Analysis of Online Political Discussions* – Role in policymaking
* *Aspect-Based Sentiment Analysis for E-Governance* – Citizen feedback applications
* *Opinion Mining and Sentiment Analysis: Survey (B. Liu)* – Foundational study
* *AI-Powered Sentiment Analysis of YouTube Comments* – Prior research experience by the team

---

## 📂 Project Structure (Planned)

<pre class="overflow-visible!" data-start="3673" data-end="4132"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Satyanetra/
│── data/               </span><span># Raw and processed datasets</span><span>
│── notebooks/          </span><span># Jupyter notebooks for EDA & experiments</span><span>
│── src/                </span><span># Source code</span><span>
│   ├── preprocessing/  </span><span># Data cleaning scripts</span><span>
│   ├── models/         </span><span># Model training scripts</span><span>
│   ├── utils/          </span><span># Helper functions</span><span>
│── dashboards/         </span><span># Visualization & web app files</span><span>
│── README.md           </span><span># Project documentation</span><span>
│── requirements.txt    </span><span># Dependencies</span><span>
</span></span></code></div></div></pre>

---

## ⚡ Quick Start (Example)

<pre class="overflow-visible!" data-start="4168" data-end="4442"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span># Clone repo</span><span>
git </span><span>clone</span><span> https://github.com/<your-username>/Satyanetra.git
</span><span>cd</span><span> Satyanetra

</span><span># Install dependencies</span><span>
pip install -r requirements.txt

</span><span># Run preprocessing</span><span>
python src/preprocessing/clean_text.py

</span><span># Train custom model</span><span>
python src/models/train_satyanetra.py</span></span></code></div></div></pre>
