# From Customer Reviews to Business Intelligence

**Author:** Pablo Canamero  
**Course:** CIS 617 – Business Text Analytics  
**University:** Park University  
**Date:** December 2026

## Project Overview
This project analyzes customer reviews of Econo Lodge Kansas City Downtown North, a budget hotel operating in the hospitality industry in the Kansas City metropolitan area.

In the hospitality industry, customer satisfaction and online reputation play an important role in attracting new customers, generating repeat business, and maintaining competitiveness. Online reviews provide valuable information about guest experiences, service quality, and operational performance.

The main objective of this project is to transform unstructured customer feedback into actionable business intelligence through the application of multiple text analytics techniques.

### Business Objectives

- Identify the main drivers of customer dissatisfaction.
- Understand the strengths and weaknesses of the hotel.
- Detect recurring operational problems and customer concerns.
- Examine the relationship between numerical ratings and written feedback.
- Develop data-driven recommendations to improve customer satisfaction.
- Explore the potential of artificial intelligence to support managerial decision-making.

The ultimate goal is to provide hotel management with practical insights that can support operational improvements, enhance the guest experience, and strengthen the hotel's online reputation.

## Dataset

| Metric | Value |
|---|---:|
| Total reviews | 200 |
| Reviews with written comments | 126 |
| Reviews without written comments | 74 |
| Percentage of written reviews | 63% |
| Percentage of reviews without text | 37% |
| Average star rating | 2.64 / 5 |
| Percentage of 1- and 2-star reviews | 54% |

### Data Preparation

All 200 reviews were available for numerical rating analysis, while the 126 reviews containing written comments provided the foundation for the text analytics techniques.

Text preprocessing was adapted to the requirements of each analytical technique, including text cleaning, tokenization, and stop-word removal where appropriate.

### Initial Findings and Business Implications

The average rating of 2.64 out of 5 and the high percentage of 1- and 2-star reviews (54%) indicate substantial customer dissatisfaction and potential operational challenges.

While numerical ratings provide a general measure of customer satisfaction, written reviews allow management to investigate the specific reasons behind these ratings.

Combining both types of data provides a more comprehensive understanding of customer experiences and helps management prioritize operational improvements.

### Dataset Limitations

- Only 63% of the reviews contain written feedback.
- Online reviews may be affected by customer selection bias.
- The dataset represents a single hotel location.
- Numerical ratings alone cannot explain the underlying causes of customer dissatisfaction.

These limitations should be considered when interpreting the analytical results and developing business recommendations.


## Analytical Methods

- Exploratory Text Analysis
- Named Entity Recognition (NER)
- Sentiment Analysis
- Topic Modeling
- Extractive and Abstractive Text Summarization
- Retrieval-Augmented Generation (RAG)

## Key Findings

- Average sample rating: 2.64 out of 5.
- 54% of reviews received one or two stars.
- Cleanliness, maintenance, customer service, and safety emerged as important operational challenges.
- Customer experiences showed substantial inconsistency.

## Business Applications

The project proposes operational improvements, automated customer feedback monitoring, and a RAG-based decision-support system to improve customer satisfaction and strengthen the hotel's online reputation.


## Repository Contents

| Unit | Analytical Method | Notebook |
|---|---|---|
| Unit 2 | Exploratory Text Analysis | [View Notebook](Unit%202%20assignment.ipynb) |
| Unit 3 | Named Entity Recognition | [View Notebook](Unit%203%20Assignment.ipynb) |
| Unit 4 | Sentiment Analysis | [View Notebook](Unit%204%20Assignment.ipynb) |
| Unit 5 | Topic Modeling | [View Notebook](Unit%205%20Assignment%20%281%29.ipynb) |
| Unit 6 | Text Summarization | [View Notebook](Unit%206%20Assignment%20%281%29.ipynb) |
| Unit 7 | Retrieval-Augmented Generation | [View Notebook](Unit%207%20Assignment%20%281%29.ipynb) |

## Dataset

The dataset contains 200 Google reviews of Econo Lodge
Kansas City Downtown North, collected using Apify.

[Download Dataset](reviews.csv)

