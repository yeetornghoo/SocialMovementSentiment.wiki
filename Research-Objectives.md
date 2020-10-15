**Hypothesis**: Regardless of the time and location, each social movement has the same pattern of emotion-exchange motif
## Research Objectives
### Research Objective 1: Topic Modeling and Sentiment Analysis
- In most of the social movement, always has grievances toward something. In most of the case it will have support or oppose the grievances. In order to make it more accurate. **TM** (Topic Modeling) method is needed to filter out the tweets by topics.
- Sentiment Analysis / Classification will be executed on the tweets already group by topic. Techniques are GloVe and BERT

### Research Objective 2: Riot Cycle
* To understand from Phycology and Social Science point of view, how the Riot, Social Movement, Civil Uprising Cycle or Stages are. 
* From the Research Objective 1 to identify the cycle/stages. Either use the tweet sentiment as a whole, or use different topic
* Can compare the cycle with the riot from different time and location, for example Ferguson (2014), Baltimore (2015)
* Preliminary Assessment
  * [Black Lives Matter Tweets (Minnesota)](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-(Batch-1))
  * [Black Lives Matter Tweets (Washington D.C)](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-(Batch-2))

### Research Objective 3: Predict Police Cases (Correlation to Sentiment)
From the Research Objective 1 and 2 above, use one of the topic or sentiment trend line to do prediction of police cases reported. Below are the 5 example I investigated.
* [Minneapolis Police Incidents](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset:-Minneapolis-Police-Incident)
* [Minneapolis Police Stops](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset:-Minneapolis-Police-Stops-Dataset)
* [Minneapolis Police Use Of Force](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset:-Minneapolis-Police-Use-of-Force)
* [Minneapolis Shots Fired](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset:-Minneapolis-Shots-Fired)
* [Saint Paul Crime Incidents](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset:--Saint-Paul-Crime-Incidents)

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