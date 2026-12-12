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


## 3. Executive Summary

This project combines statistical analysis and Natural Language Processing (NLP) to evaluate customer experiences at Econo Lodge Kansas City Downtown North.

The analysis of 200 customer reviews revealed an average rating of 2.64 out of 5, with 54% of reviews receiving one or two stars. Cleanliness, maintenance, customer service, and safety emerged as important operational challenges, while customer experiences showed substantial inconsistency.

### Analytical Framework

| Unit | Analytical Technique | Business Objective |
|---|---|---|
| 2 | Exploratory Text Analysis | Identify recurring customer concerns |
| 3 | Named Entity Recognition | Extract relevant entities from customer feedback |
| 4 | Sentiment Analysis | Evaluate customer satisfaction and emotional polarity |
| 5 | Topic Modeling | Identify recurring operational themes |
| 6 | Text Summarization | Condense customer feedback into actionable information |
| 7 | Retrieval-Augmented Generation | Support management through evidence-based queries |

The combination of these techniques provides a comprehensive understanding of customer experiences, moving beyond traditional numerical ratings to identify the underlying reasons for customer dissatisfaction.

The findings can support hotel management in prioritizing operational improvements, monitoring customer feedback, improving service consistency, and strengthening the hotel's online reputation.

The following sections describe the methodology, results, visualizations, and business implications of each analytical technique.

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

