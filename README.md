# CSL 7640: Natural Language Understanding - Assignment 2

**Student Name:** Tejas Kalkar  
**Roll Number:** B23CM1051  
**Institution:** IIT Jodhpur  

---

## 📝 Project Overview
This repository contains the implementation and analysis for Assignment 2 of the NLU course. The project is divided into two core problems:
1. **Word2Vec on IIT Jodhpur Corpus:** Scraping, cleaning, and analyzing semantic embeddings from university-specific data.
2. **Character-level Name Generation:** A comparative study of Vanilla RNN, BiLSTM, and Attention-based architectures for generating Indian names.

---

## 📂 Repository Structure

### Problem 1: Word Embeddings
* `Problem1_Task_1.ipynb`: Dynamic web crawler and PDF text extractor to build the IIT Jodhpur corpus.
* `Problem1_Task_2_4.ipynb`: Implementation of Skip-Gram (PyTorch scratch & Gensim) and CBOW models, semantic analysis, and t-SNE visualizations.
* `corpus.txt`: The final cleaned and tokenized textual dataset.

### Problem 2: Name Generation
* `Problem2.ipynb`: Implementation of three recurrent architectures from scratch using PyTorch for character-level generation.
* `TrainingNames.txt`: Dataset consisting of 1,000 Indian names used for training.

### Documentation
* `report.pdf`: A comprehensive technical report detailing hyperparameters, parameter counts, loss curves, and qualitative/quantitative analysis of both problems.

---

## 🚀 Key Findings

### Word2Vec Analysis
* **Analogy Insights:** The model successfully captured domain-specific relationships, such as `Faculty : Research :: Student : Industrial`, highlighting the industry-centric focus for undergraduates in the IITJ corpus.
* **Architecture Comparison:** Skip-gram (Gensim) provided superior semantic clustering compared to the baseline PyTorch implementation due to optimized negative sampling and learning rate decay.

### Sequence Modeling (Name Generation)
* **Model Performance:** The **RNN + Causal Attention** model performed best, producing the most phonetically realistic names.
* **The BiLSTM Failure:** The study identified a critical "causal mismatch" in BiLSTMs for autoregressive generation. Since future context is unavailable during inference, the model collapsed into repetitive syllable loops.

---

## 🛠️ Setup & Installation

Ensure you have Python 3.8+ installed along with the following libraries:

```bash
pip install torch gensim numpy matplotlib nltk beautifulsoup4 PyPDF2