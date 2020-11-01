# Dataset Detail
Task Page: https://www.humanizing-ai.com/emocontext.html \
Dataset: https://aka.ms/emocontextdata  \
Dataset Size: 30,160 Records \
Repository Folder: dataset/labeled/SemEval2019_Task3

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (30,013 Records)
* Step 2: Data Cleaning (30,013 Records)
* Step 3: Spelling Correction (30,013 Records)
* Step 4: Rename the columns name to Plutchik's (15,151 Records) 
* Step 5: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/baseline-dataset.csv)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/0_dataset_sentiment_count.png)

# Baseline Dataset Visualization

## Verb
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/verb_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/verb_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/verb_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/verb_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/verb_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/verb_disgust_word_viz.png)

## Adjective
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/adj_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/adj_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/adj_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/adj_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/adj_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/baseline/adj_disgust_word_viz.png)


# Lexicon Test
The dataset is executed by using [Lexicon](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon). Table below shows the comparison of the original mood and newly labeled mood.

| Dataset | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| anger (5,496) 🤏 | anger (2296) | angry (481) | anger (2) |
| joy (4,202) 🤏 `happy` | joy (5920) | happy (116) | joy (24464) |
| sadness (5,453) 🤏 `sad` | sadness (3734) | sad (231) | sadness (1070) |
| others (14,862) |  |  |  |
|  | anticipation (2576) |  |  |
|  | disgust (568) |  | disgust (9) |
|  | fear (1083) | afraid    149 | fear (6) |
|  | surprise (274) |  | surprise (498) |
|  | trust (5212) |  |  |
|  |  | amused (8763) |  |
|  |  | annoyed (1137) |  |
|  |  | dontcare (1284) |  |
|  |  | inspired (17269) |  |

### Accuracy Check
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/bar_sameval2019_vs_nrc.png)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/bar_sameval2019_vs_dpm.png)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/bar_sameval2019_vs_esn.png)

## References / Citation

***

# Data Analysis
This section is to understand the data

File: [Google Colab](https://colab.research.google.com/drive/1P3TDrU5E3oYhYc5WP0nkb_z1KtrUVqup?usp=sharing)

### Anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/anger_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/anger_wordcloud.png)

### joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/joy_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/joy_wordcloud.png)

### sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/sadness_wordfreq.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/sadness_wordcloud.png)

***

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01
URL: [Google Colab 01](https://colab.research.google.com/drive/1RXcPjj5fpRfWgcI_hSvgz9JezMNEYiko?usp=sharing)

| Experiment | Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 01 | 9:1, BOW, MultinomialNB | 0.82 | 0.82 | 0.82 | 0.81 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/bow_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, BOW, SVN| 0.83 | 0.83 | 0.83 | 0.83 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/bow_SVN_confusion_matrix.png) |
| 01 | 9:1, BOW, Linear | 0.84 | 0.84 | 0.84 | 0.84 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/bow_LinearSVC_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, MultinomialNB | 0.79 | 0.79 | 0.81 | 0.78 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/tdidf_MultinomialNB_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, SVN| 0.84 | 0.84 | 0.84 | 0.85 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/tdidf_SVN_confusion_matrix.png) |
| 01 | 9:1, TD-IDF, Linear | 0.84 | 0.84 | 0.84 | 0.84 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/tdidf_LinearSVC_confusion_matrix.png) |
| | | | | | | |
| | | | | | | |

