# taco-bell-text-analytics.
# Understanding Customer Reviews at Taco Bell

## Business Overview

For this project, I analyzed customer reviews of the Taco Bell located at 6350 NW Barry Road in Kansas City, Missouri. I wanted to understand what customers liked about this location, what caused frustration, and what the restaurant could do to improve their experience.

For a quick-service restaurant, the experience involves more than the food. Customers also expect their orders to be correct, their wait to be reasonable, and employees to treat them respectfully. The reviews helped me examine these parts of the experience together.

I used descriptive statistics, word counts, named entity recognition, sentiment analysis, topic modeling, summarization, and retrieval-augmented generation, or RAG. Each method answered a different question, from how customers rated the restaurant to what they said about specific problems.

[View the combined analysis notebook](notebooks/Customer_Review_Analytics.ipynb)

## Review Dataset

The dataset contains 200 Google Maps reviews collected on November 1, 2026, using Apify. The collection request selected the newest reviews.

Of these 200 reviews, 124 included written comments and 76 contained only a star rating. I used all 200 reviews when calculating the overall average rating. For methods that required text, I used the 124 written comments.

| Dataset Measure | Result |
| --- | ---: |
| Total reviews collected | 200 |
| Reviews with written comments | 124 |
| Reviews without written comments | 76 |
| Percentage containing written comments | 62% |
| Average rating in the sample | 3.245 out of 5 |
| Average written-review length | 46.86 words |
| Median written-review length | 32 words |
| Shortest written review | 2 words |
| Longest written review | 261 words |

At the time of collection, the business listing showed a rating of 3.6 across 1,670 reviews. That is separate from the 3.245 average in my sample of 200 reviews. These figures describe different groups of reviews, so the difference alone does not prove that the restaurant’s performance declined.

The main fields used in the analysis were the star rating, publication date, and review text. Blank comments were treated as missing text rather than neutral feedback.

Although English was requested during collection, the returned dataset included Spanish text. This matters because the English-language models may interpret those comments less accurately.

The dataset also has limits. People choose whether to leave a review, so these comments do not represent every customer. I did not have transaction records, staffing information, or verified waiting times. The findings therefore identify issues worth investigating rather than establish how often those issues occur across all orders.

## Executive Summary

The main finding was that customers had very different experiences at the same location. Positive comments described friendly employees, fresh food, and correctly prepared orders. Negative comments described rude interactions, missing or incorrect items, long waits, and problems with app orders or refunds.

This suggests that consistency is an important area for improvement. The favorable reviews show service practices worth maintaining, while the unfavorable reviews explain where the experience sometimes breaks down.

| Analysis Method | Main Finding | Business Application |
| --- | --- | --- |
| Descriptive statistics | The sample averaged 3.245 stars, with ratings at both ends of the scale | Look beyond the average and investigate why experiences vary |
| Word counts | Customers frequently discussed food, orders, time, and service | Use these areas to guide a closer review of operations |
| Named entity recognition | Reviews included references to staff, organizations, and service periods, but some labels were incorrect | Locate relevant comments while checking the model’s classifications |
| Sentiment analysis | Average language sentiment was slightly positive, but individual scores varied widely | Identify strongly negative feedback and mixed experiences |
| Sentiment and ratings | The Spearman correlation was 0.61 | Use text and ratings together to understand satisfaction |
| Topic modeling | Three themes concerned service and accuracy, drive-thru interactions, and food customization | Organize improvement efforts around recurring discussion areas |
| Summarization | TextRank preserved source wording, while Pegasus sometimes introduced incorrect details | Check summaries against the original comments before acting |
| RAG and keyword analysis | Retrieval surfaced relevant examples; 24 comments contained wait- or time-related words | Use retrieval for reading examples and full-dataset calculations for counting mentions |

## Analysis and Findings

### 1. Descriptive Statistics

The average rating of 3.245 gives a useful starting point, but it does not explain the whole customer experience. The rating chart shows both highly satisfied and highly dissatisfied customers.

![Rating distribution](assets/rating_distribution.png)

For management, this means that improving consistency may be more useful than treating every visit as an average three-star experience. Some customers already receive service they appreciate. The next question is what happens differently during less successful visits.

I also examined how many reviews appeared each month.

![Reviews by month](assets/reviews_by_month.png)

The chart shows when reviews were posted, but it should not be treated as a sales or traffic chart. A month with more reviews does not necessarily mean the restaurant served more customers.

Written comments averaged about 47 words, while the median was 32 words. The difference suggests that a smaller number of long reviews increased the average.

