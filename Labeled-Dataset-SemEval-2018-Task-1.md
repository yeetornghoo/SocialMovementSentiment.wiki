# Dataset Detail
Task Page: https://competitions.codalab.org/competitions/17751 \
Dataset: http://saifmohammad.com/WebDocs/AIT-2018/AIT2018-DATA/SemEval2018-Task1-all-data.zip \
Dataset Size: 7,102 Records \
Repository Folder: dataset/labeled/SemEval2018_Task1

# Preliminary Check
### Data Cleaning and NLP Tasks
Perform [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning) and check the class
* Step 1: Translation (7,020 Records)
* Step 2: Data Cleaning (7,020 Records) 
* Step 3: Spelling Correction (7,020 Records) 

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2018_Task1/count.jpg)

# Preliminary Test 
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