## Dataset Detail
Dataset: https://figshare.com/articles/smile_annotations_final_csv/3187909 \
Dataset Size: 3,085 Records \
Repository Folder: [dataset/labeled/crownflower](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/labeled/smile_twitter)

## Data Cleaning and NLP Tasks
1. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
   - Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/01-post-translate-dataset.csv)
   - Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/02-post-cleaning-dataset.csv) 
   - Tokenized and Lemmatized - [03-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/smile_twitter/03-post-nlp-dataset.csv) 

2. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
   - Labeled With Lexicon Own Sentiment Mode - [04-post-sentiment-False-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/04-post-sentiment-False-dataset.csv)

## Assessment
Table below shows the number of tweets classified the mood by using the lexicon libraries. It is not not confusion matrix (matched mood).
| Dataset | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| angry (57) |  |  |  |
| disgust (6) |  |  |  |
| happy (1137) |  |  |  |
| sad (32) |  |  |  |
| surprise (35) |  |  |  |
| sad, angry (2) |  |  |  |
| sad, disgust (2) |  |  |  |
| sad, disgust, angry (1) |  |  |  |
| happy, sad (9) |  |  |  |
| happy, surprise (11) |  |  |  |
| nocode (1572) |  |  |  |
| not-relevant (214) |  |  |  |
| disgust, angry (7) |  |  |  |

### Accuracy Check
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/bar_smile_twitter_vs_nrc.png)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/bar_smile_twitter_vs_dpm.png)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/smile_twitter/img/bar_smile_twitter_vs_esn.png)

## References / Citation