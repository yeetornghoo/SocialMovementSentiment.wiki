# Dataset Detail
The tweets were downloaded by using [Python](https://github.com/yeetornghoo/PythonTweetDownload). \
Dataset Size: 36,677 Records \
Repository Folder: [dataset/blm_washington](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/blm_washington) \
Dataset : Tweets from 01 April to 30 june, Washington D.C. 


# Dataset Preparation
###  I. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
- Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/01-post-translate-dataset.csv)
- Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/02-post-cleaning-dataset.csv) 
- Fixed Spelling - [03-post-spelling-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/03-post-spelling-dataset.csv) 
- Tokenized and Lemmatized - [04-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/03-post-nlp-dataset.csv) 

### II. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
- Labeled by NRC Sentiment - [05-post-sentiment-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/05-post-sentiment-dataset.csv) (16,212 Records)

# Sentiment Result
The dataset is classified by the NRC Lexicon Libraries. Below are the several method to compare the results
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/tweet_count.png)

## Assess the NRC labeled Sentiment

#### Line Plot - Full Dataset Date Range
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/individual/nrc/lineplot/score_lineplot_by_day_with_intensity_linear.png)

#### Line Plot - Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/individual/nrc/lineplot/score_lineplot_by_day_by_period_linear.png)

#### Line Plot (Log) - Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/individual/nrc/lineplot/score_lineplot_by_day_by_period_log.png)

#### Line Plot - Split by Mood & Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/individual/nrc/lineplot/score_lineplot_by_day_by_period_facetgrid.png)

#### Density Plot - Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/individual/nrc/kdeplot/score_kdeplot_by_day.png)

#### Density Plot - Split by Mood & Focus On Social Movement Date (25 May 2020 - 05 June 2020)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/individual/nrc/kdeplot/score_kdeplot_by_day_facetgrid.png)


## Sentiment Score Distribution
#### Fear
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/fear_bell_curve.png)
#### Anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/anger_bell_curve.png)
#### Sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/sadness_bell_curve.png)
#### Trust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/trust_bell_curve.png)
#### Joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/joy_bell_curve.png)
#### Surprise
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/surprise_bell_curve.png)
#### Anticipation
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/anticipation_bell_curve.png)
#### Disgust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/disgust_bell_curve.png)

## Word Distribution
#### Fear
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/adj_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/verb_fear_word_viz.png)
#### Anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/adj_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/verb_anger_word_viz.png)
#### Sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/adj_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/verb_sadness_word_viz.png)
#### Trust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/adj_trust_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/verb_trust_word_viz.png)
#### Joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/adj_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/verb_joy_word_viz.png)
#### Surprise
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/adj_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/verb_surprise_word_viz.png)
#### Anticipation
![](https://github.com/yeetorngho
o/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/adj_anticipation_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/verb_anticipation_word_viz.png)
#### Disgust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/adj_disgust_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/verb_disgust_word_viz.png)

# Prepare Baseline Dataset

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/baseline/0_dataset_sentiment_count.png)

## Experiment 01

| Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| MultinomialNB with BOW |  0.6346 |  0.223 |  0.5873 |  0.1989 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/validation/0_preliminary/bow_multinomialnb_confusion_matrix.png) |
| SVN with BOW |  0.661 |  0.2812 |  0.7042 |  0.2366 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/validation/0_preliminary/bow_svn_confusion_matrix.png) |
| LinearSVC with BOW |  0.797 |  0.6518 |  0.7691 |  0.5895 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/validation/0_preliminary/bow_linearsvc_confusion_matrix.png) |
| MultinomialNB with TF-IDF |  0.5871 |  0.0925 |  0.0734 |  0.125 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/validation/0_preliminary/tf-idf_multinomialnb_confusion_matrix.png) |
| SVN with TF-IDF |  0.7024 |  0.3689 |  0.708 |  0.2988 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/validation/0_preliminary/tf-idf_svn_confusion_matrix.png) |
| LinearSVC with TF-IDF |  0.8108 |  0.6678 |  0.8718 |  0.5686 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/blm_washington/img/validation/0_preliminary/tf-idf_linearsvc_confusion_matrix.png) |

