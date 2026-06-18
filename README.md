# Game of Thrones NLP - Word2Vec Exploration

## Overview

This project was created as a hands-on revision of the **Word2Vec** algorithm using the *Game of Thrones* book series as the training corpus.

The primary objective was not to build a production-ready NLP application but to revisit the concepts behind word embeddings, semantic relationships between words, and vector representations of text after learning Word2Vec.

---

## Dataset

The dataset consists of text extracted from the *Game of Thrones* novels.

Books used:

- A Game of Thrones
- A Clash of Kings
- A Storm of Swords
- A Feast for Crows
- A Dance with Dragons

The text corpus was preprocessed and converted into sentences suitable for Word2Vec training.

---

## Project Objectives

- Understand how Word2Vec learns word representations.
- Explore semantic similarities between characters, locations, and houses.
- Visualize relationships captured by word embeddings.
- Revise NLP preprocessing techniques.
- Experiment with vector arithmetic and nearest-neighbor searches.

---

## Workflow

### 1. Data Collection

- Load all book text files.
- Merge them into a single corpus.

### 2. Text Preprocessing

- Sentence tokenization
- Lowercasing
- Removal of unwanted symbols and noise
- Word tokenization

### 3. Word2Vec Training

The model was trained using the Gensim Word2Vec implementation.

Key concepts explored:

- CBOW (Continuous Bag of Words)
- Skip-Gram
- Context Window
- Vector Dimensions
- Negative Sampling

### 4. Embedding Analysis

Performed various analyses such as:

- Most similar words
- Character relationship exploration
- House and kingdom associations
- Cosine similarity comparisons

Example:

```python
model.wv.most_similar("jon")
```

### 5. Vector Visualization

Word vectors were reduced to lower dimensions using:

- PCA
- t-SNE

to visualize semantic clusters of characters and locations.

---

## Technologies Used

- Python
- NLTK
- Gensim
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn

---

## Project Structure

```text
GameOfThrones-NLP/
│
├── data/
│   ├── got1.txt
│   ├── got2.txt
│   ├── got3.txt
│   ├── got4.txt
│   └── got5.txt
│
├── notebooks/
│   └── word2vec_analysis.ipynb
│
├── images/
│   ├── pca_visualization.png
│   └── tsne_visualization.png
│
├── requirements.txt
├── README.md
└── main.py
```

---

## Sample Results

### Most Similar Words

```python
model.wv.most_similar("stark")
```

Output:

```text
[('eddard', 0.82),
 ('winterfell', 0.79),
 ('robb', 0.76),
 ('arya', 0.75)]
```

### Similarity Score

```python
model.wv.similarity("jon", "arya")
```

Output:

```text
0.71
```

---

## Key Learning Outcomes

Through this project, I revised:

- Word Embeddings
- Word2Vec Architecture
- CBOW vs Skip-Gram
- Context Windows
- Cosine Similarity
- NLP Text Preprocessing
- Dimensionality Reduction for Embeddings

---

## Future Improvements

- Train FastText embeddings for comparison.
- Experiment with larger embedding dimensions.
- Compare Word2Vec with Transformer-based embeddings.
- Build a character relationship graph using embeddings.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/GameOfThrones-NLP.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python main.py
```

---

## Author

**Anurag**

This project was developed as a learning and revision exercise to strengthen understanding of Word2Vec and NLP fundamentals using the Game of Thrones text corpus.
