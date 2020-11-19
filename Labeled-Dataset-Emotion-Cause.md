# Dataset Detail
Dataset: http://www.site.uottawa.ca/~diana/resources/emotion_stimulus_data/ \
Dataset Size: 820 Records \
Repository Folder: dataset/labeled/emotioncause

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (820 Records)
* Step 2: Data Cleaning (820 Records) 
* Step 3: Spelling Correction (820 Records) 

| Plutchik's | Dataset | Remark |
| ------------- | ------------- | ------------- |
| fear | 144 | ✔️ Usable |
| anger | 199 | ✔️ Usable |
| sadness | 107 `sad` | ✔️ Usable |
| trust | - | - |
| joy | 211 `happy` | ✔️ Usable |
| surprise | 53 | ✔️ Usable |
| anticipation | - |  |
| disgust | 38 | ✔️ Usable |
| | 68 `shame` | ❌  |

* Step 4: Removed Tweet less than 2 words and removed not Plutchik's Standard Mood (753 Records)
* Step 5: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/baseline-dataset.csv) (753 Records) 

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/0_dataset_sentiment_count.png)

# Baseline Dataset Visualization

## Verb
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/verb_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/verb_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/verb_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/verb_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/verb_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/verb_disgust_word_viz.png)

## Adjective
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/adj_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/adj_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/adj_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/adj_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/adj_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/baseline/adj_disgust_word_viz.png)

***

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01

| Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| MultinomialNB with BOW |  0.6908 |  0.5375 |  0.6727 |  0.531 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/bow_multinomialnb_confusion_matrix.png) |
| SVN with BOW |  0.627 |  0.4901 |  0.6179 |  0.5082 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/bow_svn_confusion_matrix.png) |
| LinearSVC with BOW |  0.9269 |  0.9135 |  0.9347 |  0.9031 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/bow_linearsvc_confusion_matrix.png) |
| MultinomialNB with TF-IDF |  0.5446 |  0.284 |  0.3528 |  0.3461 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/tf-idf_multinomialnb_confusion_matrix.png) |
| SVN with TF-IDF |  0.6217 |  0.4093 |  0.6508 |  0.4336 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/tf-idf_svn_confusion_matrix.png) |
| LinearSVC with TF-IDF |  0.8856 |  0.8554 |  0.9187 |  0.8345 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/tf-idf_linearsvc_confusion_matrix.png) |


***

# Measurement
Run latest ML model on this dataset to check the classification accuracy

### Model without "Surprise" and "Disgust"
Overall Accuracy:0.97 \
[Google Colab](https://colab.research.google.com/drive/10KgoMmtY7KyupEhpxdLIkBVGfYE1jGQG?authuser=1#scrollTo=8TcsSOKUZDZ6)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/wiki/page-dataset/emotioncause-summary.jpg)

### Model with all classes

