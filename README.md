# SEO Content Detector

This project analyzes website content to detect **duplicate pages**, **thin content**, and evaluate **overall quality** using NLP and machine learning.  
It processes URLs, extracts readable text, computes readability, detects duplicates via cosine similarity, and classifies pages into *High*, *Medium*, or *Low* quality using Random Forest and comparing with Logistic Regression models and Rule-Based Classifier.

---

## Setup Instructions

```bash
# Clone the repository
git clone https://github.com/khatijaliya26/seo-content-detector
cd seo-content-detector

# Install dependencies
pip install -r requirements.txt

# Run the analysis notebook
jupyter notebook notebooks/seo_pipeline.ipynb
```
---

## Directory Structure
```bash
seo-content-detector/
├── data/
│   ├── data.csv                      # Original dataset (URLs + HTML)
│   ├── extracted_content.csv         # Parsed plain text content
│   ├── features.csv                  # Feature-engineered dataset
│   └── duplicates.csv                # Duplicate pairs and similarity
├── notebooks/
│   └── seo_pipeline.ipynb            # Main end-to-end notebook
├── models/
│   └── quality_model.pkl             # Trained Random Forest model
├── requirements.txt                  # Dependencies list
├── .gitignore
└── README.md
```
---

## Quick Start

You can directly open and run all cells in notebooks/seo_pipeline.ipynb.
It will:

1. Parse and clean HTML from data.csv

2. Extract features like word count, readability, and sentence count

3. Detect duplicates using cosine similarity

4. Flag thin content (word_count < 500)

5. Train Random Forest, Logistic Regression and Rule-Based quality classifiers and comapare

6. Generate summary statistics and reports

---

## Key Decisions

* Libraries Used:

  * BeautifulSoup for HTML parsing
  
  * textstat for readability scoring
  
  * scikit-learn for ML (TF-IDF, similarity, classification)

* HTML Parsing Approach: Removed tags, scripts, and stopwords to extract meaningful text.

* Similarity Threshold: Pages with cosine similarity > 0.8 considered duplicates.

* Model Selection: Used Random Forest for better non-linear decision boundaries; Logistic Regression and Rule-Based Classifier for baseline comparison.

---

## Results Summary

| **Metric** | **Result** |
|-------------|------------|
| Total Pages Analyzed | 69 |
| Duplicate Pairs Found | 4 |
| Thin Content Pages | 36 (≈52%) |
| Random Forest Accuracy | 0.95 |
| Logistic Regression Accuracy | 0.81 |
| Baseline (Rule-Based) Accuracy | 0.62 |
| **Top Features** | 1️. word_count (0.38), 2️. sentence_count (0.37), 3. flesch_reading_ease (0.26) |
| **Average Quality Scores** | High: 8.7%, Medium: 31.9%, Low: 59.4% |

---

## Results Interpretation

Most pages analyzed were classified as **Low quality (≈59%)**, mainly due to short length or poor readability.  
The Random Forest model achieved the highest accuracy (0.95), clearly outperforming both the Logistic Regression and the simple rule-based baseline.  
Key features like **word count** and **readability** were strong predictors of quality, highlighting the importance of clear, detailed content for SEO performance.

---

## Limitations

- The dataset is small and covers a limited number of websites.  
- Readability scores may be affected by formatting and text extraction quality.  
- Cosine similarity may not fully capture semantic similarities between pages.  
- The rule-based quality labeling may not always reflect true content quality.

---

## Author
**Liya Khatija**  
GitHub: [@khatijaliya26](https://github.com/khatijaliya26)



