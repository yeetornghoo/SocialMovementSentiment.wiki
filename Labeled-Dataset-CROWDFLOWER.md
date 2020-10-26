# Dataset Detail
Dataset: https://data.world/crowdflower/sentiment-analysis-in-text \
Dataset Size: 40,000 Records \
Repository Folder: dataset/labeled/crownflower

# Preliminary Check
### Data Cleaning and NLP Tasks
[Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (39,230 Records)
* Step 2: Data Cleaning (39,230 Records) 
* Step 3: Spelling Correction (39,230 Records) 

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/count.jpg)

# Preliminary Test 
The dataset is executed by using [Lexicon](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon). Table below shows the comparison of the original mood and newly labeled mood.

| Dataset | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| worry (8459) |  |  |  |
| anger (110) |  |  |  |
| sadness (5165) |  |  |  |
| boredom (179) |  |  |  |
| empty (827) |  |  |  |
| enthusiasm (759) |  |  |  |
| fun (1776) |  |  |  |
| happiness (5209) |  |  |  |
| hate (1323) |  |  |  |
| love (3842) |  |  |  |
| neutral (8638) |  |  |  |
| relief (1526) |  |  |  |
| surprise (2187) |  |  |  |

### Accuracy Check
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_nrc.png)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_dpm.png)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_esn.png)

## References / Citation