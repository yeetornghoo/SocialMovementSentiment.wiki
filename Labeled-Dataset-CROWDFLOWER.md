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

* Step 4: Rename the columns name to Plutchik's (39,230 Records) 

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/count_p.jpg)

# Preliminary Test 
The dataset is executed by using [Lexicon](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon). Table below shows the comparison of the original mood and newly labeled mood.

| Dataset | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| surprise (2,159) 🤏 |  |  |  |
| anger (109) 🤏 |  |  |  |
| sadness (5,114) 🤏 |  |  |  |
| fear (8,369) 🤏 `worry` |  |  |  |
| joy (5,089) 🤏 `happiness` |  |  |  |
| disgust (1,303) 🤏 `hate` |  |  |  |
| boredom (178) |  |  |  |
| empty (795) |  |  |  |
| enthusiasm (744) |  |  |  |
| fun (1,746) |  |  |  |
| love (3,7963) |  |  |  |
| neutral (8,348) |  |  |  |
| relief (1,513) |  |  |  |


### Accuracy Check
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_nrc.png)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_dpm.png)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_esn.png)

## References / Citation