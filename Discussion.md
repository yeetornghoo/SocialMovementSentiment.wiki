### 25 Sept 2020
- [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
  - Already Implemented the data cleaning and NLP steps
    - Combine Lemmatized word and standard word - because it check by Lexicon word, so extra word as long as not in the lexicon should not be a problem
    - Do not handle emoji, hashtag, and sarcasms
- [Lexicon Library / Combined Mood Set](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Grained-Sentiment-Classification-By-Lexicon)
  - Lexicon Mode to classify the sentiment. Simple sum the intensity and count the number of tweets.
  - Constructed a standard single mood set that can be used for NRC and DepecheMood++ for easy comparison
  - [Live Tweet Dataset - BLM Mennesota Tweets](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-(Batch-1)) to discuss following
    - To determine the sentiment mood by __Intensity Score__ or __Tweet Count__
    - __NRC__ or __DepecheMood++__
  - Performance Comparison on Benchmark Dataset
    - [ISEAR](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/ISEAR-(International-Survey-on-Emotion-Antecedents-and-Reactions))
    - [SamEval 2018](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/SamEval-2018-Task-1:-Affect-in-Tweets)
    - SamEval 2019 - ⏰ Pending, to be finished before Friday Meeting
- Cross Check Secondary Data - ⏰ Pending, to be finished before Friday Meeting
  - [Saint Paul Crime Incident Report](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Secondary-Dataset---Saint-Paul-Crime-Incident-Report)
- [Research Objective / Question](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Research-Objectives)

*****

### 18 Aug 2020
- To understand more about the data (Down to by hours). Due to the the incident (Death of George Floyd) and Start of Riot very near, might not able to see any meaning full information in such short period of time.
- For Sentiment Analysis, use Lexicon NRC instead of Machine learning. Because the analysis need to explore the depth of the sentiment. (Not only Sad, but how sad)
- Apply the Lexicon Model on benchmark dataset to check accuracy
- Can use Google BERT (New one -> Big Bird)