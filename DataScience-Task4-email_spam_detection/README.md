# Task 4: Email / SMS Spam Detection

## Objective
Build a Natural Language Processing (NLP) text classification pipeline to accurately distinguish unwanted spam messages from legitimate (ham) messages.

## Steps Performed
1. **Data Cleaning & Exploration:** Loaded the dataset with proper character encoding, dropped unnecessary index columns, removed duplicates, and analyzed class balance and message length distributions.
2. **Visual Text Comparison:** Generated Spam vs. Ham WordClouds to compare the most frequent terms appearing in each category.
3. **Text Preprocessing:** Lowercased messages, removed punctuation and non-alphanumeric characters, filtered out English stopwords, and applied Porter stemming.
4. **Feature Extraction & Modeling:** Vectorized cleaned text using TF-IDF (unigrams and bigrams) and compared Multinomial Naive Bayes, Logistic Regression, and Linear SVC on a stratified train-test split using precision, recall, F1-score, and confusion matrices.

## Tools Used
* **Language:** Python
* **Data Ingestion & Manipulation:** `kagglehub`, Pandas, NumPy
* **NLP & Machine Learning:** NLTK, Scikit-Learn
* **Visualization:** Matplotlib, Seaborn, WordCloud

## Outcome
WordClouds highlighted a clear contrast between promotional urgency in spam and conversational phrasing in ham. Combining TF-IDF features with fast linear and Naive Bayes classifiers achieved high precision and recall, effectively catching spam while minimizing false positives on legitimate messages.
