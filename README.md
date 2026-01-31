Sentiment Analysis on Social Media Text Data

This project performs sentiment analysis on textual data (social media posts/comments) to classify sentiments into Positive, Negative, or Neutral categories. The goal is to extract meaningful insights from unstructured text using Natural Language Processing (NLP) techniques.

Objectives
Preprocess raw text data
Perform sentiment analysis using TextBlob
Classify sentiments as Positive, Negative, or Neutral
Visualize sentiment distribution
Generate word clouds to identify frequent terms

Tools & Libraries
Python
pandas     – data manipulation
TextBlob   – sentiment analysis
matplotlib – data visualization
wordcloud  – word frequency visualization
re (regex) – text cleaning

>Note: Due to network restrictions preventing NLTK corpus downloads, text preprocessing was implemented using pure Python and regex, which is a valid and lightweight NLP approach.

Dataset Description
The dataset contains 732 records and includes the following key columns:
* Text: Social media post or comment
* Sentiment: Original sentiment label (if provided)Timestamp,User,Platform,Hashtags
* Engagement metrics: Likes,Retweets
* Date-related features: Year,Month,Day,Hour


Data Preprocessing Steps
1. Converted all text to lowercase
2. Removed punctuation and numbers
3. Removed common stopwords
4. Created a new column clean_text for processed text


Visualizations
Sentiment Distribution
A bar chart was used to visualize the distribution of sentiment categories.

Word Cloud
A word cloud was generated to display the most frequently occurring words in the dataset.

Key Insights
The dataset shows a clear distribution of positive, negative, and neutral sentiments
Frequently occurring words highlight common discussion themes across platforms
TextBlob provides a simple yet effective approach for sentiment classification

Conclusion
This project demonstrates how NLP techniques can be applied to analyze and interpret textual data. Despite environmental constraints, a flexible preprocessing strategy was adopted, ensuring successful sentiment analysis and insightful visualizations.

Author
ENYE MABEL BLESSING
Data Analyst
