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



# Lexicon Test
### Accuracy Check
#### NRC
#### DepecheMood++
#### EmoSenticNet
## References / Citation

***

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01
URL: [Google Colab 01](https://colab.research.google.com/drive/1XA53WQoAra-jRrqxlFmYc9nuY2cEgMQD?usp=sharing)

| Experiment | Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| MultinomialNB with BOW |  0.8112 |  0.8007 |  0.8967 |  0.752 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/bow_multinomialnb_confusion_matrix.png) |
| SVN with BOW |  0.7487 |  0.7669 |  0.8691 |  0.7261 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/bow_svn_confusion_matrix.png) |
| LinearSVC with BOW |  0.9269 |  0.9262 |  0.9419 |  0.9138 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/bow_linearsvc_confusion_matrix.png) |
| MultinomialNB with TF-IDF |  0.6423 |  0.4617 |  0.7142 |  0.4538 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/tf-idf_multinomialnb_confusion_matrix.png) |
| SVN with TF-IDF |  0.7766 |  0.7917 |  0.9058 |  0.7456 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/tf-idf_svn_confusion_matrix.png) |
| LinearSVC with TF-IDF |  0.9136 |  0.9105 |  0.9359 |  0.8933 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/img/validation/0_preliminary/tf-idf_linearsvc_confusion_matrix.png) |




