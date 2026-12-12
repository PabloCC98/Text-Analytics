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
## 6. Sentiment Analysis (Unit 4)

### Methodology

Sentiment analysis was performed using the VADER Sentiment Intensity Analyzer from the NLTK library.

The 126 written reviews were evaluated using four sentiment indicators: negative, neutral, positive, and compound sentiment. The compound score ranges from -1 (extremely negative) to +1 (extremely positive).

Histograms, density plots, correlation analysis, and boxplots were used to examine sentiment distributions and relationships.

### Sentiment Results

| Sentiment Metric | Mean | Standard Deviation |
|---|---:|---:|
| Negative | 0.1088 | 0.1349 |
| Neutral | 0.7301 | 0.1965 |
| Positive | 0.1611 | 0.2124 |
| Compound | -0.0394 | 0.6775 |

The average compound sentiment was slightly negative. However, the high standard deviation and bimodal distribution indicate substantial polarization between positive and negative customer experiences.

The minimum compound score was -0.9890, while the maximum was 0.9772.

The relatively high neutral sentiment component reflects the descriptive and objective language used by customers when discussing their experiences.

### Sentiment Correlation Analysis

| Variables | Correlation |
|---|---:|
| Positive vs. Neutral | -0.78 |
| Positive vs. Negative | -0.43 |
| Positive vs. Compound | 0.68 |
| Negative vs. Compound | -0.56 |
| Neutral vs. Compound | -0.35 |

Positive sentiment showed the strongest correlation with compound sentiment. The moderate negative relationship between positive and negative sentiment also demonstrates that individual reviews can contain both praise and complaints.

### Business Implications

The polarized sentiment distribution suggests that the hotel struggles to deliver consistent customer experiences.

Management should investigate the operational differences between highly positive and highly negative reviews rather than relying exclusively on average sentiment scores.

Sentiment analysis can also help management prioritize negative feedback, identify mixed customer experiences, and monitor improvements over time.

### Notebook Reference

The original sentiment histograms, density plots, correlation matrices, boxplots, and Python code are available in the Unit 4 notebook through the Repository Contents section.


## 7. Topic Modeling (Unit 5)

### Methodology

Topic modeling was conducted using CountVectorizer, TF-IDF, and Latent Dirichlet Allocation (LDA).

English stop words and additional generic terms, including good, great, nice, best, bar, place, and awesome, were removed to improve topic interpretability.

Models containing two, three, and four topics were evaluated for the complete dataset. Three topics were selected based on their interpretability and relevance to hotel operations.

Additional analyses were conducted separately on the 30% of reviews with the highest negative sentiment scores and the 30% with the highest positive sentiment scores.

### Topics Identified in All Reviews

| Topic | Description | Reviews | Percentage |
|---|---|---:|---:|
| 1 | Room Quality and Management Issues | 49 | 38.89% |
| 2 | Value and Service Excellence | 33 | 26.19% |
| 3 | Breakfast, Check-in and Customer Dissatisfaction | 44 | 34.92% |
| Total | | 126 | 100% |

Each review was assigned to its dominant topic based on the highest topic membership score.

The results indicate that room quality, management responsiveness, customer service, breakfast availability, and check-in procedures are central components of customer experiences.

### Topics in the Most Negative Reviews

The 37 reviews with the highest negative sentiment scores were analyzed separately. All 37 contained negative sentiment vocabulary.

| Topic | Main Findings |
|---|---|
| Room Cleanliness and Safety Concerns | Dirty rooms, poor hygiene, equipment problems, and safety concerns |
| Rude Front Desk and Office Staff | Negative interactions with employees and poor customer service |
| Poor Service and Theft Risks | Reported security incidents, service failures, and concerns about personal belongings |

These findings highlight cleanliness, customer service, and guest safety as important areas requiring management attention.

Reported security incidents should be investigated and independently verified before operational or disciplinary decisions are made.

### Topics in the Most Positive Reviews

The 37 reviews with the highest positive sentiment scores were also analyzed.

