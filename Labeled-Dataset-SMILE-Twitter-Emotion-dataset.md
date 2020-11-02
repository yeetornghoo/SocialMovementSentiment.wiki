## Dataset Detail
Dataset: https://figshare.com/articles/smile_annotations_final_csv/3187909 \
Dataset Size: 3,085 Records \
Repository Folder: dataset/labeled/smile_twitter

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (2,807 Records)
* Step 2: Data Cleaning (2,807 Records)
* Step 3: Spelling Correction (2,807 Records)
* Step 4: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/baseline-dataset.csv) (1,215 Records)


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