![Review length](assets/review_length.png)

Longer comments can be useful because they often describe several parts of a visit. However, a long review is not automatically more accurate or important than a short one.

### 2. Word Counts

I used a bag-of-words approach to identify frequently used words. This involved converting text to lowercase, removing punctuation and common stopwords, and counting the remaining words.

The most common words included food, taco, order, bell, time, like, service, always, got, and get.

![Most common words](assets/top_words.png)

Words such as “order,” “time,” and “service” helped identify areas to investigate. However, the count alone could not explain whether customers were satisfied. A customer might mention an order because it was correct or because something was missing.

A separate saved table measured the percentage of written comments containing particular words.

| Word | Percentage of Written Comments, Rounded |
| --- | ---: |
| order | 27% |
| time | 18% |
| drive | 17% |
| staff | 13% |
| customer | 11% |

[View the saved word-presence table](tables/saved_word_presence_percentages.csv)

This table came from an earlier saved notebook state. Some of these words were later added to the custom stopword list, so rerunning the current settings may produce a different table.

The word “always” was a useful example of why context matters. It can describe something positive, such as consistently good food, or something negative, such as repeated mistakes. Word counts helped me find discussion areas, while the later methods helped interpret their meaning.

### 3. Named Entity Recognition

I used spaCy to identify named entities, including organizations, people, locations, and references to time.

The historical extraction found at least one entity in 72 of the 200 review rows. It also showed that the restaurant’s name appeared in different forms:

| Business Name Variation | Mentions |
| --- | ---: |
| Taco Bell | 30 |
| taco bell | 6 |
| This Taco Bell | 2 |
| Combined | 38 |

These are mentions, not necessarily 38 separate reviews.

The results also included staff references and eight mentions of “night.” These could help management find comments about employees or service periods, but they require reading the original context.

Manual checking revealed several errors. For example, the model labeled “ALWAYS” as an organization, “Cashier” as a person, and a contraction fragment as a location. Uber Eats also received inconsistent labels.

There was an additional problem in the submitted notebook: one cleaning cell could not find the original CSV and used a small demonstration dataset instead. Its result was excluded from the business findings. The public notebook removes that fallback, but a reliable cleaned entity count still requires rerunning the original data.

This method was most useful as a way to locate comments for further reading. It would not be appropriate to judge employee performance from a small number of automatically extracted names.

[View the provisional original entity chart](assets/entities_by_category_provisional.png)

### 4. Sentiment Analysis

I first used TextBlob to measure the polarity of the written comments. Its average score was approximately 0.120, indicating a slight positive leaning in the language.

I then used VADER, which provides negative, neutral, positive, and compound sentiment scores.

| VADER Measure | Mean | Median |
| --- | ---: | ---: |
| Negative language share | 0.0907 | 0.0490 |
| Neutral language share | 0.7557 | 0.7840 |
| Positive language share | 0.1537 | 0.1040 |
| Compound sentiment | 0.1419 | 0.2603 |

[View the full sentiment statistics](tables/sentiment_statistics.csv)

The compound scores ranged from −0.9701 to 0.9837. This wide range shows why the slightly positive average should not hide the strongly negative comments.

![Compound sentiment distribution](assets/vader_compound.png)

These scores describe language rather than directly measure satisfaction. For example, a high neutral word share does not mean that the customer felt neutral about the visit.

I also examined relationships among the sentiment measures. Positive and neutral shares had a correlation of −0.66, while positive and negative shares had a correlation of −0.40. Some of this relationship reflects how the three language shares approximately add up to one.

[View the sentiment correlation table](tables/sentiment_correlations.csv)

For the business, sentiment scores can help organize feedback for review. They should support reading the comments rather than replace it.

### 5. Topic Modeling

I used CountVectorizer, TF–IDF, and Latent Dirichlet Allocation to identify groups of words that appeared together.

After comparing two-, three-, and four-theme solutions, I selected three themes because they provided a useful way to organize the feedback.

| Theme | Leading Words | Comments Closest to the Theme | Share of Written Comments |
| --- | --- | ---: | ---: |
| Service and accuracy issues | bad, location, rude, still, made, 25, said, asked | 41 | 33.1% |
| Drive-thru and staff interactions | always, friendly, customer, drive, thru, time, go, staff | 49 | 39.5% |
| Food and customization | tacos, right, got, cheese, asked, meat, ordered, go | 34 | 27.4% |

[View topic assignments](tables/topic_assignments.csv)