| Topic | Main Findings |
|---|---|
| Excellent Staff and Comfortable Experience | Helpful employees, comfortable rooms, and positive service experiences |
| Clean Rooms and Good Value | Clean accommodations, friendly staff, and perceived value |
| Budget-Friendly and Secure Stay | Affordable accommodation and positive perceptions of safety |

Customer service and room cleanliness appeared in both positive and negative feedback, suggesting inconsistent performance in these operational areas.

### Business Implications

Topic modeling allows hotel management to identify recurring operational issues without manually reading every customer review.

The findings suggest that improving service consistency, room cleanliness, maintenance, and communication regarding hotel amenities could address several important sources of customer dissatisfaction.

Positive feedback should also be used to identify successful operational practices that can be replicated across the hotel.

### Notebook Reference

The original topic modeling outputs, keyword distributions, representative reviews, topic membership tables, and Python code are available in the Unit 5 notebook through the Repository Contents section.


## 8. Text Summarization (Unit 6)

### Methodology

Two text summarization techniques were compared using 20 selected customer reviews: the 10 longest five-star reviews and the 10 longest one-star reviews.

TextRank was used for extractive summarization, selecting important sentences directly from the original reviews.

Pegasus (google/pegasus-xsum) was used for abstractive summarization, generating concise summaries using its own wording.

| Model | Parameters |
|---|---|
| TextRank | 2 sentences and 10 key phrases |
| Pegasus | Minimum 10 tokens and maximum 40 tokens |

### Summarization Results

The following table presents the average review and summary lengths in words, rounded to whole numbers.

| Review Group | Original Reviews | TextRank | Pegasus |
|---|---:|---:|---:|
| Highest-rated reviews | 36 | 30 | 12 |
| Lowest-rated reviews | 271 | 58 | 17 |

The lowest-rated reviews were considerably longer than the highest-rated reviews within the selected sample.

TextRank reduced the average length of the lowest-rated reviews from 271 to 58 words, while Pegasus reduced it to approximately 17 words.

### Comparison of Techniques

| Characteristic | TextRank | Pegasus |
|---|---|---|
| Approach | Extractive | Abstractive |
| Output | Original sentences | Newly generated text |
| Summary length | Longer | Shorter |
| Preservation of original wording | High | Lower |
| Risk of introducing unsupported information | Lower | Higher |
| Main business application | Detailed complaint investigation | Rapid management reporting |

TextRank preserved the original customer language and specific operational details. Pegasus generated shorter and more readable summaries but occasionally introduced information that was not supported by the original review.

### Business Findings

The highest-rated review summaries emphasized helpful staff, convenient location, and positive customer service.

The lowest-rated review summaries highlighted poor property conditions, cleanliness issues, equipment failures, and negative interactions with front desk employees.

One example of a Pegasus-generated summary was:

"Customers have complained about the poor standard of service at the hotel."

Although this summary is concise, it provides fewer operational details than the original customer review.

### Business Implications

Hotel management could use automated summarization to reduce the time required to review lengthy customer complaints.

Pegasus could support rapid executive reporting, while TextRank could preserve more detailed evidence for maintenance investigations and customer complaint resolution.

Generated summaries should be verified against the original reviews before important operational decisions are made.

### Notebook Reference

The original reviews, generated summaries, model settings, comparison tables, and Python code are available in the Unit 6 notebook through the Repository Contents section.


## 9. Retrieval-Augmented Generation (Unit 7)

### Methodology

Retrieval-Augmented Generation (RAG) was implemented to develop an AI-powered customer feedback analysis tool.

The system combined two models:

- all-MiniLM-L6-v2 for semantic embeddings and information retrieval.
- Qwen2.5-3B-Instruct for natural language answer generation.

The 126 written reviews were converted into vector representations. Cosine similarity was used to retrieve the reviews most relevant to each management question.

The language model then generated answers based on the retrieved reviews, including references to their review IDs.

### Semantic Similarity

Semantic embeddings allow the system to identify similar meanings even when customers use different vocabulary.

| Sentence Comparison | Cosine Similarity |
|---|---:|
| Dirty room and bad smell vs. unclean accommodation and unpleasant odor | 0.58 |
| Dirty room and bad smell vs. great location and recommendation | 0.03 |

