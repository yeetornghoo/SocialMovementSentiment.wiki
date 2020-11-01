# Dataset Detail
Dataset: https://data.world/crowdflower/sentiment-analysis-in-text \
Dataset Size: 40,000 Records \
Repository Folder: dataset/labeled/crownflower

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (39,230 Records)
* Step 2: Data Cleaning (39,230 Records) 
* Step 3: Spelling Correction (39,230 Records) 
* Step 4: Rename the columns name to Plutchik's (39,230 Records) 
* Step 5: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/baseline-dataset.csv)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/data_access/0_dataset_sentiment_count.png)

# Lexicon Test
The dataset is executed by using [Lexicon](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon). Table below shows the comparison of the original mood and newly labeled mood.

| Dataset | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| surprise (2,159) 🤏 |  |  |  |
| anger (109) 🤏 |  |  |  |
| sadness (5,114) 🤏 |  |  |  |
| fear (8,369) 🤏 `worry` |  |  |  |
| joy (5,089) 🤏 `happiness` |  |  |  |
| disgust (1,303) 🤏 `hate` |  |  |  |
| boredom (178) |  |  |  |
| empty (795) |  |  |  |
| enthusiasm (744) |  |  |  |
| fun (1,746) |  |  |  |
| love (3,7963) |  |  |  |
| neutral (8,348) |  |  |  |
| relief (1,513) |  |  |  |


### Accuracy Check
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_nrc.png)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_dpm.png)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_esn.png)

## References / Citation


***

# Data Analysis
This section is to understand the data

File: [Google Colab](https://colab.research.google.com/drive/16oRybSswzjDxl7ktpxam345BsjdJRaxU?usp=sharing)


### surprise 
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/surprise_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/surprise_wordcloud.png)

### anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/anger_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/anger_wordcloud.png)

### sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/sadness_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/sadness_wordcloud.png)

### fear
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/fear_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/fear_wordcloud.png)

### joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/joy_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/joy_wordcloud.png)

### disgust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/disgust_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/disgust_wordcloud.png)

***

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01
URL: [Google Colab 01](https://colab.research.google.com/drive/1jrXTKiU_7zgHq2qqQlOIpiAzroq2OIrh?usp=sharing)

| Experiment | Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 01 | 9:1, BOW, MultinomialNB | 0.47 | 0.24 | 0.33 | 0.26 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bow_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, BOW, SVN| 0.43 | 0.28 | 0.39 | 0.28 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bow_SVN_confusion_matrix.png) |
| 01 | 9:1, BOW, Linear | 0.45 | 0.32 | 0.33 | 0.31 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bow_LinearSVC_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, MultinomialNB | 0.44 | 0.17 | 0.23 | 0.21 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/tdidf_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, SVN| 0.46 | 0.30 | 0.41 | 0.29 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/tdidf_SVN_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, Linear | 0.47 | 0.32 | 0.35 | 0.31 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/tdidf_LinearSVC_confusion_matrix.png) |
| | | | | | | |
| | | | | | | |

