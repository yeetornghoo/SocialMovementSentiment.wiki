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

| Plutchik's | Dataset | Remark |
| ------------- | ------------- | ------------- |
| fear| - | - |
| anger| 5,496 `angry` | ✔️ Usable |
| sadness| 5453 `sad` | ✔️ Usable |
| trust | - | - |
| joy | 4202 `happy` | ✔️ Usable |
| surprise | - | - |
| anticipation | - |  |
| disgust | - | - |

* Step 4: Removed Tweet less than 2 words and removed not Plutchik's Standard Mood (15,151 Records)
* Step 5: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/baseline-dataset.csv) (15,151 Records)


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

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01

| Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| MultinomialNB with BOW |  0.8558 |  0.8544 |  0.8637 |  0.8501 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/validation/0_preliminary/bow_multinomialnb_confusion_matrix.png) |
| SVN with BOW |  0.8957 |  0.8954 |  0.8972 |  0.894 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/validation/0_preliminary/bow_svn_confusion_matrix.png) |
| LinearSVC with BOW |  0.9112 |  0.9109 |  0.9114 |  0.9104 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/validation/0_preliminary/bow_linearsvc_confusion_matrix.png) |
| MultinomialNB with TF-IDF |  0.8285 |  0.8209 |  0.8507 |  0.8144 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/validation/0_preliminary/tf-idf_multinomialnb_confusion_matrix.png) |
| SVN with TF-IDF |  0.9157 |  0.9155 |  0.9162 |  0.9149 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/validation/0_preliminary/tf-idf_svn_confusion_matrix.png) |
| LinearSVC with TF-IDF |  0.9073 |  0.9073 |  0.9076 |  0.907 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/validation/0_preliminary/tf-idf_linearsvc_confusion_matrix.png) |