The results demonstrate that semantic retrieval can identify related customer experiences beyond exact keyword matching.

### Traditional AI vs. RAG

| Characteristic | Traditional AI | RAG |
|---|---|---|
| Access to hotel-specific reviews | No | Yes |
| Business-specific answers | Limited | Yes |
| Review references | No | Yes |
| Evidence verification | Limited | Available through cited reviews |
| Operational usefulness | General guidance | Specific customer feedback |

Without access to the review dataset, the language model provided generic recommendations to consult external review platforms.

With RAG, the system identified specific customer experiences and operational concerns directly from the hotel's review dataset.

### Examples of Business Questions

| Management Question | Findings |
|---|---|
| What do customers say about room cleanliness? | Retrieved reviews included positive comments about clean rooms, alongside complaints about curtains and advertised breakfast. |
| What do customers say about a specific staff member? | The retrieved feedback highlighted excellent customer service and a smooth check-in experience. |
| What do happy customers mention most? | Cleanliness, comfort, relaxation, and good customer service. |
| Are there complaints about appointments? | No relevant complaints were identified in the retrieved reviews. |

These examples demonstrate how management can obtain targeted qualitative insights without manually searching the entire review dataset.

However, retrieved reviews represent a limited selection and should not automatically be interpreted as representative of all customer experiences.

### Limitations of RAG for Quantitative Analysis

The system was tested using a question about the number of customers complaining about prices.

| Analytical Approach | Result |
|---|---|
| RAG retrieving 5 reviews | 3 reported complaints |
| RAG retrieving 30 reviews | Returned 14 review references |
| Keyword search across all written reviews | 23 reviews mentioning price-related terms |
| Keyword search across 1- and 2-star written reviews | 17 out of 91 reviews |

The keyword search identified 23 of 126 written reviews containing price-related terminology.

However, mentioning price does not necessarily indicate a complaint. Manual validation would be required to establish the exact number of price-related complaints.

These findings demonstrate that RAG is more appropriate for qualitative questions, while traditional statistical and computational methods remain necessary for accurate dataset-wide measurements.

### Business Implications

A RAG-based dashboard could help hotel management investigate customer complaints, identify service strengths, evaluate room amenities, and retrieve relevant feedback more efficiently.

Review citations allow management to verify generated answers against the original evidence.

Human supervision remains necessary because RAG can produce incomplete or unsupported conclusions, particularly when questions require comprehensive numerical analysis.

### Notebook Reference

The original semantic similarity results, management questions, generated answers, citation checks, quantitative comparisons, and Python code are available in the Unit 7 notebook through the Repository Contents section.


## 10. Integration of Text Analytics and Statistical Analysis

One of the main objectives of this project was to combine unstructured customer feedback with numerical customer ratings.

Sentiment analysis converted written reviews into numerical compound sentiment scores, allowing statistical comparisons with traditional star ratings.

### Sentiment by Star Rating

| Star Rating | Written Reviews | Mean Compound Sentiment | Median Compound Sentiment |
|---|---:|---:|---:|
| 1 star | 75 | -0.32 | -0.49 |
| 2 stars | 16 | -0.23 | -0.36 |
| 3 stars | 5 | 0.50 | 0.76 |
| 4 stars | 8 | 0.63 | 0.70 |
| 5 stars | 22 | 0.70 | 0.81 |

The results show that average compound sentiment generally increases with star ratings.

The Spearman correlation between star ratings and compound sentiment was 0.59, indicating a moderately strong positive monotonic relationship.

However, the relationship was not perfect.

For example, three-star reviews had a higher median compound sentiment (0.76) than four-star reviews (0.70), despite receiving lower numerical ratings.

This finding should be interpreted cautiously because the three-star and four-star groups contained only five and eight written reviews, respectively.

### Why Combining Both Methods Matters

| Numerical Analysis | Text Analytics |
|---|---|
| Measures overall customer satisfaction | Explains the reasons behind satisfaction |
| Identifies rating distributions | Identifies recurring operational issues |
| Measures relationships between variables | Provides context for statistical findings |
| Tracks performance over time | Identifies specific customer concerns |
| Quantifies dissatisfaction | Supports targeted operational improvements |

