# Sentiment Analysis Using Python

## Project Overview

This project analyses tweets based on selected keywords and classifies their sentiment as positive, negative or neutral.

It uses Python-based text processing and sentiment analysis techniques to examine public opinions expressed in tweets.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Tweepy
- TextBlob
- NLTK (VADER)
- Matplotlib
- WordCloud
- Scikit-learn

## Project Workflow

### 1. Data Collection
- Collect tweets using the Tweepy library based on a selected keyword.
- Retrieve tweet text for further analysis.

### 2. Data Cleaning and Preprocessing
- Remove retweet indicators, usernames, URLs and punctuation.
- Convert text to lowercase.
- Prepare tweet text for sentiment analysis.

### 3. Sentiment Analysis
- Apply TextBlob to calculate sentiment polarity and subjectivity.
- Use NLTK VADER to calculate positive, negative, neutral and compound sentiment scores.
- Classify tweets into positive, negative and neutral categories.

### 4. Data Analysis and Visualisation
- Calculate sentiment distributions.
- Organise tweets into sentiment categories.
- Visualise sentiment results using Matplotlib.

## Key Skills Demonstrated

- Python programming
- API-based data collection
- Data cleaning and preprocessing
- Text analysis
- Data transformation
- Sentiment classification
- Exploratory data analysis
- Data visualisation

## Limitations

The project uses lexicon-based sentiment analysis methods. These methods may not fully capture sarcasm, context or complex expressions. The availability of tweet data also depends on Twitter/X API access and permissions.

## How to Run the Project

Install the required libraries:

`pip install pandas numpy tweepy textblob nltk matplotlib wordcloud scikit-learn`

Open `final.ipynb` in Jupyter Notebook or Google Colab.

Twitter/X API credentials must be configured securely using environment variables before running the data collection section. Do not store API keys or access tokens directly in the notebook or repository.