The theme names are my interpretations of the word groups. Each comment was assigned to its strongest theme, although a single comment could discuss several issues.

The counts should not be read as complaint totals. For example, the drive-thru and staff theme included both favorable and unfavorable experiences.

I also modeled the 30% of comments with the highest negative word share and the 30% with the highest positive word share. Each group contained 37 comments.

The negative group included discussion of rude interactions, missing or incorrect items, and operational problems. The positive group included friendly staff, fresh preparation, and value-related language.

[View the keywords from each modeled group](tables/topic_keywords.csv)

Staff interactions and order handling appeared in both positive and negative feedback. This makes them useful priorities: the restaurant can investigate the failures while also learning from visits that went well.

The topic model was exploratory. It followed the course’s TF–IDF-to-LDA workflow, and the themes were not formally validated. A later version should compare different preprocessing choices and check the assignments against manually reviewed comments.

### 6. Text Summarization

I compared TextRank and Pegasus using the 10 longest five-star comments and the 10 longest one-star comments.

TextRank extracts sentences from the source. Pegasus generates a new summary in its own wording.

| Selected Group | Number of Comments | Original Average Words | TextRank Average Words | Pegasus Average Words |
| --- | ---: | ---: | ---: | ---: |
| Five-star comments | 10 | 71 | 25 | 13 |
| One-star comments | 10 | 166 | 26 | 13 |

[View the saved summary-length table](tables/summary_lengths.csv)

Within this selected group, the one-star comments were about 2.34 times as long as the five-star comments. This suggests that detailed negative feedback can take more time to review. However, these were deliberately selected long comments, so the result should not be generalized to the entire dataset.

TextRank stayed closer to the source wording, although it sometimes selected a sentence that missed the main business issue.

Pegasus produced shorter summaries but made clear factual mistakes. For example, a source review described a Taco Bell mobile breakfast order and staff ensuring the food stayed hot. Pegasus summarized it as:

> I had a great experience at McDonald's today.

In another example, the original review described waiting around 20 minutes, while Pegasus changed the wait to over an hour.

These errors matter because they could lead management to act on information the customer never provided.

[View the saved summary comparison](tables/summary_comparison.csv)

Some saved summarization outputs reflected different settings. I used the numerical table above and identified the conflicting outputs rather than presenting them as one fully consistent run.

For business use, summaries could reduce reading time, but a manager should still be able to open the original comment and verify the details.

### 7. RAG and Review-Based Questions

The final stage used RAG to retrieve comments relevant to a question before attempting an answer.

I used MiniLM embeddings to represent the reviews and FLAN-T5-base to generate responses. The questions focused on staff, order problems, and waiting times.

The initial saved attempt produced an unsupported citation. The revised function checked citation IDs and displayed relevant review excerpts when the generated answer was empty or invalid.

For the wait-time question, the model without reviews answered:

> not very good

With retrieval, the output displayed specific comments about delays and service experiences. This made the evidence easier to inspect, although it did not establish that the generated answers were consistently reliable.

The system retrieved five comments at a time. That is useful for finding examples, but it cannot establish how often an issue appears across the entire dataset.

To measure mentions, I separately searched all 124 written comments for wait- or time-related words. The notebook found 24 matches, or approximately 19.35%.

| Star Rating | Comments Matching the Pattern | Total Written Comments |
| --- | ---: | ---: |
| 1 | 18 | 53 |
| 2 | 4 | 9 |
| 3 | 0 | 5 |
| 4 | 0 | 10 |
| 5 | 2 | 47 |
| Total | 24 | 124 |

[View the wait-mention breakdown](tables/wait_mentions_by_rating.csv)

The rating breakdown was calculated from the saved matched-review table.

These matches are not 24 confirmed restaurant delays. Some words refer to opening hours, and one positive comment describes a delay caused by the customer getting a flat tire. The pattern could also miss complaints phrased differently.

The count is therefore a useful screening measure. The next step would be to read and label the matches before reporting a delay-complaint rate.

## Combining Text Analytics with Numerical Analysis

The clearest example of combining the two approaches was comparing VADER sentiment with star ratings.

The analysis found a Spearman correlation of 0.61 across the 124 written comments.

| Star Rating | Written Comments | Mean Compound Sentiment | Median Compound Sentiment |
| --- | ---: | ---: | ---: |
| 1 | 53 | −0.26 | −0.35 |
| 2 | 9 | 0.15 | 0.00 |
| 3 | 5 | −0.27 | −0.26 |
| 4 | 10 | 0.31 | 0.47 |
| 5 | 47 | 0.60 | 0.72 |

