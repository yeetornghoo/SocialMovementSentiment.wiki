# Dataset Detail
Dataset: http://www.site.uottawa.ca/~diana/resources/emotion_stimulus_data/ \
Dataset Size: 820 Records \
Repository Folder: dataset/labeled/emotioncause

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (820 Records)
* Step 2: Data Cleaning (820 Records) 
* Step 3: Spelling Correction (820 Records) 
* Step 4: Removed Tweet less than 2 words and removed not Plutchik's Standard Mood (753 Records)
* Step 5: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/emotioncause/baseline-dataset.csv) (753 Records) 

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



