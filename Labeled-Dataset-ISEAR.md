# Dataset Detail
Name: International Survey on Emotion Antecedents and Reactions
Dataset: https://github.com/PoorvaRane/Emotion-Detector/blob/master/ISEAR.csv \
Dataset Size: 7,516 Records \
Repository Folder: dataset/labeled/ISEAR

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (26,050 Records)
* Step 2: Data Cleaning (16,782 Records)
* Step 3: Spelling Correction (16,782 Records)

| Plutchik's | Dataset | Remark |
| ------------- | ------------- | ------------- |
| fear| 1076 | ✔️ Usable |
| anger| 1079 | ✔️ Usable |
| sadness| 1081 | ✔️ Usable |
| trust | - | - |
| joy | 1092 | ✔️ Usable |
| surprise | - | - |
| anticipation | - |  |
| disgust | 1066 | ✔️ Usable |
| | 1049 `guilt` | ❌  |
| | 1 `guit` | |
| | 1071 `shame` | |

* Step 4: Rename the columns name to Plutchik's (5,373 Records) 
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

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01

| Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| MultinomialNB with BOW |  0.6482 |  0.6489 |  0.6586 |  0.6483 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/validation/0_preliminary/bow_multinomialnb_confusion_matrix.png) |
| SVN with BOW |  0.5992 |  0.6003 |  0.61 |  0.5993 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/validation/0_preliminary/bow_svn_confusion_matrix.png) |
| LinearSVC with BOW |  0.6414 |  0.6392 |  0.6395 |  0.6414 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/validation/0_preliminary/bow_linearsvc_confusion_matrix.png) |
| MultinomialNB with TF-IDF |  0.6505 |  0.6498 |  0.6616 |  0.6512 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/validation/0_preliminary/tf-idf_multinomialnb_confusion_matrix.png) |
| SVN with TF-IDF |  0.6582 |  0.6605 |  0.6722 |  0.6584 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/validation/0_preliminary/tf-idf_svn_confusion_matrix.png) |
| LinearSVC with TF-IDF |  0.6743 |  0.6731 |  0.6735 |  0.6743 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/validation/0_preliminary/tf-idf_linearsvc_confusion_matrix.png) |

***

# Measurement
Run latest ML model on this dataset to check the classification accuracy

### Model without "Surprise" and "Disgust"
Overall Accuracy:0.89 \
[Google Colab](https://colab.research.google.com/drive/1Nw_gcNojRZMmDGuXPB9ZRfXGsVOBfL4l?authuser=1#scrollTo=7I_C2RpBimUB)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/wiki/page-dataset/isear-summary.jpg)

### Model with all classes

