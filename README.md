# Fake News Detection Model

A Supervised Machine Learning system developed to automatically classify news articles as either **Genuine (1)** or **Fabricated (0)** using Natural Language Processing (NLP).

---

## Project Link

You can view and run the entire project, including all code and outputs, directly on Google Colab:

**[Google Colab Notebook Link](https://colab.research.google.com/drive/1MtIr0VE6c0_7zsTvPqrdWZ7jYBF8wpRc?usp=sharing)**

---

## Problem Statement

The widespread, uncontrolled dissemination of misinformation and fake news across digital platforms poses a critical challenge to informed public discourse and societal trust. Human fact-checking processes are incapable of scaling to match the volume and velocity of information produced daily.

**Goal:** Implement and evaluate a Machine Learning-based system to automatically classify news articles as either Genuine (1) or Fabricated (0), providing a scalable, automated tool to combat online misinformation.

**Key Finding:** False News was observed to spread **6X FASTER** than True News.

---

## Technical Specifications & Approach

### Approach

The project utilizes a **Supervised Machine Learning approach**, comparing two foundational classification models after extensive text feature engineering.

### Core Technologies

| Component | Specification | Purpose |
| :--- | :--- | :--- |
| **Programming Language** | Python 3.x | Core project language. |
| **Environment** | Jupyter/Google Colab | Interactive execution and visualization. |
| **ML Libraries** | Scikit-learn | ML models, splitting, and vectorization. |
| **NLP Libraries** | NLTK (punkt, stopwords) | Tokenization and stopword filtering. |
| **Visualization** | matplotlib, seaborn, wordcloud | Generating report figures and charts. |

### Data Processing Pipeline

1.  **Data Cleaning:** Dropped irrelevant metadata (title, subject, date) and handled 21 rows with missing data. The dataset was found to be nearly perfectly balanced.
2.  **Text Preprocessing:** Removed punctuation, tokenized/lower-cased text, and filtered out English **Stopwords**.
3.  **Feature Extraction:** Used **TF-IDF Vectorizer (Term Frequency-Inverse Document Frequency)** to transform text into 197,461 numerical features.

### Model Performance (Test Accuracy)

The data was split into 75% Training (33,689 samples) and 25% Testing (11,230 samples).

| Model | Testing Accuracy | Training Accuracy |
| :--- | :--- | :--- |
| **Logistic Regression** | **98.82%** | 99.31% |
| **Decision Tree Classifier** | **99.59%** | 99.99% |

The Decision Tree Classifier achieved the superior testing score.

---

## Applications

The high-accuracy model can be deployed in several high-impact scenarios:

* **Real-Time Content Moderation:** Social media companies can integrate the model to automatically score and flag incoming news links.
* **Browser/Extension Filtering:** The trained model can be bundled into a lightweight browser extension to provide users with an instant credibility score.
* **News Aggregator Filtering:** Services that compile news can use the classifier to prioritize high-quality, verified content.

---

## Setup and Execution

### Prerequisites

* Python 3.x
* The project is designed to run in a Google Colab environment.
* **Dataset:** The `News.csv` file must be downloaded from the link https://drive.google.com/file/d/1q5jpI5M1EA9x3YPrLupmiu3gffkmGlHj/view and uploaded to the Colab environment before execution.

### Running the Project

The complete execution pipeline is available within the **Google Colab Notebook link** provided above.
