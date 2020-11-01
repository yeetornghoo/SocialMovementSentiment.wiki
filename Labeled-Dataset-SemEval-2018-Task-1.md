# Dataset Detail
Task Page: https://competitions.codalab.org/competitions/17751 \
Dataset: http://saifmohammad.com/WebDocs/AIT-2018/AIT2018-DATA/SemEval2018-Task1-all-data.zip \
Dataset Size: 7,102 Records \
Repository Folder: dataset/labeled/SemEval2018_Task1

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (7,020 Records)
* Step 2: Data Cleaning (7,020 Records) 
* Step 3: Spelling Correction (7,020 Records) 
* Step 4: Rename the columns name to Plutchik's (7,020 Records) 
* Step 5: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/baseline-dataset.csv)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/0_dataset_sentiment_count.png)

# Baseline Dataset Visualization

## Verb
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/verb_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/verb_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/verb_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/verb_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/verb_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/verb_disgust_word_viz.png)

## Adjective
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/adj_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/adj_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/adj_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/adj_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/adj_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/baseline/adj_disgust_word_viz.png)

# Lexicon Test
The dataset is executed by using [Lexicon](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon). Table below shows the comparison of the original mood and newly labeled mood.

| Dataset | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| anger (1,675) 🤏 | 49.94% (834/1670) | 9.10% (152/1670) | 0.06% (1/1670) |
| fear (2,230) 🤏 | 42.50% (947/2228) |  2.87% (64/2228)  | 0.54% (12/2228)  |
| joy (1,592) 🤏 | 72.37% (1153/1593) | 1.76% (28/1593) | 91.27% (1454/1593) |
| sadness (1,523) 🤏 | 52.73% (802/1521) | 3.16% (48/1521) | 2.69% (41/1521) |
| **Total Match** | **3739** | **292** | **1508** |

### Accuracy Check
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/bar_sameval2018_vs_nrc.png)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/bar_sameval2018_vs_dpm.png)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/bar_sameval2018_vs_esn.png)

## References / Citation


***

# Data Analysis
This section is to understand the data

File: [Google Colab](https://colab.research.google.com/drive/1Awt-k0JJQdXzVm2_qR3JhEoH1Gq55Y1B?usp=sharing)

### Anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/anger_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/anger_wordcloud.png)

### Fear
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/fear_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/fear_wordcloud.png)

### joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/joy_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/joy_wordcloud.png)

### sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/sadness_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/sadness_wordcloud.png)

***

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01
URL: [Google Colab 01](https://colab.research.google.com/drive/1w9zZTvgMmS1bbUXT9aQe219q2pFeggtS?usp=sharing)

| Experiment | Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 01 | 9:1, BOW, MultinomialNB | 0.82 | 0.81 | 0.83 | 0.80 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/bow_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, BOW, SVN| 0.82 | 0.81 | 0.84 | 0.80 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/bow_SVN_confusion_matrix.png) |
| 01 | 9:1, BOW, Linear | 0.85 | 0.85 | 0.87 | 0.85 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/bow_LinearSVC_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, MultinomialNB | 0.71 | 0.70 | 0.81 | 0.67 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/tdidf_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, SVN| 0.85 | 0.85 | 0.86 | 0.84 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/tdidf_SVN_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, Linear | 0.88 | 0.88 | 0.89 | 0.87 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/tdidf_LinearSVC_confusion_matrix.png) |
| | | | | | | |
| | | | | | | |


