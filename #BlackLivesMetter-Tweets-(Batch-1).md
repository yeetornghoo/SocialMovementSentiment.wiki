The tweets were downloaded by using [Python](https://github.com/yeetornghoo/PythonTweetDownload). \
Dataset Size: 16,874 Records \
Repository Folder: [dataset/blm_minesota](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/blm_minesota) \
Dataset: 
- `Tweets from 15 May to 15 July`
- `Retweet count and favarioute count larger than 20`
- `From Minnesota`

## Process
### Data Cleaning and NLP Tasks
#### I. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
- Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/01-post-translate-dataset.csv)
- Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/02-post-cleaning-dataset.csv) 
- Fixed Spelling - [03-post-spelling-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/03-post-spelling-dataset.csv) 
- Tokenized and Lemmatized - [04-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/03-post-nlp-dataset.csv) 

#### II. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
- Labeled by NRC Sentiment - [05-post-sentiment-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/05-post-sentiment-dataset.csv) (16,212 Records)

## Preliminary Check
Following line chart shows the number of tweets by day. The higher peak is approximately 25k tweets around 28-30 May 2020. There are few days need to remember in order to understand the chart:
-  25 May - Death of George Floyd
-  28 May - Declared State Emergency
-  30 May - Unrest Subside
-  31 May - National Guard Troops Involved

# Sentiment Result
The dataset is classified by the NRC Lexicon Libraries. Below are the several method to compare the results
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/tweet_count.png)

### Assess the NRC labeled Sentiment

#### Line Plot - Full Dataset Date Range
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/lineplot/score_lineplot_by_day_with_intensity_linear.png)

#### Line Plot - Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/lineplot/score_lineplot_by_day_by_period_linear.png)

#### Line Plot (Log) - Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/lineplot/score_lineplot_by_day_by_period_log.png)

#### Line Plot - Split by Mood & Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/lineplot/score_lineplot_by_day_by_period_facetgrid.png)

#### Density Plot - Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/score_kdeplot_by_day.png)

#### Density Plot - Split by Mood & Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/score_kdeplot_by_day_facetgrid.png)


# More Visualization
## WordClouds
#### Adjective
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/wordcloud/adj_wordclould.png)
#### Noun
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/wordcloud/noun_wordclould.png)
#### Propn
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/wordcloud/propn_wordclould.png)
#### Verb
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/wordcloud/verb_wordclould.png)
## NRC Contour By Mood
### Anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_anger.png)
### Disgust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_disgust.png)
### Fear
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_fear.png)
### Joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_joy.png)
### Sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_sadness.png)
### Surprise
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_surprise.png)


### Trust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_trust.png)