## Dataset Detail
Dataset: https://figshare.com/articles/smile_annotations_final_csv/3187909 \
Dataset Size: 3,085 Records \
Repository Folder: dataset/labeled/smile_twitter

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (2,807 Records)
* Step 2: Data Cleaning (2,807 Records)
* Step 3: Spelling Correction (2,807 Records)

| Plutchik's | Dataset | Remark |
| ------------- | ------------- | ------------- |
| fear| - | - |
| anger| 55 | ✔️ Usable |
| sadness| 32 `sad` | ✔️ Usable  |
| trust | - |  |
| joy | 1,089 `happy` | ✔️ Usable  |
| surprise | 33 | ✔️ Usable |
| anticipation | - |  |
| disgust | 6 | ✔️ Usable |
| | 7 `disgust/angry` | ❌ Discard |
| | 9 `happy/sad` | ❌ Discard |
| | 11 `happy/surprise` | ❌ Discard |
| | 1,364 `nocode` | ❌ Discard |
| | 173 `no-relevant` | ❌ Discard |
| | 2 `sad/angry` | ❌ Discard |
| | 2 `sad/disgust` | ❌ Discard |
| | 1 `sad/disgust/angry` | ❌ Discard |

* Step 4: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/baseline-dataset.csv) (1,215 Records)


![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/0_dataset_sentiment_count.png)

# Baseline Dataset Visualization

## Verb
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/verb_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/verb_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/verb_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/verb_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/verb_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/verb_disgust_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/verb_trust_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/verb_anticipation_word_viz.png)

## Adjective
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/adj_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/adj_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/adj_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/adj_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/adj_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/adj_disgust_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/adj_trust_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/baseline/adj_anticipation_word_viz.png)

# Lexicon Test

***

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01
URL: [Google Colab 01](https://colab.research.google.com/drive/11DMxaGpHWVbKwJp6WIYQV1drXX02hceX?usp=sharing)

| Experiment | Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 01 | 9:1, BOW, MultinomialNB | 0.91 | 0.32 | 0.38 | 0.30 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/bow_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, BOW, SVN| 0.89 | 0.25 | 0.38 | 0.23 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/bow_SVN_confusion_matrix.png) |
| 01 | 9:1, BOW, Linear | 0.92 | 0.43 | 0.58 | 0.37 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/bow_LinearSVC_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, MultinomialNB | 0.89 | 0.19 | 0.18 | 0.20 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/tdidf_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, SVN| 0.89 | 0.25 | 0.38 | 0.23 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/tdidf_SVN_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, Linear | 0.93 | 0.45 | 0.58 | 0.40 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/tdidf_LinearSVC_confusion_matrix.png) |
