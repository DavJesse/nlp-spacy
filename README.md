# SpaCy Embedding Exercises

## Overview
This repository contains a series of exercises designed to help you **learn and practice Natural Language Processing (NLP)** concepts using **spaCy** — one of the most popular NLP libraries in Python.

Each exercise introduces a new concept step by step, from basic word embeddings to more advanced text processing and vector operations.

The goal is to understand **how spaCy represents words, computes similarities, and processes language data efficiently**.

---

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/piscine-ai.git
cd piscine-ai
```

### 2. Create a Virtual Environment
It’s recommended to isolate your project dependencies.

```bash
Copy code
python3 -m venv nlp_env
source nlp_env/bin/activate   # On Linux or macOS
# or
nlp_env\Scripts\activate      # On Windows
```

### 3. Upgrade Core Tools
Make sure pip, setuptools, and wheel are up to date.

```bash
Copy code
pip install --upgrade pip setuptools wheel
```

### 4. Install Dependencies
Install spaCy and related packages:

```bash
Copy code
pip install -r requirements.txt
```

If requirements.txt isn’t available yet, you can install manually:

```bash
Copy code
pip install spacy==3.7.5 jupyter
python -m spacy download en_core_web_sm
```

## Development Tools
- Language: Python 3.12
- Core Library: spaCy 3.7.5
- Environment: Virtual environment (venv)
- **Optional**: Jupyter Notebook for experimentation

To start Jupyter inside the environment:

```bash
Copy code
jupyter notebook
```

## Learning Objectives
By completing the exercises in this repository, I was able to learn how to:
- Load and use pre-trained spaCy models.
- Work with word embeddings and similarity scores.
- Represent entire sentences as vectors.
- Understand how floating-point vectors can be manipulated mathematically.

## Notes
Always activate your virtual environment before running scripts.

Use Python ≥ 3.8 for spaCy 3.x compatibility.

Some exercises may require downloading larger spaCy models for better embeddings (e.g., en_core_web_md or en_core_web_lg).

##  Author
Jesse Omolo
Learning AI and NLP concepts through hands-on exercises with spaCy.
- [GitHub Profile](github.com/DavJesse)
- [Website](https://david-jesse.vercel.app/)
