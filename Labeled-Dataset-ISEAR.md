## Dataset Detail
Name: International Survey on Emotion Antecedents and Reactions
Dataset: https://github.com/PoorvaRane/Emotion-Detector/blob/master/ISEAR.csv \
Dataset Size: 17,028 Records \
Repository Folder: dataset/labeled/ISEAR

## Data Cleaning and NLP Tasks
1. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
   - Filtered by only English - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/ISEAR/01-post-translate-ISEAR.txt) (17,028 records)
   - Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/ISEAR/02-post-cleaning-ISEAR.txt) 
   - Tokenized and Lemmatized - [03-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/ISEAR/03-post-nlp-ISEAR.txt) 

2. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
   - Labelled With Standard Sentiment Mode - [04-post-sentiment-True-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/ISEAR/04-post-sentiment-True-ISEAR.txt)
   - Labelled With Lexicon Own Sentiment Mode - [04-post-sentiment-False-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/ISEAR/04-post-sentiment-False-ISEAR.txt)

## Assessment
Table below shows the number of tweets classified the mood by using the lexicon libaries. It is not not confusion matrix (matched mood).
| ISEAR | NRC | DepecheMood++ | Emo SenticNet |
| ------------- | ------------- | ------------- | ------------- |
| anger (1079) | anger (590) | angry (382) | anger (1) |
| disgust (1066) | disgust (247) | | |
| fear (1075) | fear (744) | afraid (49) | fear (8) |
| joy (1091) | joy (1316) | happy (7) | joy (6968) |
| sadness (1080) | sadness (1231) | sad (280) | sadness (165) |
| guilt (1050) |  | | |
| shame (1071) |  | | |
| | anticipation (856) | | |
| | surprise (160) | | surprise (3) |
| | trust (1846) | | |
| | | amused (711) | |
| | | annoyed (267) | |
| | | dontcare (162) | |
| | | inspired (5599) | |

### ISEAR Versus NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bar_isear_vs_nrc.png)

### ISEAR Versus DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bar_isear_vs_dpm.png)

### ISEAR Versus Emo SenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bar_isear_vs_esn.png)

## References / Citation
- 2020 - [GoEmotions: A Dataset of Fine-Grained Emotions](https://www.aclweb.org/anthology/2020.acl-main.372.pdf)
- 2020 - [Measuring Emotions in the COVID-19 Real World Worry Dataset](https://arxiv.org/abs/2004.04225)
- 2020 - [What Sparks Joy: The AffectVec Emotion Database](https://dl.acm.org/doi/abs/10.1145/3366423.3380068)
- 2019 - [Emotions in texts](https://pubs.ascee.org/index.php/businta/article/view/256)
- 2019 - [Crowdsourcing and Validating Event-focused Emotion Corpora for German and English](https://arxiv.org/abs/1905.13618)
- 2019 - [Classifying Text-Based Emotions Using Logistic Regression](https://vfast.org/journals/index.php/VTCS/article/view/551)