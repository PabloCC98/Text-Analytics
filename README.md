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

## 5. Named Entity Recognition (Unit 3)

### Methodology

Named Entity Recognition (NER) was performed using spaCy's pre-trained English language model (en_core_web_sm) to identify and categorize entities mentioned in customer reviews.

The analysis focused on the 126 reviews containing written feedback. Each extracted entity was associated with its original review ID, entity name, and classification label.

The displaCy visualization tool was used to highlight identified entities within individual customer reviews.

### Entity Extraction and Data Cleaning

The initial automated analysis identified 286 entity occurrences. However, several generic words, numerical expressions, and incorrectly classified entities were detected.

A manual validation process was implemented to improve the quality of the results:

- Removal of CARDINAL and ORDINAL categories.
- Exclusion of generic and irrelevant terms.
- Removal of entities consisting exclusively of numerical digits.
- Correction of incorrectly classified entities.
- Manual inspection of the extracted entity dataset.

### Results

| Metric | Result |
|---|---:|
| Total customer reviews | 200 |
| Reviews containing written feedback | 126 |
| Initially extracted entity occurrences | 286 |
| Entity occurrences after cleaning | 140 |
| Removed entity occurrences | 146 |
| Percentage of entities removed | 51.05% |
| Reviews containing retained entities | 65 |
| Percentage of total reviews containing retained entities | 32.50% |
| Percentage of written reviews containing retained entities | 51.59% |

The cleaning process removed approximately half of the initially extracted entities, demonstrating the importance of human validation when applying automated NLP techniques to unstructured customer feedback.

### Most Frequent Entity Categories

The three most frequently identified entity categories were:

| Entity Category | Description | Business Relevance |
|---|---|---|
| DATE | Dates and periods | Understand the timing and duration of guest experiences |
| ORG | Organizations and businesses | Identify references to businesses, brands, and external service providers |
| TIME | Specific times | Investigate time-related aspects of customer experiences |

These categories provide additional context regarding when customer experiences occurred and which organizations or services were mentioned.

### Most Frequently Mentioned Entities

| Entity | Frequency |
|---|---:|
| AC | 4 |
| Nikki | 3 |
| Mini | 2 |
| July 4 | 2 |
| RECOMMEND | 2 |
| NKC | 2 |
| Econo | 2 |
| KC | 2 |

Air conditioning (AC) was the most frequently extracted entity, highlighting room equipment as a potential area of operational interest.

References to individuals, such as Nikki, demonstrate that specific staff members can be prominent in customer feedback.

However, entity frequency does not establish whether these references are positive or negative. Additional sentiment analysis and manual review are necessary to understand their context.

### Challenges and Limitations

The main challenge was the incorrect classification of generic words and expressions as named entities.

Although the manual cleaning process substantially improved the dataset, some potentially misclassified terms remained, including Mini and RECOMMEND.

This demonstrates that pre-trained NLP models require domain-specific validation and should not be treated as completely accurate without human supervision.

### Business Implications

Named Entity Recognition can support hotel management in several ways:

- Identify specific facilities and equipment mentioned by customers.
- Investigate recurring references to air conditioning and room amenities.
- Monitor customer feedback associated with individual staff members.
- Identify references to other businesses and service providers.
- Analyze time-related information associated with guest experiences.
- Improve the efficiency of customer feedback classification.

By combining NER with sentiment analysis, management could determine whether frequently mentioned entities are associated with positive or negative customer experiences.

### Notebook Reference

All original entity visualizations, category frequency charts, extracted entity tables, manual corrections, and Python code are available in the Unit 3 notebook, accessible through the Repository Contents section below.

## Repository Contents

