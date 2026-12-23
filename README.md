# Sentiment Analysis Project

A Python-based sentiment analysis project that analyses text messages and classifies them as **Positive, Negative, or Neutral** using Natural Language Processing (NLP).

The project supports built-in sample data, CSV file uploads, and optional data collection through the X API.

## Project Overview

This project demonstrates how Python can be used to collect, clean, process, analyse, and visualise text data.

It uses the VADER sentiment analysis model to calculate sentiment scores and classify messages based on their overall sentiment.

## Features

- **Built-in Sample Data:** Analyse sample messages without uploading a dataset.
- **CSV File Upload:** Upload your own CSV dataset and analyse its text.
- **X API Integration (Optional):** Collect recent public posts based on a keyword or topic.
- **Text Preprocessing:** Clean text by removing URLs, mentions, hashtags, and unnecessary characters.
- **Sentiment Classification:** Classify messages as Positive, Negative, or Neutral.
- **Sentiment Scoring:** Calculate positive, neutral, negative, and compound sentiment scores.
- **Data Visualisation:** Generate bar charts and pie charts showing sentiment distribution.
- **CSV Export:** Download the analysed results for further exploration.

## Technologies Used

- Python
- Pandas
- Matplotlib
- NLTK
- VADER Sentiment Analysis
- Tweepy
- Google Colab

## How to Run the Project

1. Open the `final.ipynb` notebook in Google Colab.
2. Run the notebook cells.
3. Select one of the available data sources:
   - Option 1: Use built-in sample messages.
   - Option 2: Upload a CSV file.
   - Option 3: Collect recent public posts using the X API.
4. Allow the program to process and analyse the data.
5. View the sentiment classifications, scores, and visualisations.
6. Download the resulting CSV file.

## CSV File Requirements

To use your own dataset, upload a CSV file containing a text column.

The program recognises the following column names:

- `text`
- `tweet`
- `tweets`
- `message`
- `content`

## X API Integration

The X API integration is optional.

To use this feature, you need:
- An X Developer account.
- An application with an API Bearer Token.
- Sufficient API access and credits to make requests.

The Bearer Token is entered securely when running the program and is not intended to be stored in the source code.

If X API access is unavailable, the built-in sample data and CSV upload options remain available.

## Project Output

The project generates:

- Individual sentiment classifications.
- Positive, neutral, negative, and compound sentiment scores.
- A sentiment summary showing the number and percentage of messages in each category.
- Bar chart showing sentiment counts.
- Pie chart showing sentiment distribution.
- An exported CSV file named `sentiment_analysis_results.csv`.

## Limitations

- VADER is a lexicon-based sentiment analysis tool and may misinterpret sarcasm, context, slang, and ambiguous expressions.
- Sentiment classifications are estimates and should not be treated as definitive interpretations of human opinions.
- The current text-cleaning approach is primarily designed for English-language text.
- X API data collection depends on the user's API access and available usage credits.

## Repository Structure

```text
sentiment-analysis/
│
├── final.ipynb
└── README.md
```

## Author

**Keziah Ongangi**

GitHub: [@Keziah7](https://github.com/Keziah7)
