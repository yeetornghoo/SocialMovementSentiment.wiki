Task Page: https://www.humanizing-ai.com/emocontext.html \
Dataset: https://aka.ms/emocontextdata  \
Dataset Size: 30,158 Records \
Repository Folder: [dataset/labeled/SemEval2019_Task3](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/labeled/SemEval2019_Task3)

### Data Cleaning and NLP Tasks
1. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
   - Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SamEval2019_Task3/01-post-translate-dataset.csv) (30,014 Records)
   - Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SamEval2019_Task3/02-post-cleaning-dataset.csv) 
   - Tokenized and Lemmatized - [03-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SamEval2019_Task3/03-post-nlp-dataset.csv) 

2. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
   - Labelled With Standard Sentiment Mode - [04-post-sentiment-True-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SamEval2019_Task3/04-post-sentiment-True-dataset.csv)
   - Labelled With Lexicon Own Sentiment Mode - [04-post-sentiment-False-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/SemEval2019_Task3/04-post-sentiment-False-dataset.csv)


## Assessment
Table below shows the number of tweets classified the mood by using the lexicon libaries. It is not not confusion matrix (matched mood).
| SamEval 2019 | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| anger (5497) | anger (2296) | angry (481) | anger (2) |
| happy (4210) | joy (5920) | happy (116) | joy (24464) |
| sad (5449) | sadness (3734) | sad (231) | sadness (1070) |
| others (14869) |  |  |  |
|  | anticipation (2576) |  |  |
|  | disgust (568) |  | disgust (9) |
|  | fear (1083) | afraid    149 | fear (6) |
|  | surprise (274) |  | surprise (498) |
|  | trust (5212) |  |  |
|  |  | amused (8763) |  |
|  |  | annoyed (1137) |  |
|  |  | dontcare (1284) |  |
|  |  | inspired (17269) |  |



### SamEval 2019 Versus NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SemEval2018_Task1/img/bar_sameval2018_vs_nrc.png)

### SamEval 2019 Versus DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SemEval2018_Task1/img/bar_sameval2018_vs_dpm.png)

### SamEval 2019 Versus Emo SenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labelled/SemEval2018_Task1/img/bar_sameval2018_vs_esn.png)

## References / Citation