# Dataset Detail
Task Page: https://competitions.codalab.org/competitions/17751 \
Dataset: http://saifmohammad.com/WebDocs/AIT-2018/AIT2018-DATA/SemEval2018-Task1-all-data.zip \
Dataset Size: 7,102 Records \
Repository Folder: dataset/labeled/SemEval2018_Task1

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (7,022 Records)
* Step 2: Data Cleaning (7,022 Records) 
* Step 3: Spelling Correction (7,022 Records) 

| Plutchik's | Dataset | Remark |
| ------------- | ------------- | ------------- |
| fear| 2,233 | ✔️ Usable |
| anger| 1,674 | ✔️ Usable |
| sadness| 1,523 | ✔️ Usable |
| trust | - | - |
| joy | 1,592 | ✔️ Usable |
| surprise | - | - |
| anticipation | - |  |
| disgust | - | - |

* Step 4: Removed Tweet less than 2 words and removed not Plutchik's Standard Mood (7,022 Records)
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

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01

| Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| MultinomialNB with BOW |  0.8195 |  0.8158 |  0.8263 |  0.8103 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/validation/0_preliminary/bow_multinomialnb_confusion_matrix.png) |
| SVN with BOW |  0.8148 |  0.8125 |  0.8252 |  0.8059 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/validation/0_preliminary/bow_svn_confusion_matrix.png) |
| LinearSVC with BOW |  0.8569 |  0.8563 |  0.8618 |  0.8528 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/validation/0_preliminary/bow_linearsvc_confusion_matrix.png) |
| MultinomialNB with TF-IDF |  0.6987 |  0.6892 |  0.8018 |  0.6691 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/validation/0_preliminary/tf-idf_multinomialnb_confusion_matrix.png) |
| SVN with TF-IDF |  0.8495 |  0.8481 |  0.8606 |  0.8411 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/validation/0_preliminary/tf-idf_svn_confusion_matrix.png) |
| LinearSVC with TF-IDF |  0.8872 |  0.8859 |  0.8887 |  0.8839 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/img/validation/0_preliminary/tf-idf_linearsvc_confusion_matrix.png) |

***

# Measurement
Run latest ML model on this dataset to check the classification accuracy

### Model without "Surprise" and "Disgust"
Overall Accuracy:0.88 \
[Google Colab](https://colab.research.google.com/drive/1pMFCFenL3ziNawhBPXk2qPx1UlvDnvMV?authuser=1#scrollTo=6wpX70DoCllX)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/wiki/page-dataset/sameval2018-summary.jpg)

### Model with all classes
