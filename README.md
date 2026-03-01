# Fake Review Detection in Yelp Reviews

**Course:** Unstructured Data Analytics | **Project Group 3**

## Team Members

- Kaisar Abeutalip
- Juan Carrasco
- Andrew Scranton
- Leo Lwakabamba
- Kosta Diamantopoulos

## Goal

Develop a multi-layered detection system to identify potentially fake or coordinated 5-star reviews on Yelp across two industry categories: **Health & Medical** and **Auto Repair** (2020-2021).

The system combines text similarity analysis, rule-based fraud signals, and AI-powered scoring to flag suspicious review pairs for further investigation.

## Pipeline

![Detection Pipeline](Approach.png)

## Methodology

1. **Data Filtering** - Isolated 35,156 five-star reviews from open businesses across 4 datasets (Health Medical 2020/2021, Auto Repair 2020/2021), pooled by industry.

2. **Similarity Detection (50% weight)** - Computed 4 similarity measures (Cosine Embedding, Euclidean Embedding, Cosine TF-IDF, Jaccard TF-IDF) for all review pairs within each industry pool. Pairs exceeding a 0.9 threshold on any measure were flagged.

3. **Fraud Signals (35% weight)** - Applied 7 rule-based signals to flagged pairs: same user across states, temporal proximity, cross-state coordination, length anomalies, template editing, low review counts, and marketing language.

4. **AI Scoring (15% weight)** - Used the Anthropic Claude API to score flagged reviews on marketing language, generic praise, emotional manipulation, and incentivized content, plus pair-level coordinated campaign likelihood.

5. **Meta-Score** - Combined all signals into a weighted suspicion score per pair.

## Summary of Results

- **137 review pairs** flagged above the 0.9 similarity threshold (88 Health Medical, 49 Auto Repair)
- **93%** of flagged pairs scored above 0.7 for coordinated campaign likelihood by Claude
- Meta-scores ranged from 0.49 to 0.85 (mean: 0.65)
- **27 pairs** scored above 0.70 on the composite meta-score
- Low review count was the most commonly triggered fraud signal, consistent with throwaway account behavior

## Repository Contents

| File | Description |
|------|-------------|
| `Fake Review Detection - Main.ipynb` | Main detection pipeline notebook |
| `Fake Review Detection - Main.html` | HTML export of the detection notebook |
| `Fake Review Detection - Sentiment Analysis.ipynb` | Sentiment analysis notebook |
| `Fake Review Detection - Sentiment Analysis.html` | HTML export of the sentiment analysis notebook |
| `Fake Review Detection - Topic Modeling.ipynb` | Topic modeling notebook |
| `Exploratory Data Analysis.ipynb` | Exploratory data analysis notebook |
| `Exploratory Data Analysis.html` | HTML export of the EDA notebook |
| `Fake Review Detection - Presentation.pptx` | Project presentation |
| `Fake Review Detection Master.xlsx` | Full results export (flagged pairs, scores, signals) |

## Technologies Used

- **Python 3.13** (pandas, numpy, scikit-learn, matplotlib, seaborn)
- **Sentence Transformers** - `all-MiniLM-L6-v2` (Hugging Face / Microsoft) for semantic embeddings
- **TF-IDF** - scikit-learn with 5,000 max features
- **Anthropic Claude API** - `claude-sonnet-4-20250514` for AI-based review scoring
- **BERTopic** - topic modeling on review text

## Disclaimer

This project is an academic exercise conducted for educational purposes only. The results presented are exploratory in nature and do not constitute definitive evidence of fraudulent activity by any individual, business, or organization.

No guarantees are made regarding the accuracy, completeness, or reliability of the findings. The detection methods used are heuristic and AI-assisted, and may produce false positives or false negatives. Flagged reviews and businesses should not be interpreted as confirmed fraud.

This analysis is not intended to defame, accuse, or harm any party. The authors assume no liability for any actions taken based on the contents of this repository. Use of this material is at your own risk and discretion.
