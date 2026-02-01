# Sentiment-Analysis: Effect of AI on the environment
## 📌 Project Overview
 
This project is a collaborative project that analyzes public discourse on the environmental impact of artificial intelligence using sentiment analysis. Public opinion (Reddit,Twitter) and expert (scholarly) sources are web-scraped, processed, cleaned, and split into text chunks to handle long-form content, then classified using NLP models to assess sentiment trends. The goal is to understand how AI’s environmental footprint is perceived across different sources.

## 🎯 Objectives
- Curate a dataset of public (reddit and news articles) and expert (scholarly) discourse to capture a
holistic sentiment view.
- Quantify sentiment polarity and intensity to map public trust in AI-driven sustainability.
- Identify gaps (if any) between expert proposals and public concerns to inform policy and industry
communication strategies.

## 📊 Data Collection
A multi-source approach was adopted to capture diverse perspectives:
- Reddit Data: Extracted using the Praw API, targeting subreddits (e.g., r/energy, r/environment)
with keyword filters (e.g., “AI energy consumption,” “AI green technology”).
- News Articles: Scraped via BeautifulSoup 4 from 20+ platforms (e.g., Forbes, Euronews) to ensure
geographic and editorial diversity.
- Scholarly Articles: Processed with PyPDF2 from journals (e.g., Google Scholar, IEEE Access) to
ground public sentiment in expert discourse.

Ethical considerations: No user-identifying data was stored during the Reddit scraping process; only user
comments, keywords, and subreddits were stored.

## 🔎 Methodology
- Data Collection
- Text Preprocessing Pipeline :
Applied keyword-based filtering to ensure topic relevance, followed by text cleaning, tokenization, lemmatization, and vectorization. Cosine similarity was used to assess semantic similarity and reduce noise in the dataset.
- Sentiment Analysis :
Implemented NLP-based sentiment classification to quantify sentiment polarity and intensity across sources, enabling comparison of public and expert perspectives.
- Interpretation and Topic Modeling :
Generated semantic embeddings and applied K-Means clustering to identify dominant themes. Dimensionality reduction techniques were used to visualize topic structures and support interpretation of sentiment patterns.

## 📈 Key Insights
- Public Discourse (Reddit): Sentiment is overwhelmingly negative, with approximately 84% of discussions framing AI as an environmental liability.
- News Media: Coverage trends consistently negative, particularly in investigative reporting.
- Scholarly Literature: In contrast, roughly 70% of academic sources emphasize AI’s potential to support sustainability, including applications in smart grid optimization and emissions reduction.
1. Temporal Trends in News Coverage:
- 2019–2022: Predominantly negative sentiment, likely influenced by early debates around AI risks and environmental trade-offs, though data availability in this period was limited.

- 2023–Present: Increased sentiment volatility, suggesting a diversification of topics and a shift toward more nuanced and mixed coverage of AI’s environmental impact.

## 🛠 Tools
- Programming & Data Handling: Python, Pandas, NumPy
- Web Scraping: BeautifulSoup
- Natural Language Processing: spaCy, NLTK, Hugging Face Transformers

## ⚠️ Limitations 
- Data scrape excluded non-English sources and private forums, thus introducing sources of bias.
- Data sets for news articles and scholarly articles have a small sample size.
