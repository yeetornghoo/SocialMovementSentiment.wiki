The tweets were downloaded by using [Python](https://github.com/yeetornghoo/PythonTweetDownload). \
Dataset Size: 16,874 Records \
Repository Folder: [dataset/blm_minesota](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/blm_minesota) \
Dataset : 
- Tweets from 15 May to 15 July
- Retweet count and favarioute count larger than 20, 
- From Minnesota. 

## Preliminary Check
#### Line Chart - Number of Tweets Per Day
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/01-raw-dataset-count.jpg)

## Process
### Data Cleaning and NLP Tasks
1. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
   - Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/01-post-translate-dataset.csv) (16,143 Records)
   - Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/02-post-cleaning-dataset.csv) 
   - Tokenized and Lemmatized - [03-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/03-post-nlp-dataset.csv) 

2. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
   - Labelled With Standard Sentiment Mode - [04-post-sentiment-True-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/04-post-sentiment-True-dataset.csv)
   - Labelled With Lexicon Own Sentiment Mode - [04-post-sentiment-False-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/04-post-sentiment-False-dataset.csv)

# Sentiment Result
## NRC
### Sum of Sentiment Score By DAY
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/nrc_timeline_all_tweets.png)
### Sum of Sentiment Score By DAY (Intensity > 0.5)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/nrc_timeline_high_intensity_tweets.png)
### Sum of Sentiment Score By HOUR
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/nrc_timeline_hour_all_tweets.png)
### Sum of Sentiment Score By HOUR (Intensity > 0.5)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/nrc_timeline_hour_high_intensity_tweets.png)


## DepechaMood++
### Sum of Sentiment Score By DAY
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/dpm_timeline_all_tweets.png)
### Sum of Sentiment Score By DAY (Intensity > 0.5)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/dpm_timeline_high_intensity_tweets.png)
### Sum of Sentiment Score By HOUR
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/dpm_timeline_hour_all_tweets.png)
### Sum of Sentiment Score By HOUR (Intensity > 0.5)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/dpm_timeline_hour_high_intensity_tweets.png)