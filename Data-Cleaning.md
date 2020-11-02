Data Cleaning is one of the important steps in NLP. It helps to make sure the baseline dataset is cleaned before any further activitites. In this project, the data cleaning can be divided into 3 parts. 

**Python file: /dataset/{BENCHMARK DATASET}/0_process.py**

<br /><br />
![](https://github.com/yeetornghoo/SocialMovementSentiment/raw/master/wiki/page-data-cleaning/data_cleaning_1.png)

## Step 1: Translation
* Use `googletrans` (Google Translate) to detect the language of the tweets. 
* Only label as English if the "confidence" value return from googletrans is > 0.95
* Remove all None English Tweets

📁 Saved outcome as **01-post-translate-dataset.csv**

## Step 2: Data Cleaning
* Remove Special Characters
* Remove URL (e.g. https://, http://, ftp://)
* Remove Username (e.g. @USERNAME)
* Spelling Correction (Basic)

📁 Saved outcome as **02-post-cleaning-dataset.csv**

## Step 3: Spelling Correction
* Spelling Correction by Self Manage [Dictionary](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/lib/manual_correction/correction.csv)
* Spelling Correction by [https://www.tu-darmstadt.de/](https://www.informatik.tu-darmstadt.de/ukp/research_6/data/spelling_correction/spelling_difficulty_prediction_/index.en.jsp) and the source is [here](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/lib/efc_spelling/EFC)

📁 Saved outcome as **03-post-spelling-dataset.csv**

## Step 4: Standardize Mood
* Rename the mood according to Plutchik's Standard
* Filter out tweets with less than 2 words

📁 Saved outcome as **baseline-dataset.csv**




## Sample Dataset

![](https://github.com/yeetornghoo/SocialMovementSentiment/raw/master/wiki/page-data-cleaning/dataset.jpg)

Columns Explanation
* ori_sentiment - Original Sentiment From the dataset (For backup purposes)
* tweet_text - Cleaned and Spelling Corrected Tweet test
* sentiment - Final / Plutchik's Standard