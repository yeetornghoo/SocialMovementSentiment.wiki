Data Cleaning is one of the important steps in NLP. It helps to make sure the baseline dataset is cleaned before any further activitites. In this project, the data cleaning can be divided into 3 parts. 

**Python file: /dataset/{BENCHMARK DATASET}/0_process.py** \
eg. /dataset/{dataset name}/0_process.py

![](https://github.com/yeetornghoo/SocialMovementSentiment/raw/master/wiki/page-data-cleaning/data_cleaning_1.png)

#### Step 1
* Use `googletrans` (Google Translate) to detect the language of the tweets. 
* Only label as English if the "confidence" value return from googletrans is > 0.95
* Remove all None English Tweets
Saved outcome /dataset/{dataset name}/01-post-translate-dataset.csv

#### Step 2: Replace word and Spelling Error Correction on "tweet_text"
* Remove Special Characters
* Remove URL (e.g. https://, http://, ftp://)
* Remove Username (e.g. @USERNAME)
* Remove # and Split Hashtag by Upper Case (e.g. "IHateYou" to "I Hate You")
* Spelling Correction (Basic)
* Remove Emoji
Saved outcome /dataset/{dataset name}/02-post-cleaning-dataset.csv

#### Step 4:
* Tokenized "tweet_text"
* Correct Spelling Error (Correction Word File /dataset/_custome/correction.csv)
* Tokenized and Lemmatized on "tweet_text" and saved to "lemma_tweet_text"
* Saved outcome /dataset/blm_minesota/03-post-nlp-dataset.csv

### Output - 03-post-nlp-dataset.csv
by end of the steps above, the dataframe will have
* "text": Original Tweet
* "tweet_text": Tokenized Cleaned Tweets
* "lemma_tweet_text": Tokenized Cleaned, Lemmataized Tweets
* ⚠️ During Sentiment Labelling for Lexicon, I used both standard form and lemmatized form.