[View the original sentiment-by-rating table](tables/sentiment_by_rating.csv)

![Sentiment by star rating](assets/sentiment_by_rating.png)

Higher ratings generally came with more positive language. However, the relationship was not perfect, and the smaller rating groups need careful interpretation.

One useful example was the five-star comment:

> A little slow but yummy as always

The rating suggests a satisfied customer, while the text identifies a speed concern. Looking only at the rating would miss that detail.

Using both methods gives the restaurant a fuller picture. Ratings summarize how customers judged the visit. Text helps explain the reasons behind that judgment. Statistical comparisons then help check whether a pattern appears across multiple comments.

This combination can help management identify improvement opportunities even among satisfied customers. It can also highlight unusual cases for manual review when the star rating and sentiment score disagree.

To understand whether changes actually improve operations, the restaurant would need to connect these findings with records such as order errors, fulfillment times, and refund resolution. Those records were not available for this project.

## Conclusion and Recommended Actions

My main conclusion is that the restaurant should focus on making the customer experience more consistent. The positive reviews show that customers appreciate friendly service, fresh food, and accurate orders. The negative reviews show where those expectations were not met.

The first operational step should be a final order check before handing food to the customer or delivery driver. Shift leads should check the item count and confirm that customization requests have been followed. Management could track errors and remakes per 100 orders to see whether the process improves.

The next step should be reviewing drive-thru and pickup delays. Rather than relying on the times reported in reviews, the restaurant should measure actual fulfillment times by shift and service channel. Median and 90th-percentile times would help identify both typical waits and unusually long ones.

Customer communication also deserves attention. Employees should use a consistent greeting, confirm orders when needed, and explain problems clearly when an item is unavailable or a customer reports a mistake. Management should also review app availability, closing-hour consistency, and the process for handling duplicate charges or refunds.

Any concerns about cleanliness or food handling should be checked against actual conditions and established inspection procedures. A review can identify something that needs investigation, but it does not establish that an allegation is true.

Finally, management should preserve the service practices praised in positive comments. After checking the original feedback privately, managers could recognize helpful behavior and share those examples across shifts.

Over the following 30 to 60 days, the restaurant should review new comments alongside operational measurements. This would provide a stronger basis for judging progress than average sentiment alone. The analysis identifies where to begin; it does not guarantee a particular increase in ratings or revenue.

## Project Files and Limitations

The accompanying files include a combined notebook, 16 original charts, and 11 CSV tables.

| Folder | Contents |
| --- | --- |
| notebooks | Combined analysis notebook |
| assets | Original charts from the submitted notebooks |
| tables | Saved findings, summary examples, and supporting calculations |
| data | Instructions for supplying the private source CSV |

This report is based on the saved outputs in the submitted notebooks. The full original CSV was not attached, so the complete analysis has not been rerun against all 200 original rows.

A few cells also contained conflicting saved states. The entity-cleaning demonstration result was excluded, and the frequency and summarization differences were identified where relevant.

Personal paths, account links, external identifiers, unnecessary metadata, and execution logs were removed from the public notebook. Names and personal details in retained examples were redacted. Credentials are supplied through environment variables.

To rerun the analysis, provide the original private reviews.csv file with the rating, iso_date, and snippet columns. A new collection would create a different sample and should not be expected to reproduce the historical results exactly.

## Additional Original Charts

<details>
<summary>View supporting charts</summary>

### Word Presence Across Reviews

![Word presence heatmap](assets/word_presence_heatmap.png)

### TextBlob Sentiment

![TextBlob sentiment](assets/textblob_sentiment.png)

### VADER Negative Language Share

![Negative language share](assets/vader_negative.png)

### VADER Positive Language Share

![Positive language share](assets/vader_positive.png)

### VADER Neutral Language Share

![Neutral language share](assets/vader_neutral.png)

### Positive and Negative Language

![Positive versus negative language](assets/positive_vs_negative.png)

### Positive and Neutral Language

![Positive versus neutral language](assets/positive_vs_neutral.png)

### Negative and Neutral Language

![Negative versus neutral language](assets/negative_vs_neutral.png)

### Historical Entity Distribution

This is a provisional snapshot rather than a verified cleaned result.

![Provisional entity distribution](assets/entities_by_category_provisional.png)

### Later Saved Sentiment Histogram

![Later sentiment histogram](assets/rag_sentiment_distribution.png)

</details>

[View the source index for the original charts](tables/evidence_index.csv)
