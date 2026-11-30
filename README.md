# NLP Text Preprocessing

A step-by-step notebook that shows the basic text preprocessing steps used before training NLP models, with NLTK and scikit-learn.

## Overview
Raw text must be cleaned and turned into numbers before a model can use it. This notebook applies each common preprocessing step to a short example paragraph, so the effect of each step is easy to see. It does not train a classifier. It covers the steps that a text classification project would use.

## What the notebook covers
| Step | Tool | Example result |
|---|---|---|
| Sentence tokenization | `nltk.sent_tokenize` | 3 sentences |
| Word tokenization | `nltk.word_tokenize` | 18 tokens |
| Remove punctuation and stopwords | `re`, NLTK stopwords | `silu good boy`, `minu good girl`, `boy girl good` |
| Stemming | `PorterStemmer` | `history` becomes `histori` |
| Lemmatization | `WordNetLemmatizer` | `history` stays `history` |
| Bag of Words | `CountVectorizer` | 3 x 5 count matrix |
| TF-IDF | `TfidfVectorizer` | 3 x 5 weight matrix |
| Part-of-speech tagging | `nltk.pos_tag` | `I/PRP love/VBP natural/JJ language/NN processing/NN` |

The example paragraph is very small, so the notebook is a learning reference, not a model with accuracy results.

## Project structure
```
.
├── notebooks/
│   └── nlp-text-preprocessing.ipynb
├── LICENSE
├── README.md
└── requirements.txt
```

## Run locally
```bash
git clone https://github.com/anuragduttaind/text-preprocessing.git
cd text-preprocessing
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/nlp-text-preprocessing.ipynb
```
The first cell downloads the NLTK data that the notebook needs.

## Tech stack
Python, NLTK, scikit-learn, Jupyter
