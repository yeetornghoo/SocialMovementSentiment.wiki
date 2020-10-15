# Overall
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/wiki/overall-method.png)

## Part 1
From data collection, preparation, sentiment classification and label raw data

### Data Collection
- Combine 3 labeled datasets and 2 unlabeled datasets to build training dataset
- Labeled datasets: 
  - Each of the datasets has different mood class, need to combine them to a [standard mood] 
  - ❓ It is okay to ignore some mood not in Plutchik's. [Refer Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Datasets#benchmark-dataset) 
- Unlabeled datasets: 
  - First use SQL to extract only high retweet and favorite tweets (high impact), 
  - Find the mood class and intensity by using NRC. [Refer dataset](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Datasets#primary-dataset)
  - Use pandas to filter intensity score < x (May be the top 25% on the bell curve)
### Data Preparation
Standard Data Cleaning and NLP steps ([here](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning))
### Topic Modeling
- [LR](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Literature-Review-Topic-Modeling)
- Will try 3 approaches **DTM** (Dynamic Topic Models), **CTTM** (Continuous-Time Topic Modeling), and **SATM** (Self-Aggregating Topic Models)
### Sentiment Analysis
- [LR](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Literature-Review-Sentiment-Analysis)
- Will try Glove and BERT, Hybrid Method (NRC and ML)


## Part 2
This section is to understanding the social movement cycle by using statistic method. According to the [LR](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Literature-Review-Emotion-of-Protest), especially **Doron Shultziner**. He proposed that the cycle should have 3 stages (Origin, Protest, Outcome). The mood and sequence that he described (`Anger`, `Fear`, and `Sad`) are quite similar to my preliminary check on [Minnesota tweets](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-(Batch-1)). I think I can continue on this direction to make sure the Part A above is accurate and label the mood on more tweets. Use Statistic method (Time Serues, Anova? TBC) to prove it. (Show Dr by using Tableau)

## Part 3
This section is to do prediction on police related data. some simple tests are executed and result are recorded below
- [Secondary Dataset: Saint Paul Crime Incidents](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset:--Saint-Paul-Crime-Incidents)
- [Secondary Dataset: Minneapolis Police Stops Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset:-Minneapolis-Police-Stops-Dataset)
- [Secondary Dataset: Minneapolis Police Use of Force](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset:-Minneapolis-Police-Use-of-Force)
- [Secondary Dataset: Minneapolis Shots Fired](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset:-Minneapolis-Shots-Fired)
- [Fatal Encounters](https://fatalencounters.org/), [Sample dataset](https://docs.google.com/spreadsheets/d/1dKmaV_JiWcG8XBoRgP8b4e9Eopkpgt7FL7nyspvzAsE/edit#gid=0)