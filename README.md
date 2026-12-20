# Do Multilingual Large Language Models Think in Greek?

## English Mediation in Semantic Similarity Judgments

**Authors:** Markella Englezou, Jelke Bloem   
**Affiliation:** University of Amsterdam, Netherlands

---

## Overview

This repository contains the datasets, experimental materials, model outputs, and statistical analyses for the study *Do Multilingual Large Language Models Think in Greek? English Mediation in Semantic Similarity Judgments*.

This study investigates whether multilingual Large Language Models (LLMs) compute semantic similarity in Greek using language-internal Greek representations or whether their judgments are influenced by English-mediated semantic structures.

Using the Greek version of the SimLex-999 benchmark and its English counterpart, the study examines how multilingual LLMs handle lexical semantic similarity in a low-resource language and evaluates the extent of cross-lingual semantic interference.

The research combines correlation, regression, and divergence-based analyses to distinguish language-specific semantic competence from cross-lingual alignment.

---

## Research Focus

### Main Research Question

To what extent do multilingual LLMs rely on language-internal Greek semantic representations versus English-aligned representations when computing semantic similarity between Greek word pairs?

### Sub-Research Questions

* How strongly do multilingual LLM similarity judgments for Greek word pairs correlate with Greek human similarity ratings?
* To what extent are Greek LLM similarity scores correlated with English similarity scores for translation- or adaptation-equivalent word pairs?
* In cases where Greek and English human similarity scores diverge, do LLM similarity scores align more closely with English or Greek judgments?

---

## Methodology

### Dataset

* Greek SimLex-999 (Mylonadis & Bloem, 2026)
* English SimLex-999 (Hill et al., 2015)
* Greek scores rescaled to match the original 0-10 SimLex scale

### Models Evaluated

* GPT-5.3
* Gemini-2.5-Flash
* DeepSeek-V3.2
* OpenEuroLLM-Greek

### Experimental Design

1. **Greek Validity Check**
   * Correlation between model-generated Greek similarity scores and Greek human judgments

2. **Cross-Lingual Alignment Analysis**
   * Correlation between Greek and English model scores
   * Correlation between Greek model scores and English human ratings
   * OLS regression analysis

3. **Divergence Stress Test**
   * Evaluation of word pairs where Greek and English human judgments differ substantially
   * Measurement of English-versus-Greek alignment

### Statistical Analysis

* Spearman Correlation
* Ordinary Least Squares (OLS) Regression
* Descriptive Statistics
* Divergence-Based Evaluation

---

## Key Findings

* All evaluated models showed strong correlations with Greek human semantic similarity judgments.
* English similarity scores significantly predicted Greek model outputs.
* Greek human ratings remained the strongest predictor of model behavior.
* GPT-5.3 demonstrated the strongest Greek semantic competence and the lowest English alignment in divergence cases.
* English semantic influence is present across multilingual LLMs but does not systematically dominate Greek semantic judgments.
* Results support a hybrid semantic representation model, combining:
  * Shared multilingual semantic spaces
  * Language-specific Greek knowledge

---

## Repository Structure
<pre>
cross-lingual-semantic-interference/
│   .gitignore
│   README.md
│
├── data
│   │   README.txt                              # SimLex-999 dataset description
│   │   SimLex-999.txt                          # Original English SimLex-999 dataset
│   │   SimLex-999-greek.txt                    # Greek SimLex-999 dataset
│   └── SimLex-999-greek-rescaled.txt           # Greek dataset rescaled to the 0–10 scale
│
├── results
│   │   english_average_scores.csv              # Average English similarity scores per model
│   │   greek_average_scores.csv                # Average Greek similarity scores per model
│   │
│   │   model_similarity_english_1.csv          # English similarity scores (run 1)
│   │   model_similarity_english_2.csv          # English similarity scores (run 2)
│   │   model_similarity_english_3.csv          # English similarity scores (run 3)
│   │
│   │   model_similarity_english_ollama_1.csv   # OpenEuroLLM English scores (run 1)
│   │   model_similarity_english_ollama_2.csv   # OpenEuroLLM English scores (run 2)
│   │   model_similarity_english_ollama_3.csv   # OpenEuroLLM English scores (run 3)
│   │
│   │   model_similarity_greek_1.csv            # Greek similarity scores (run 1)
│   │   model_similarity_greek_2.csv            # Greek similarity scores (run 2)
│   │   model_similarity_greek_3.csv            # Greek similarity scores (run 3)
│   │
│   │   model_similarity_greek_ollama_1.csv     # OpenEuroLLM Greek scores (run 1)
│   │   model_similarity_greek_ollama_2.csv     # OpenEuroLLM Greek scores (run 2)
│   │   model_similarity_greek_ollama_3.csv     # OpenEuroLLM Greek scores (run 3)
│   │
│   └── stress_test_dataset.csv                 # Divergence dataset used for English interference testing
│
└── src
    │   data_preprocessing.ipynb                # Dataset preparation and cleaning
    │   rescaling.ipynb                         # Greek SimLex score rescaling
    │   model_similarity.ipynb                  # Similarity score collection via APIs
    │   model_similarity_ollama.ipynb           # Similarity score collection via Ollama
    │   correlation_regression.ipynb            # Correlation and regression analyses
    │   stress_test_creation.ipynb              # Construction of divergence cases
    └── stress_test.ipynb                       # English interference stress test
</pre>
---

## Citation

If you use this work, please cite it as:

> Englezou, M., & Bloem, J. (in preparation). *Do Multilingual Large Language Models Think in Greek? English Mediation in Semantic Similarity Judgments*.

---

## Contact

*Email:* [markella.egglezou@gmail.com](mailto:markella.egglezou@gmail.com)

---

## Acknowledgements

This research was conducted as part of the Master's program *Information Studies: Information Systsmes (track)* during the academic year 2025-2026 at the University of Amsterdam. We acknowledge the contributions of the original SimLex-999 benchmark and its Greek adaptation, which made this cross-lingual investigation possible.
