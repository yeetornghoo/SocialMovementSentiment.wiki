# Dataset Detail
Name: International Survey on Emotion Antecedents and Reactions
Dataset: https://github.com/PoorvaRane/Emotion-Detector/blob/master/ISEAR.csv \
Dataset Size: 7,516 Records \
Repository Folder: dataset/labeled/ISEAR

# Preliminary Check
### Data Cleaning and NLP Tasks
Perform [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning) and check the class
* Step 1: Translation (7,514 Records)
* Step 2: Data Cleaning (7,514 Records)
* Step 3: Spelling Correction (7,514 Records)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/count.jpg)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/count_p.jpg)

# Preliminary Test 
The dataset is executed by using [Lexicon](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon). Table below shows the comparison of the original mood and newly labeled mood.

| Dataset | NRC | DepecheMood++ | Emo SenticNet |
| ------------- | ------------- | ------------- | ------------- |
| anger (1,079) 🤏 | anger (590) | angry (382) | anger (1) |
| disgust (1,066) 🤏 | disgust (247) | | |
| fear (1,075) 🤏 | fear (744) | afraid (49) | fear (8) |
| joy (1,091) 🤏 | joy (1316) | happy (7) | joy (6968) |
| sadness (1,082) 🤏 | sadness (1231) | sad (280) | sadness (165) |
| guilt (1,050) |  | | |
| shame (1,071) |  | | |
| | anticipation (856) | | |
| | surprise (160) | | surprise (3) |
| | trust (1846) | | |
| | | amused (711) | |
| | | annoyed (267) | |
| | | dontcare (162) | |
| | | inspired (5599) | |

### Accuracy Check
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bar_isear_vs_nrc.png)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bar_isear_vs_dpm.png)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/ISEAR/img/bar_isear_vs_esn.png)

## References / Citation
- 2020 - [GoEmotions: A Dataset of Fine-Grained Emotions](https://www.aclweb.org/anthology/2020.acl-main.372.pdf)
- 2020 - [Measuring Emotions in the COVID-19 Real World Worry Dataset](https://arxiv.org/abs/2004.04225)
- 2020 - [What Sparks Joy: The AffectVec Emotion Database](https://dl.acm.org/doi/abs/10.1145/3366423.3380068)
- 2019 - [Emotions in texts](https://pubs.ascee.org/index.php/businta/article/view/256)
- 2019 - [Crowdsourcing and Validating Event-focused Emotion Corpora for German and English](https://arxiv.org/abs/1905.13618)
- 2019 - [Classifying Text-Based Emotions Using Logistic Regression](https://vfast.org/journals/index.php/VTCS/article/view/551)