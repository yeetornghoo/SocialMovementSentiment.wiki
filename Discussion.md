## 25 May 2020
- [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
  - Already Implemented the data cleaning and NLP steps
    - Combine Lemmatized word and standard word - because it check by Lexicon word, so extra word as long as not in the lexicon should not be a problem
    - Do not handle emoji, hashtag, and sarcasms
- [Lexicon Library / Combined Mood Set](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Grained-Sentiment-Classification-By-Lexicon)
  - Constructed a standard single mood set that can be used for NRC and DepecheMood++ for easy comparison
  - Refer to [Sample Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-(Batch-1)) to discuss following
    - Intensity Score or Tweet Count
    - NRC or DepecheMood++