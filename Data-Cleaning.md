Data Cleaning is one of the important steps in NLP. It helps to make sure the baseline dataset is cleaned before any further activitites. In this project, the data cleaning can be divided into 3 parts. 

**Python file: /dataset/{BENCHMARK DATASET}/0_process.py** \
eg. /dataset/blm_minesota/0_process.py

#### Step 1
* Remove Unwanted Attributes
* Clone the original tweet text "text" (treat as backup) to additional attribute "tweet_text" (Cleaning done on this attribute)
#### Step 2: 
* Detected Tweet Language on "tweet_text"
* Use google translate to detect the langague of the tweets. remove all none english tweets.
* Saved outcome /dataset/blm_minesota/01-post-translate-dataset.csv
#### Step 3: Replace word and Spelling Error Correction on "tweet_text"
* Replace word. For example He's to He is, Don't to Do not
* Remove @USERNAME
* Remove # and Split Hashtag by Upper Case (e.g. "ILoveYou" to "I Love You")
* Replace Emoji to String (⚠️ No further action on it)
* Saved outcome /dataset/blm_minesota/02-post-cleaning-dataset.csv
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