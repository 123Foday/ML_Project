# NLP in Python — Customer Review Analysis

This project applies Natural Language Processing (NLP) techniques to analyze customer reviews. We explore text cleaning, exploratory data analysis, sentiment analysis, topic modeling with LDA, and text generation.

---

## Project Overview

| Notebook | Purpose |
|---|---|
| `0-Hello-World.ipynb` | Environment sanity check |
| `1-Data-Cleaning.ipynb` | Load `reviews.csv`, clean text, build Document-Term Matrix |
| `2-Exploratory-Data-Analysis.ipynb` | Word frequencies, Word Clouds (Positive vs Negative) |
| `3-Sentiment-Analysis.ipynb` | TextBlob polarity & subjectivity analysis |
| `4-Topic-Modeling.ipynb` | Gensim LDA — extract 3–5 topics from reviews |
| `5-Text-Generation.ipynb` | Markov Chain fake review generator |

---

## Dataset

The dataset `reviews.csv` is located in the parent `NLP_ML/` folder.

| Column | Description |
|---|---|
| `review` | Customer review text |
| `class` | Sentiment label — `0` = Negative, `1` = Positive |

---

## Project Structure

```
nlp-in-python/
├── 0-Hello-World.ipynb
├── 1-Data-Cleaning.ipynb
├── 2-Exploratory-Data-Analysis.ipynb
├── 3-Sentiment-Analysis.ipynb
├── 4-Topic-Modeling.ipynb
├── 5-Text-Generation.ipynb
├── README.md
├── notes.md
└── data/
    └── pickles/          ← Auto-generated when you run Notebook 1
        ├── corpus.pkl
        ├── cv.pkl / cv_stop.pkl
        └── dtm.pkl / dtm_stop.pkl
```

---

## Setup

### 1. Install Anaconda
Download [Anaconda (Python 3.x)](https://www.anaconda.com/download/) — it includes Jupyter Notebook and most required libraries.

### 2. Install Additional Packages

```bash
pip install wordcloud textblob gensim
python -c "import nltk; nltk.download('punkt_tab'); nltk.download('averaged_perceptron_tagger_eng')"
```

Or with conda:
```bash
conda install -c conda-forge wordcloud textblob gensim
```

### 3. Launch Jupyter Notebook

**Windows:** Open Anaconda Navigator → Launch Jupyter Notebook.

**Mac/Linux:** Open terminal and run:
```bash
jupyter notebook
```

---

## Execution Order

> ⚠️ **Always run notebooks in numbered order.** Each notebook generates pickle files that the next notebook depends on.

```
0 → 1 → 2 → 3 → 4 → 5
```

Use **Kernel → Restart & Run All** in each notebook to execute all cells at once.