A numerical rating alone cannot explain whether a customer was dissatisfied because of cleanliness, customer service, safety, maintenance, or unavailable amenities.

Text analytics provides this additional context, allowing management to understand not only how many customers are dissatisfied but also why.

The combination of both approaches enables the hotel to prioritize operational improvements based on measurable customer dissatisfaction and specific qualitative evidence.

### Additional Example: Price-Related Feedback

The RAG analysis was complemented by traditional keyword counting.

| Metric | Result |
|---|---:|
| Written reviews mentioning price-related terms | 23 of 126 |
| Percentage of written reviews | 18.25% |
| Low-rated written reviews mentioning price-related terms | 17 of 91 |
| Percentage of low-rated written reviews | 18.68% |

These results demonstrate how statistical analysis can measure the prevalence of a subject, while text analytics can investigate the context and meaning of individual mentions.

Together, these techniques can help management evaluate perceived value and investigate whether customer expectations are consistent with the hotel's pricing and service quality.


## 11. Conclusion and Operational Recommendations

### Conclusion

This project demonstrates how statistical analysis and Natural Language Processing can transform unstructured customer reviews into actionable business intelligence.

The analysis of 200 customer reviews revealed an average rating of 2.64 out of 5, with 54% receiving one or two stars.

The six analytical techniques identified several recurring operational concerns, including room cleanliness, maintenance, customer service, safety, breakfast availability, and consistency in guest experiences.

Positive reviews also demonstrated that the hotel can provide satisfactory experiences through friendly staff, comfortable rooms, and affordable accommodation.

The coexistence of positive and negative feedback regarding similar operational areas suggests that service consistency is an important challenge.

### Recommended Operational Action Plan

| Priority | Operational Area | Recommended Action | Suggested KPI |
|---|---|---|---|
| Critical | Room Cleanliness | Implement standardized room inspections and housekeeping checklists | Room inspection pass rate |
| Critical | Guest Safety | Investigate reported security incidents and review safety procedures | Reported security incidents |
| High | Customer Service | Provide front desk training in communication and complaint resolution | Customer service complaint rate |
| High | Maintenance | Establish preventive maintenance procedures for room equipment and facilities | Maintenance resolution time |
| High | Advertised Amenities | Ensure advertised services match actual availability | Amenity-related complaints |
| Medium | Service Consistency | Identify and replicate practices associated with positive guest experiences | Guest satisfaction rating |
| Medium | Customer Feedback | Implement regular sentiment and topic monitoring | Average compound sentiment |
| Medium | Management Reporting | Develop a RAG-based customer feedback dashboard with human verification | Review analysis time |

### Implementation Roadmap

**Short Term (0–30 Days)**

- Inspect room cleanliness and equipment.
- Investigate reported safety concerns.
- Address recurring maintenance problems.
- Review front desk complaint-handling procedures.
- Verify that advertised amenities are available.

**Medium Term (30–90 Days)**

- Implement customer service training.
- Standardize housekeeping and maintenance procedures.
- Establish operational performance indicators.
- Monitor recurring customer complaints.

**Long Term (90+ Days)**

- Develop an automated customer feedback monitoring system.
- Implement a RAG-based management dashboard.
- Track changes in star ratings, sentiment, and recurring topics.
- Evaluate the effectiveness of operational improvements using new customer reviews.

### Final Remarks

The main contribution of this project is the integration of multiple analytical techniques into a unified business intelligence framework.

Traditional statistics provide measurable performance indicators, while text analytics explains the underlying customer experiences that influence those indicators.

By combining these approaches, Econo Lodge Kansas City Downtown North can develop a more evidence-based strategy for improving operational efficiency, customer satisfaction, service quality, and online reputation.

The proposed recommendations and performance indicators provide a foundation for continuous improvement and future evaluation.

All original analytical outputs, charts, tables, visualizations, and Python notebooks are accessible through the repository links below.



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

