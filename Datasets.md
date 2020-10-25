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
- [ISEAR (International Survey on Emotion Antecedents and Reactions)](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-ISEAR)
- [SemEval 2018 - Task 1](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SemEval-2018-Task-1)
- [SemEval 2019 - Task3](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SemEval-2019-Task-3)
- [Crowdflower](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-CROWDFLOWER)
- [SmileTwitters](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SMILE-Twitter-Emotion-dataset)

| Plutchik's | SemEval 2018 | SemEval 2019 | ISEAR | Crowdflower | SmileTwitter | Total |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| fear| 1242 |  | 1,074 |  |  |  | 2,316 |
| anger| 2,544 | 5,506 | 1,079 |  |  | 9,129 |
| sadness| 2,008 | 5,463 | 1,082 |  |  | 8,553 |
| trust | 357 | | |  |  | 357 |
| joy | 2,477 | Happy (4,243) | 1,094 |  |  | 7,814 |
| surprise | 361 | | |  |  | 361 |
| anticipation | 978 | | |  |  | 978 |
| disgust | 2,602 | | 1,066 |  |  | 3,668 |
| | ~~Love (700)~~ | | |  | |  | 
| | ~~optimism (1984)~~ | | |  |  |  | 
| | ~~pessimism (795)~~ | | |  |  |  | 
| |  | ~~Others (14,984)~~ | | |  |  | 
| |  | | ~~shame (1071 )~~ |  | |  | 
| |  | | ~~guilt (1,049)~~ |  | |  | 

## Raw / Unlabeled Datasets
use `getOldTweets` python, downloaded tweets from twitters. Wiki page below are those tweets (Experiment) labeled with mood by using 3 lexicon Libraries to compare the performance
- [#BlackLivesMetter Minnesota](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-(Batch-1))
- [#BlackLivesMetter Washington D.C](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-(Batch-2))


****


#### Other Activities
- [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
- Experiment on Tweets data above with 3 Lexicon Libraries. [Ref](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Grained-Sentiment-Classification-By-Lexicon)

#### ❓ Questions
- It is okay to combined and ignored some mood we don't need or part of Plutchik's
- Seem like NRC has better result, and some papers also mentioned that. it is okay to use NRC?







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