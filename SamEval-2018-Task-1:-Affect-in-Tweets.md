Task Page: https://competitions.codalab.org/competitions/17751 \
Dataset: http://saifmohammad.com/WebDocs/AIT-2018/AIT2018-DATA/SemEval2018-Task1-all-data.zip \
Dataset Size: 7,102 Records \
Repository Folder: [dataset/SemEval2018_Task1](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/SemEval2018_Task1)

### Data Cleaning and NLP Tasks
1. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
   - Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SemEval2018_Task1/01-post-translate-dataset.csv) (7,025 records)
   - Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SemEval2018_Task1/02-post-cleaning-dataset.csv) 
   - Tokenized and Lemmatized - [03-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SemEval2018_Task1/03-post-nlp-dataset.csv) 

2. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
   - Labelled With Standard Sentiment Mode - [04-post-sentiment-True-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SemEval2018_Task1/04-post-sentiment-True-dataset.csv)
   - Labelled With Lexicon Own Sentiment Mode - [04-post-sentiment-False-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SemEval2018_Task1/04-post-sentiment-False-dataset.csv)


# Sentiment Result

### Compare SamEval2018 Result and NRC Result

| Affect Dimension | nrc_sentiment | Count |
| ------------- | ------------- | ------------- |
| anger	| anger | ✔️ 834 / 1670 |
| anger	| disgust | ❌ 63 |
| anger	| fear | ❌ 148 |
| anger	| joy | ❌ 241 |
| anger	| sadness | ❌ 146 |
| anger	| surprise | ❌ 28 |
| fear | anger | ❌ 243 |
| fear | disgust | ❌ 73 |
| fear | fear | ✔️ 947 / 2228 |
| fear | joy | ❌ 336 |
| fear | sadness | ❌ 247 |
| fear | surprise | ❌ 139 |
| joy | anger | ❌ 34 |
| joy | disgust | ❌ 20 |
| joy | fear | ❌ 65 |
| joy | joy | ✔️ 1153 / 1593 |
| joy | sadness | ❌ 54 |
| joy | surprise | ❌ 33 |
| sadness | anger | ❌ 54 |
| sadness | disgust | ❌ 42 |
| sadness | fear | ❌ 113 |
| sadness | joy | ❌ 328 |
| sadness | sadness | ✔️ 802 / 1521 |
| sadness | surprise | ❌ 23 |


### Compare SamEval2018 Result and DepecheMood++ Result

| Affect Dimension | dpm_sentiment | Count |
| ------------- | ------------- | ------------- |
| anger | anger | ✔️ 152 / 1670 | 
| anger | disgust | ❌ 215 | 
| anger | fear | ❌ 24 | 
| anger | joy | ❌ 29 | 
| anger | sadness | ❌ 31 | 
| anger | surprise | ❌ 1191 | 
| fear | anger | ❌ 142 | 
| fear | disgust | ❌ 156 | 
| fear | fear | ✔️ 64 / 2228 | 
| fear | joy | ❌ 37 | 
| fear | sadness | ❌ 42 | 
| fear | surprise | ❌ 1755 | 
| joy | anger | ❌ 23 | 
| joy | disgust | ❌ 60 | 
| joy | fear | ❌ 2 | 
| joy | joy | ✔️ 28 / 1593 | 
| joy | sadness | ❌ 29 | 
| joy | surprise | ❌ 1432 | 
| sadness | anger | ❌ 37 | 
| sadness | disgust | ❌ 80 | 
| sadness | fear | ❌ 17 | 
| sadness | joy | ❌ 29 | 
| sadness | sadness | ✔️ 48 / 1521 | 
| sadness | surprise | ❌ 1293 | 