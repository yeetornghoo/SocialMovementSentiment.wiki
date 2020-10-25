## Dataset Detail
Task Page: https://competitions.codalab.org/competitions/17751 \
Dataset: http://saifmohammad.com/WebDocs/AIT-2018/AIT2018-DATA/SemEval2018-Task1-all-data.zip \
Dataset Size: 7,102 Records \
Repository Folder: [dataset/labeled/SemEval2018_Task1](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/labeled/SemEval2018_Task1)

## Data Cleaning and NLP Tasks
1. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
   - Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SemEval2018_Task1/01-post-translate-dataset.csv) (7,025 records)
   - Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SemEval2018_Task1/02-post-cleaning-dataset.csv) 
   - Tokenized and Lemmatized - [03-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SemEval2018_Task1/03-post-nlp-dataset.csv) 

2. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
   - Labelled With Standard Sentiment Mode - [04-post-sentiment-True-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SemEval2018_Task1/04-post-sentiment-True-dataset.csv)
   - Labelled With Lexicon Own Sentiment Mode - [04-post-sentiment-False-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SemEval2018_Task1/04-post-sentiment-False-dataset.csv)

## Assessment
Table below shows the number of tweets classified the mood by using the lexicon libaries. It is not not confusion matrix (matched mood).
| SamEval 2018 | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| anger | 49.94% (834/1670) | 9.10% (152/1670) | 0.06% (1/1670) |
| fear | 42.50% (947/2228) |  2.87% (64/2228)  | 0.54% (12/2228)  |
| joy | 72.37% (1153/1593) | 1.76% (28/1593) | 91.27% (1454/1593) |
| sadness | 52.73% (802/1521) | 3.16% (48/1521) | 2.69% (41/1521) |
| **Total Match** | **3739** | **292** | **1508** |

### SamEval 2018 Versus NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SamEval2019_Task3/img/bar_sameval2019_vs_nrc.png)

### SamEval 2018 Versus DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SamEval2019_Task3/img/bar_sameval2019_vs_dpm.png)

### SamEval 2018 Versus Emo SenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SamEval2019_Task3/img/bar_sameval2019_vs_esn.png)

## References / Citation