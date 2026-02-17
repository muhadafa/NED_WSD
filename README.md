## Named Entity Recognition and Word Sense Disambiguation for Cyber Intelligence Using Nigerian Social Media Data
Overview
This repository contains the dataset and implementation code for the study: “Big Data Analytics for Cyber Intelligence Systems”, The study proposes a hybrid Named Entity Recognition (NER) and Word Sense Disambiguation (WSD) framework for analysing Nigerian security-related social media discourse. The framework integrates probabilistic classification and contextual semantic disambiguation to improve automated intelligence extraction from noisy social media data.

## Dataset Description
The dataset consists of: 9,530 Nigeria-based Twitter (X) posts Collected between 2013 and 2022, Manually annotated for semantic disambiguation. Focused on security-related discourse (terrorism, military operations, political allegations, metaphorical usage), 
Due to Twitter redistribution policies, raw tweet text is not included. Instead, the dataset provides:
- Tweet IDs
- Annotated entity labels
- Semantic sense classifications
- Feature representations used for model training
- Evaluation outputs (accuracy, precision, recall, F1-score)
- Confusion matrices and supporting metrics

Researchers may rehydrate tweet content using Tweet IDs in compliance with Twitter’s Terms of Service.

## Repository Structure
├── data/
│   ├── tweet_ids.csv
│   ├── annotated_labels.csv
│   ├── feature_vectors.csv
│   ├── evaluation_metrics.csv
│   └── confusion_matrices.csv
│
├── notebooks/
│   ├── NER_WSD_Implementation.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── naive_bayes_model.py
│   ├── hmm_model.py
│   ├── maxent_model.py
│   └── evaluation.py
│
├── requirements.txt
└── README.md


## Methods Implemented

- Named Entity Recognition (NER)
- Rule-based approach
- Hidden Markov Model (HMM)
- Word Sense Disambiguation (WSD)
- Naïve Bayes classifier
- Hidden Markov Model
- Maximum Entropy model
- Decision Tree classifier

## Experimental Setup
- Python 3.10
- Ubuntu 22.04 LTS
- 16GB RAM
- Intel Core i7 Processor

## Required Libraries
Install dependencies using:
pip install -r requirements.txt

## Main libraries used:
- NLTK
- spaCy
- scikit-learn
- pandas
- NumPy
- Matplotlib
- Tweepy

## Reproducibility Instructions
1. Download the dataset from the data/ folder.
2. Install dependencies using requirements.txt.
3. Run preprocessing script.
4. Train models using provided scripts or notebook.
5. Evaluate using evaluation module.
6. Compare results with published metrics.

## Data Availability
The archived version of this repository is available via Zenodo:DOI: 10.5281/zenodo.18671064

## Ethical Considerations
The dataset contains publicly available Twitter data collected via the official API. No private data or personal identifiers are distributed beyond publicly accessible tweet IDs. Redistribution complies with Twitter’s data-sharing policies.

## Authors
  Samuel Olanrewaju,
  Francisca Nonyelum Ogwueleka,
  Musah Abdulmumini Yakubu,
  Rose Abah.

University of Abuja, Nigeria
