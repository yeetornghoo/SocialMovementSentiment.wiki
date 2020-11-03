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

| Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| MultinomialNB with BOW |  0.9202 |  0.4344 |  0.9685 |  0.3574 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/validation/0_preliminary/bow_multinomialnb_confusion_matrix.png) |
| SVN with BOW |  0.9095 |  0.2954 |  0.7817 |  0.2632 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/validation/0_preliminary/bow_svn_confusion_matrix.png) |
| LinearSVC with BOW |  0.9514 |  0.7311 |  0.9842 |  0.6087 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/validation/0_preliminary/bow_linearsvc_confusion_matrix.png) |
| MultinomialNB with TF-IDF |  0.8963 |  0.1891 |  0.1793 |  0.2 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/validation/0_preliminary/tf-idf_multinomialnb_confusion_matrix.png) |
| SVN with TF-IDF |  0.9062 |  0.2617 |  0.381 |  0.2436 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/validation/0_preliminary/tf-idf_svn_confusion_matrix.png) |
| LinearSVC with TF-IDF |  0.9481 |  0.7207 |  0.9891 |  0.5941 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/validation/0_preliminary/tf-idf_linearsvc_confusion_matrix.png) |
