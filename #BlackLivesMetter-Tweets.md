The tweets were downloaded by using [Python](https://github.com/yeetornghoo/PythonTweetDownload). For this dataset, only Tweets from 15 May to 15 July, where the retweet count and favarioute count larger than 20 are used. \
Dataset Size: 16,874 Records \
Repository Folder: [dataset/blm_minesota](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/blm_minesota) \

### Data Cleaning and NLP Tasks
1. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
   - Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/01-post-translate-dataset.csv) (16,143 Records)
   - Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/02-post-cleaning-dataset.csv) 
   - Tokenized and Lemmatized - [03-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/03-post-nlp-dataset.csv) 

2. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
   - Labelled With Standard Sentiment Mode - [04-post-sentiment-True-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/04-post-sentiment-True-dataset.csv)
   - Labelled With Lexicon Own Sentiment Mode - [04-post-sentiment-False-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/04-post-sentiment-False-dataset.csv)