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
- ~~[Crowdflower](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-CROWDFLOWER)~~: 🤦‍♂️ The data quality is not good, exclude for now
- [Emotion Cause](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-Emotion-Cause)
- [ISEAR (International Survey on Emotion Antecedents and Reactions)](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-ISEAR)
- [SemEval 2018 - Task 1](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SemEval-2018-Task-1)
- [SemEval 2019 - Task3](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SemEval-2019-Task-3)
- ~~[SmileTwitters](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Labeled-Dataset-SMILE-Twitter-Emotion-dataset)~~: 🤦‍♂️ The data quality is bad

### Labeled Combined Baseline Dataset
[Latest Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/baseline-dataset.csv)
Plutchik's | SE 2018 | SE 2019 | ISEAR | Emotion Cause | 🟢 Total  |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
fear | 2,233 | - | 1,076 | 144 | 3,453 |
anger | 1,674 | 5,496 | 1,079 | 199 | 8,448 | 
sadness | 1,523 | 5,453 | 1,081 | 107 | 8,164 |
trust | - | - | - | - | - | 
joy | 1,592 | 4,202 | 1,092 | 211 | 7,097 | 
surprise | - | - | - | 53 | 53 | 
anticipation | - | - | - | - | - |   
disgust | - | - | 1,066 | 38 | 1,104 |  


## Unlabeled / Raw Datasets
use `getOldTweets` python, downloaded tweets from twitters. Wiki page below are those tweets (Experiment) labeled with mood by using 3 lexicon Libraries to compare the performance
- [#BlackLivesMetter Minnesota](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-Minnesota)
- ~~[#BlackLivesMetter Washington D.C](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-WashingtonDC)~~: 🤦‍♂️ The data quality is not good, exclude for now
- [#BlackLivesMetter Baltimore](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-Baltimore)
- [#BlackLivesMetter by David Eantonio](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-David-Eantonio)

### Unlabeled Combined Baseline Dataset
[Latest Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/unlabeled/baseline-dataset.csv)

| Pluntchik's | Baltimore | David Eantonio | Minnesota | 🟢 Total | Final | 
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| fear | 3,891 | 15,768 | 2,438 | 22,097 | 4,944 (0.78) |
| anger | 4,746 | 4,638 | 1,266 | 10,650 | 1 (1.0) | 
| sadness | 3,841 | 2,614 | 1,615 | 8,070 | 1 (1.0) |
| trust | 10,692 | 3,804 | 10,507 | 25,003 | 8,499 (0.68) |
| joy | 13,208 | 2,421 | 1,916 | 17,545 | 1,806 (0.90) |
| surprise | 810 | 46 | 225 | 1,081 | 1,109 (0) |
| anticipation | 5,698 | 1,384 | 1,286 | 8,368 | 8,500 (0) |
| disgust | 2,853 | 296 | 186 | 3,335 | 3,358 (0) |

# First Baseline Dataset
Following dataset is the combination of labeled and unlabeled datasets from above. and the following is the process 

| Plutchik's | Labeled Dataset | Unlabeled Dataset | 🟢 Total |
| ------------- | ------------- | ------------- | ------------- |
| fear | 3,453 | 4,944 | 8,397 | 
| anger | 8,448 | 1 | 8,449 |
| sadness | 8,164 | 1 | 8,165 | 
| trust | - | 8,499 | 8,499 |
| joy | 7,097 | 1,806 | 8,903 | 
| surprise | 53 | 1,109 | 1,162 | 
| anticipation | - | 8,500 | 8,500 | 
| disgust | 1,104 | 3,358 | 4,462 | 

## Experiment 01

| Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| MultinomialNB with BOW |  0.689 |  0.6355 |  0.757 |  0.6306 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/master/img/validation/0_preliminary/bow_multinomialnb_confusion_matrix.png) |
| SVN with BOW |  0.7538 |  0.7775 |  0.8059 |  0.7684 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/master/img/validation/0_preliminary/bow_svn_confusion_matrix.png) |
| LinearSVC with BOW |  0.8959 |  0.8939 |  0.9026 |  0.8873 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/master/img/validation/0_preliminary/bow_linearsvc_confusion_matrix.png) |
| MultinomialNB with TF-IDF |  0.6575 |  0.5658 |  0.7939 |  0.553 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/master/img/validation/0_preliminary/tf-idf_multinomialnb_confusion_matrix.png) |
| SVN with TF-IDF |  0.8657 |  0.8785 |  0.8895 |  0.872 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/master/img/validation/0_preliminary/tf-idf_svn_confusion_matrix.png) |
| LinearSVC with TF-IDF |  0.877 |  0.8726 |  0.8897 |  0.8617 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/master/img/validation/0_preliminary/tf-idf_linearsvc_confusion_matrix.png) |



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