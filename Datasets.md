# Training Datasets

![](https://github.com/yeetornghoo/SocialMovementSentiment/raw/master/wiki/page-dataset/methodology-dataset.png)

## Methodology
Due to the project is to do opinionated word on mood and do not have much similar labeled dataset available, hence labeled dataset for this project need to be crafted. However, it has some challanges there the labeled dataset is not 100% same domain, hence the raw data (tweets) will be used to improve the context of the training data more close to the domain, in order to do that, Lexicon Libaries will be used (NRC, DepecheMood, EmoSentinet). Please see the following steps for more information.

1. Downloaded related labeled datasets from internet 
2. Run test on NRC, Depechemood and EcoSentiment lexicon to check which lexicon has better accuracy and understand 
3. Join the datasets and group them into the mood set by using Plutchik's standard
4. Download the tweets from twitter by related keywords.
5. Only use the high impact tweets where the number of retweet and favorite higher than specific value
5. Apply Lexicon Library with score intensity to classify the tweets
6. Extract the tweets with high intensity score (represent high accuracy) and join with the labeled dataset

![](https://github.com/yeetornghoo/SocialMovementSentiment/raw/master/wiki/page-dataset/unlabeled-data-extractoin.jpg)

## Labeled / Benchmark Datasets
Following labeled datasets are examined (Please click on the link below to see the result). Table below shows the mapping for each of the datasets to Rebert Plutchik's Emotion Wheel Standard
- [Crowdflower](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-CROWDFLOWER)
- [Emotion Cause](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-Emotion-Cause)
- [ISEAR (International Survey on Emotion Antecedents and Reactions)](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-ISEAR)
- [SemEval 2018 - Task 1](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SemEval-2018-Task-1)
- [SemEval 2019 - Task3](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SemEval-2019-Task-3)
- ~~[SmileTwitters](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SMILE-Twitter-Emotion-dataset)~~: 🤦‍♂️ The data quality is bad

### Labeled Combined Baseline Dataset
[Latest Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/baseline-dataset.csv)
| Plutchik's | SE 2018 | SE 2019 | ISEAR | 🟢 | Emotion Cause | Crowd Flower | 🟢 |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| fear| 2,233 | - | 1,076 | 3,309 | 144 | 8,243 | 11,696 |
| anger| 1,674 | 5,496 | 1,079 | 8,249 | 199 | ~~105~~ | 8,448 |
| sadness| 1,523 | 5,453 | 1,081 | 8,057 | 107 | ~~5,038~~ | 8,164 |
| trust | - | - | - | 0 | - | - | 0 |
| joy | 1,592 | 4,202 | 1,092 | 6,886 | 211 | 4,976 | 12,073 |
| surprise | - | - | - | 0 | 53 | 2,115 | 2,168 |
| anticipation | - | - | - | 0 | - | - | 0 |
| disgust | - | - | 1,066 | 1,066 | 38 | 1,284 | 2,388 |

## Unlabeled / Raw Datasets
use `getOldTweets` python, downloaded tweets from twitters. Wiki page below are those tweets (Experiment) labeled with mood by using 3 lexicon Libraries to compare the performance
- [#BlackLivesMetter Minnesota](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-Minnesota)
- [#BlackLivesMetter Washington D.C](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-WashingtonDC)
- [#BlackLivesMetter Baltimore](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-Baltimore)
- [#BlackLivesMetter by David Eantonio](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-David-Eantonio)

### Unlabeled Combined Baseline Dataset
[Latest Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/baseline-dataset.csv)
| Plutchik's | Minnesota (0.5) |Washington D.C. | David Eantonio | Baltimore | 🟢 |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| fear | 2,438 | 301 | 15,349 | | |
| anger | 1,266 | 140 | 4,666 | | |
| sadness | 1,615 | 225 | 2,616 | | |
| trust | 1,0507 | 1,391 | 4,314 | | |
| joy | 1,916 | 266 | 2,373 | | |
| surprise | 2,25 | 33 | 454 | | |
| anticipation | 1,286 | 146 | 1,351 | | |
| disgust | 186 | 26 | 219 | | |

****


#### Other Activities
- [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
- Experiment on Tweets data above with 3 Lexicon Libraries. [Ref](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Grained-Sentiment-Classification-By-Lexicon)




## Secondary Dataset
Secondary dataset download from internet, it can be used to train the model for prediction / classification.
### Saint Paul
- [Crime Incident Report](https://information.stpaul.gov/Public-Safety/Crime-Incident-Report-Dataset/gppb-g9cg)
### Minneapolismn
- https://opendata.minneapolismn.gov/datasets/police-stop-data/data
- https://opendata.minneapolismn.gov/datasets/shots-fired/data
- https://opendata.minneapolismn.gov/datasets/police-incidents-2020


***

### NOTE:
We consider the nine benchmark datasets from Bostan and Klinger (2018)’s Unified Dataset, which vary in terms of their size, domain, quality and taxonomy. In the interest of space, we only discuss three of these datasets here, chosen based on their diversity of domains. In our experiments,
we observe similar trends for the additional benchmarks
1. The International Survey on Emotion Antecedents and Reactions (ISEAR) (Scherer and Wallbott, 1994) is a collection of personal reports
on emotional events, written by 3000 people from different cultural backgrounds. The dataset contains 8k sentences, each labeled with a single emotion. The categories are anger, disgust, fear, guilt, joy, sadness and shame.
2. EmoInt (Mohammad et al., 2018) is part of the SemEval 2018 benchmark, and it contains crowdsourced annotations for 7k tweets. The labels are intensity annotations for anger, joy, sadness, and fear. We obtain binary annotations for these emotions by using .5 as the cutoff.
3. Emotion-Stimulus (Ghazi et al., 2015) contains annotations for 2.4k sentences generated based on FrameNet’s emotion-directed frames. Their taxonomy is anger, disgust, fear, joy, sadness, shame and surprise

### Random Dataset To be Verifed
* https://elephrame.com/
* https://rmit.figshare.com/articles/dataset/2011_UK_Riots_Tweets/12356069
* https://fatalencounters.org/
* https://docs.google.com/spreadsheets/d/1dKmaV_JiWcG8XBoRgP8b4e9Eopkpgt7FL7nyspvzAsE/edit#gid=0

***

# Baseline Dataset
Please refer to the image below, this is the strategy for me construct my training dataset / baseline model

![](https://github.com/yeetornghoo/SocialMovementSentiment/raw/master/wiki/page-dataset/baseline-stratergy.png)

Following dataset will be added to training the model one by one.
- [ISEAR (International Survey on Emotion Antecedents and Reactions)](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-ISEAR)
- [Crowdflower](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-CROWDFLOWER)
- [SemEval 2018 - Task 1](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SemEval-2018-Task-1)
- [SemEval 2019 - Task3](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SemEval-2019-Task-3)

| Plutchik's | Labeled Dataset | Unlabeled Dataset | 🟢 Total |
| ------------- | ------------- | ------------- | ------------- |
| fear| 11,696 | | |
| anger| 8,448 | | |
| sadness| 8,164 | | |
| trust | 0 | | |
| joy | 12,073 | | |
| surprise | 2,168 | | |
| anticipation | 0 | | |
| disgust | 2,388 | | |