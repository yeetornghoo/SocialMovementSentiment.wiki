
## Propose Methods
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/wiki/lr/mwthod-01-dataset.jpg)
### Data Collection
- Combine 3 labeled datasets and 2 unlabeled datasets to build training dataset
- Labeled datasets: Each of the datasets has different mood class. Need to combine them to a standard mood
- Unlabeled datasets: 
  - First use SQL to extract only high retweet and favorite tweets (high impact), 
  - Find the mood class and intensity by using NRC. 
  - Use pandas to filter intensity score < x (May be the top 25% on the bell curve)
### Data Preparation
Standard Data Cleaning and NLP steps ([here](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning))
### Topic Modeling
- [LR](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Literature-Review-Topic-Modeling)
- Will try 3 approaches **DTM** (Dynamic Topic Models), **CTTM** (Continuous-Time Topic Modeling), and **SATM** (Self-Aggregating Topic Models)
### Sentiment Analysis
- [LR](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Literature-Review-Sentiment-Analysis)
- Will try 3 Glove and BERT