| Unit | Analytical Method | Notebook |
|---|---|---|
| Unit 2 | Exploratory Text Analysis | [View Notebook](Unit%202%20assignment.ipynb) |
| Unit 3 | Named Entity Recognition | [View Notebook](Unit%203%20Assignment.ipynb) |
| Unit 4 | Sentiment Analysis | [View Notebook](Unit%204%20Assignment.ipynb) |
| Unit 5 | Topic Modeling | [View Notebook](Unit%205%20Assignment%20%281%29.ipynb) |
| Unit 6 | Text Summarization | [View Notebook](Unit%206%20Assignment%20%281%29.ipynb) |
| Unit 7 | Retrieval-Augmented Generation | [View Notebook](Unit%207%20Assignment%20%281%29.ipynb) |

## 4. Exploratory Text Analysis (Unit 2)

### Methodology

The exploratory analysis was conducted using Python, Pandas, Matplotlib, Seaborn, and NLTK.

The analysis included numerical rating distributions, monthly review activity, review length statistics, word frequency analysis, and word occurrence visualization.

Text preprocessing included lowercasing, punctuation removal, tokenization, and English stop-word removal.

### Rating Distribution

| Star Rating | Number of Reviews | Percentage |
|---|---:|---:|
| 1 star | 84 | 42% |
| 2 stars | 24 | 12% |
| 3 stars | 19 | 9.5% |
| 4 stars | 27 | 13.5% |
| 5 stars | 46 | 23% |
| Total | 200 | 100% |

The rating distribution reveals substantial customer dissatisfaction, with 54% of reviews receiving one or two stars. However, 23% of customers provided five-star ratings, suggesting considerable inconsistency in guest experiences.

Management should investigate the differences between positive and negative experiences to identify operational practices that contribute to customer satisfaction.

### Monthly Review Activity

Monthly review activity fluctuated throughout the period between April 2024 and October 2026.

Monitoring review activity over time can help management identify periods that require further investigation. However, review volume alone does not establish whether customer satisfaction improved or declined.

### Review Length Analysis

| Statistic | Number of Words |
|---|---:|
| Written reviews | 126 |
| Mean | 62.39 |
| Standard deviation | 88.07 |
| Minimum | 1 |
| First quartile | 14 |
| Median | 33 |
| Third quartile | 75.75 |
| Maximum | 581 |

The distribution is positively skewed, with most customers providing relatively short comments and a small number writing substantially longer reviews.

The difference between the mean and median demonstrates that long reviews influence the average review length.

Longer reviews may provide more detailed information about guest experiences, making text summarization particularly valuable for hotel management.

### Word Frequency Analysis

The most frequently occurring words include room, hotel, get, place, like, TV, rooms, back, clean, and would.

The dominance of room-related terminology suggests that the physical accommodation experience is a central component of customer feedback.

References to cleanliness and televisions also highlight specific operational areas that management should investigate through more advanced text analytics techniques.

Word frequency alone does not determine whether customers discuss these subjects positively or negatively. Therefore, sentiment analysis and topic modeling are necessary to provide additional context.

### Word Occurrence Heatmap

The heatmap illustrates the presence of frequently occurring terms across individual customer reviews.

This visualization helps identify recurring vocabulary and potential relationships between commonly discussed subjects.

### Business Implications

The exploratory analysis provides several initial recommendations for hotel management:

- Investigate the operational causes of low customer ratings.
- Improve consistency in room quality and guest experiences.
- Examine customer feedback related to cleanliness and room amenities.
- Monitor monthly review activity alongside customer satisfaction indicators.
- Use automated text analytics to process detailed customer complaints more efficiently.

These initial findings establish the foundation for the more advanced analytical techniques presented in the following sections.

### Notebook Reference

All original visualizations, statistical outputs, and Python code are available in the Unit 2 notebook, accessible through the Repository Contents section above.

The notebook includes:

- Rating distribution chart.
- Monthly review activity chart.
- Review length distribution.
- Top 10 most frequent words.
- Word occurrence heatmap.



## Dataset

The dataset contains 200 Google reviews of Econo Lodge
Kansas City Downtown North, collected using Apify.

[Download Dataset](reviews.csv)

