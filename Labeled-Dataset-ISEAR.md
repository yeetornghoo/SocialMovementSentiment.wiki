# Dataset Detail
Name: International Survey on Emotion Antecedents and Reactions
Dataset: https://github.com/PoorvaRane/Emotion-Detector/blob/master/ISEAR.csv \
Dataset Size: 7,516 Records \
Repository Folder: dataset/labeled/ISEAR

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (7,514 Records)
* Step 2: Data Cleaning (7,514 Records)
* Step 3: Spelling Correction (7,514 Records)
* Step 4: Rename the columns name to Plutchik's (5,393 Records) 
* Step 5: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/baseline-dataset.csv)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/0_dataset_sentiment_count.png)

# Baseline Dataset Visualization

## Verb
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/verb_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/verb_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/verb_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/verb_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/verb_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/verb_disgust_word_viz.png)

## Adjective
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/adj_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/adj_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/adj_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/adj_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/adj_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/baseline/adj_disgust_word_viz.png)

# Lexicon Test
The dataset is executed by using [Lexicon](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon). Table below shows the comparison of the original mood and newly labeled mood.

| Dataset | NRC | DepecheMood++ | Emo SenticNet |
| ------------- | ------------- | ------------- | ------------- |
| anger (1,079) 🤏 | anger (254) | angry (89) | anger (1) |
| disgust (1,066) 🤏 | disgust (164) | | |
| fear (1,075) 🤏 | fear (370) | afraid (49) | fear (8) |
| joy (1,091) 🤏 | joy (416) | happy (7) | joy (6968) |
| sadness (1,082) 🤏 | sadness (435) | sad (280) | sadness (165) |
| guilt (1,050) |  | | |
| shame (1,071) |  | | |
| | anticipation (853) | | |
| | surprise (150) | | surprise (3) |
| | trust (1,804) | | |
| | | amused (711) | |
| | | annoyed (267) | |
| | | dontcare (162) | |
| | | inspired (5599) | |

### Accuracy Check
Highlight in Yellow : Matched | Red is the highest
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bar_isear_vs_nrc.png)
From the image below, NRC is good in detecting `fear`, `joy`, and `sadness`
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/nrc_ori_labeled_comparison.jpg)
From the image below, you can see the `joy` and `trust` has relatively high score (outlier) 
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/nrc_labeled_boxplot.jpg)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bar_isear_vs_dpm.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/dpm_ori_labeled_comparison.jpg)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/dpm_labeled_boxplot.jpg)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bar_isear_vs_esn.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/esn_ori_labeled_comparison.jpg)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/esn_labeled_boxplot.jpg)

# Conclusion
* For dataset ISEAR, NRC perform better in this preliminary 
* `guilt` (1,050) and `shame` (1,071) will be excluded form training dataset

## References / Citation
- 2020 - [GoEmotions: A Dataset of Fine-Grained Emotions](https://www.aclweb.org/anthology/2020.acl-main.372.pdf)
- 2020 - [Measuring Emotions in the COVID-19 Real World Worry Dataset](https://arxiv.org/abs/2004.04225)
- 2020 - [What Sparks Joy: The AffectVec Emotion Database](https://dl.acm.org/doi/abs/10.1145/3366423.3380068)
- 2019 - [Emotions in texts](https://pubs.ascee.org/index.php/businta/article/view/256)
- 2019 - [Crowdsourcing and Validating Event-focused Emotion Corpora for German and English](https://arxiv.org/abs/1905.13618)
- 2019 - [Classifying Text-Based Emotions Using Logistic Regression](https://vfast.org/journals/index.php/VTCS/article/view/551)

***

# Data Analysis
This section is to understand the data

File: [Google Colab](https://colab.research.google.com/drive/1WIx3RXgc3-VM79UirN2ux5hiB6eG7Fe3?usp=sharing)

### Anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/anger_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/anger_wordcloud.png)
### Disgust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/disgust_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/disgust_wordcloud.png)
### Fear
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/fear_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/fear_wordcloud.png)
### Joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/joy_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/joy_wordcloud.png)
### Sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/sadness_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/sadness_wordcloud.png)

***

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01
URL: [Google Colab 01](https://colab.research.google.com/drive/1naPLFqVBpRgNq3Nkkuy3nLbiObXXNvfZ?usp=sharing)

| Experiment | Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 01 | 9:1, BOW, MultinomialNB | 0.68 | 0.68 | 0.68 | 0.68 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bow_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, BOW, SVN| 0.63 | 0.63 | 0.64 | 0.63 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bow_SVN_confusion_matrix.png) |
| 01 | 9:1, BOW, Linear | 0.66 | 0.65 | 0.65 | 0.66 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bow_LinearSVC_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, MultinomialNB | 0.68 | 0.68 | 0.68 | 0.68 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/tdidf_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, SVN| 0.72 | 0.72 | 0.73 | 0.72 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/tdidf_SVN_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, Linear | 0.69 | 0.69 | 0.69 | 0.69 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/tdidf_LinearSVC_confusion_matrix.png) |
| | | | | | | |
| | | | | | | |


