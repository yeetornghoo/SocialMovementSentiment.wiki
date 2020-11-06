# Dataset Detail
The tweets were downloaded by using [Python](https://github.com/yeetornghoo/PythonTweetDownload). \
Dataset Size: 16,874 Records \
Repository Folder: [dataset/blm_davideantonio](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio) \
Dataset: 
- `Tweets from 15 May to 15 July`
- `Retweet count and favorite count larger than 20`
- `From Minnesota`

# Dataset Preparation
###  I. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
- Filtered by only English - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_minesota/01-post-translate-dataset.csv)
- Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/02-post-cleaning-dataset.csv) 
- Fixed Spelling - [03-post-spelling-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/03-post-spelling-dataset.csv) 
- Tokenized and Lemmatized - [04-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/03-post-nlp-dataset.csv) 

### II. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
- Labeled by NRC Sentiment - [05-post-sentiment-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/05-post-sentiment-dataset.csv) (16,212 Records)

# Preliminary Check
Following line chart shows the number of tweets by day. The higher peak is approximately 25k tweets around 28-30 May 2020. There are few days need to remember in order to understand the chart:
-  25 May - Death of George Floyd
-  28 May - Declared State Emergency
-  30 May - Unrest Subside
-  31 May - National Guard Troops Involved

# Sentiment Result
The dataset is classified by the NRC Lexicon Libraries. Below are the several method to compare the results
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/tweet_count.png)

## Assess the NRC labeled Sentiment

#### Line Plot - Full Dataset Date Range
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/individual/nrc/lineplot/score_lineplot_by_day_with_intensity_linear.png)

#### Line Plot - Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/individual/nrc/lineplot/score_lineplot_by_day_by_period_linear.png)

#### Line Plot (Log) - Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/individual/nrc/lineplot/score_lineplot_by_day_by_period_log.png)

#### Line Plot - Split by Mood & Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/individual/nrc/lineplot/score_lineplot_by_day_by_period_facetgrid.png)

#### Density Plot - Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/individual/nrc/kdeplot/score_kdeplot_by_day.png)

#### Density Plot - Split by Mood & Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/individual/nrc/kdeplot/score_kdeplot_by_day_facetgrid.png)


## Sentiment Score Distribution
#### Fear
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/fear_bell_curve.png)
#### Anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/anger_bell_curve.png)
#### Sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/sadness_bell_curve.png)
#### Trust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/trust_bell_curve.png)
#### Joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/joy_bell_curve.png)
#### Surprise
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/surprise_bell_curve.png)
#### Anticipation
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/anticipation_bell_curve.png)
#### Disgust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/disgust_bell_curve.png)

## Word Distribution
#### Fear
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/adj_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/verb_fear_word_viz.png)
#### Anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/adj_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/verb_anger_word_viz.png)
#### Sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/adj_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/verb_sadness_word_viz.png)
#### Trust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/adj_trust_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/verb_trust_word_viz.png)
#### Joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/adj_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/verb_joy_word_viz.png)
#### Surprise
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/adj_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/verb_surprise_word_viz.png)
#### Anticipation
![](https://github.com/yeetorngho
o/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/adj_anticipation_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/verb_anticipation_word_viz.png)
#### Disgust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/adj_disgust_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/verb_disgust_word_viz.png)

# Prepare Baseline Dataset

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_davideantonio/img/baseline/0_dataset_sentiment_count.png)
