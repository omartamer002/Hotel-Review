# 🏨 Hotel Review NLP Preprocessing Pipeline

A Natural Language Processing (NLP) project that applies a full text preprocessing pipeline to TripAdvisor hotel reviews, preparing raw review data for downstream tasks such as sentiment analysis or text classification.

---

## 📌 Project Overview

This project takes a dataset of real hotel reviews from TripAdvisor and systematically cleans and transforms the raw text through a series of NLP preprocessing steps. The end result is a structured DataFrame where each review is represented in multiple processed forms — from raw text all the way to lemmatized tokens and n-gram frequency analysis.

---

## 📂 Dataset

**Source:** `tripadvisor_hotel_reviews.csv`

| Column   | Description                          |
|----------|--------------------------------------|
| `Review` | Raw text of the hotel review         |
| `Rating` | Numerical rating given by the user (1–5) |

- ~109 hotel reviews
- Ratings range from 1 (worst) to 5 (best)

---

## 🔧 Preprocessing Pipeline

The notebook walks through the following steps in order:

### 1. Lowercasing
Convert all review text to lowercase to ensure uniformity.
```python
data['review_lowercase'] = data['Review'].str.lower()
```

### 2. Stopword Removal
Remove common English stopwords using NLTK — with one intentional exception: the word **"not"** is kept, as it carries meaningful sentiment signal.
```python
en_stopwords = stopwords.words('english')
en_stopwords.remove('not')
```

### 3. Punctuation Handling
- Replace `*` (asterisks) with the word `"star"` to preserve star-rating references in text.
- Remove all remaining punctuation using regex.

### 4. Tokenization
Split each cleaned review string into a list of individual word tokens using NLTK's `word_tokenize`.

### 5. Stemming
Apply **Porter Stemming** to reduce words to their root form (e.g., "staying" → "stay").

### 6. Lemmatization
Apply **WordNet Lemmatization** to reduce words to their dictionary base form — a more linguistically accurate alternative to stemming.

### 7. N-gram Frequency Analysis
Flatten all lemmatized tokens across all reviews and compute **unigram** (single-word) frequency counts using NLTK and pandas to identify the most common terms in the dataset.

---

## 🛠️ Libraries Used

| Library       | Purpose                                      |
|---------------|----------------------------------------------|
| `pandas`      | Data loading and DataFrame manipulation      |
| `nltk`        | NLP toolkit (stopwords, tokenization, stemming, lemmatization, n-grams) |
| `re`          | Regular expressions for text cleaning        |
| `matplotlib`  | (Imported for potential visualization)       |

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/hotel-review-nlp.git
   cd hotel-review-nlp
   ```

2. **Install dependencies**
   ```bash
   pip install pandas nltk matplotlib
   ```

3. **Download NLTK resources** (run once)
   ```python
   import nltk
   nltk.download('stopwords')
   nltk.download('punkt')
   nltk.download('wordnet')
   ```

4. **Place the dataset** (`tripadvisor_hotel_reviews.csv`) in the project directory and update the file path in the notebook.

5. **Launch the notebook**
   ```bash
   jupyter notebook hotel_review.ipynb
   ```

---

## 📊 Output

After running the full pipeline, each row in the DataFrame contains these columns:

| Column                        | Description                            |
|-------------------------------|----------------------------------------|
| `Review`                      | Original raw review text               |
| `Rating`                      | Star rating (1–5)                      |
| `review_lowercase`            | Lowercased review                      |
| `review_no_stopwords`         | After stopword removal                 |
| `review_no_stopwords_no_punct`| After punctuation handling             |
| `no_stopwords_no_punct`       | Final cleaned string                   |
| `tokenized`                   | List of tokens                         |
| `stemmed`                     | List of stemmed tokens                 |
| `lemmatized`                  | List of lemmatized tokens              |

---

## 💡 Skills Demonstrated

- NLP text preprocessing fundamentals
- Working with real-world, noisy text data
- Applied use of NLTK (stopwords, tokenization, stemming, lemmatization, n-grams)
- Pandas DataFrame manipulation and `apply`/`lambda` patterns
- Regex-based text cleaning

---

## 👤 Author

**Omar Tamer**  
Aspiring Junior AI Engineer  
[LinkedIn](#) · [GitHub](#)
