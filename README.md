# NLP Practice

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A hands-on collection of Natural Language Processing (NLP) practice projects and experiments built in Python using Jupyter notebooks and scikit-learn.

---

## Projects

| # | Project | Approach | Dataset | Notebook |
| - | ------- | -------- | ------- | -------- |
| 1 | **SMS Spam Detection** | Bag-of-Words (`CountVectorizer`) + Multinomial Naive Bayes | [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) | [`Spam Detection/spam_detect.ipynb`](Spam%20Detection/spam_detect.ipynb) |

---

## Repository Structure

```text
NLP-practice/
├── Spam Detection/
│   ├── sms+spam+collection/
│   │   └── readme                 # Original UCI dataset documentation
│   └── spam_detect.ipynb          # SMS spam classifier notebook
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/rabinvii-glitch/NLP-practice.git
cd NLP-practice
```

### 2. Create a virtual environment and install dependencies

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 3. Download the dataset (SMS Spam Detection)

The raw `SMSSpamCollection` file is not stored in this repository. To run the notebook:

1. Download the dataset from the [UCI Machine Learning Repository — SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection).
2. Extract it and place the `SMSSpamCollection` file inside:
   ```text
   Spam Detection/sms+spam+collection/SMSSpamCollection
   ```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Spam Detection/spam_detect.ipynb` and run the cells from top to bottom.

---

## Tech Stack

- **Language:** Python 3.9+
- **Data Handling:** `pandas`, `numpy`
- **Machine Learning & NLP:** `scikit-learn` (`CountVectorizer`, `MultinomialNB`, `train_test_split`, evaluation metrics)
- **Environment:** Jupyter Notebook

---

## Roadmap

Ideas for upcoming practice notebooks:

- [ ] Evaluate SMS spam model with accuracy, classification report, and confusion matrix
- [ ] Compare Bag-of-Words vs. TF-IDF with Logistic Regression / Linear SVM
- [ ] Text preprocessing pipeline (tokenization, stopword removal, stemming/lemmatization)
- [ ] Sentiment analysis
- [ ] Topic modeling (LDA)
- [ ] Word embeddings and transformer-based classification

---

## Dataset Attribution

The SMS Spam Collection v.1 corpus referenced in `Spam Detection/sms+spam+collection/readme` was compiled by Tiago Agostinho de Almeida and José María Gómez Hidalgo:

> Almeida, T.A., Gómez Hidalgo, J.M., Yamakami, A. *Contributions to the study of SMS Spam Filtering: New Collection and Results.* Proceedings of the 2011 ACM Symposium on Document Engineering (ACM DOCENG'11), Mountain View, CA, USA, 2011.

External datasets remain subject to their respective authors' terms and disclaimers.

---

## License

Code and documentation in this repository are licensed under the [MIT License](LICENSE).
