This article will explain how to use classify the sentiment of the text by using few different **Lexicon Library*

**Python file: /dataset/{BENCHMARK DATASET}/1_label_sentiment.py**\
eg. /dataset/blm_minesota/1_label_sentiment.py

## Execution Configuration
Due each of the Lexicon Library will have own set of Mood Class. This script will have option for you to classify the mood of the text by the Lexicon's Own mood list OR standardized the mood
### Own Mood Class
Go to the 1_label_sentiment.py and update the **is_standard_model = False**. The output of the Python code will have the mood from the own Lexicon
### Own Standard Mood Class
**is_standard_model = True**, run the code with this setting will return the output with standard. 2 Moods (trust, and acticipation) from NRC will be discarded and 2 moods (joy and amused) from DepecheMood++ will be combined as joy

| Standard Mood | NRC| DepecheMood++ | Emo SenticNet|
| ------------- | ------------- | ------------- | ------------- |
| anger | anger | angry | anger |
|disgust | disgust | annoyed | disgust |
| fear | fear | afraid | fear |
| joy | joy | happy, amused | joy |
| sadness | sadness | sad | sadness |
| surprise |surprise | inspired | surprise |
| **EXCLUDED** |trust, anticipation |  |  |

## Lexicon Libraries
### NRC Lexicon
- URL: https://saifmohammad.com/WebPages/NRC-Emotion-Lexicon.htm 
- Lexicon Use: NRC-Emotion-Intensity-Lexicon-v1/OneFilePerEmotion/* (All individual mood files) 
- Mood Class: anger, anticipation, disgust, fear, joy, sadness, surprise, trust
- NRC Lexicon library provide corpus in 8 file (one mood per file) and each mood will have the word and the intensity score. 
#### Steps
1. Get Unique words (Combined Standard and Lemmatized Form) 
2. For-Loop Each Sentence and then For-Loop the words
3. Find the Tweet' Word on each Mood Lexicon File and Extract the Score
4. Count the number of time the words appear and sum the score
5. The mood with higher score will be the final mood for that sentence
6. Added 3 new attribute 
   - nrc_sentiment : Highest Score Mood Name
   - nrc_sentiment_count: Highest Score Mood Count
   - nrc_sentiment_score: Highest Score Mood Score
7. Save the file to /dataset/blm_minesota/tmp/nrc-processed_dataset.csv
#### Limitation
1. TBC

### Depeche Mood ++ Lexicon
- URL: https://github.com/marcoguerini/DepecheMood/tree/master/DepecheMood%2B%2B 
- Lexicon Use: DepecheMood++/DepecheMood_english_token_full.tsv 
- Mood Class: afraid, amused, angry, annoyed, dontcare, happy, inspired, sad
- Depeche Mood library provide only 1 files, inside the file with following content the words and the intensity for each mood
#### Steps
1. Get Unique words (Combined Standard and Lemmatized Form) 
2. For-Loop Each Sentence and then For-Loop the words
3. Find the Tweet' Word on the Mood Lexicon File and Extract the Score/Intensity
4. Count the number of time the words appear and sum the score
5. The mood with higher score will be the final mood for that sentence
6. Added 3 new attribute 
   - dpm_sentiment : Highest Score Mood Name
   - dpm_sentiment_count: Highest Score Mood Count
   - dpm_sentiment_score: Highest Score Mood Score
7. Save the file to /dataset/blm_minesota/tmp/dpm-processed_dataset.csv
#### Limitation
1. The Corpus was build by using the text from website in Philippenes, some words in the corpus are not english
    
### EmoSenticNet Lexicon
- URL: https://sentic.net/downloads/ Lexicon Use: emosenticnet.csv 
- Mood Class: anger, disgust, fear, joy, sadness, surprise']
- EmoSenticNet provide only 1 files, inside the file with following content the words and 1 (yes) or 0 (no) for the mood
#### Steps
1. Get Unique words (Combined Standard and Lemmatized Form) 
2. For-Loop Each Sentence and then For-Loop the words
3. Find the Tweet' Word on the Mood Lexicon File and Extract 1/0. 
4. Sum the mood count. *If the sentence have more than 1 mood with same highest count. the Tweet will not be labelled any mood*
5. Higher mood count will be the final mood for that sentence
6. Added 3 new attribute 
   - esn_sentiment : Highest Score Mood Name
   - esn_sentiment_count: Highest Score Mood Count
   - esn_sentiment_score: Highest Score Mood Score
7. Save the file to /dataset/blm_minesota/tmp/esn-processed_dataset.csv
#### Limitation
1. A lot of "joy" word, end up most of the tweets are labelled as "Joy"
2. it is because this lexicon has no intensity / score, where can only use the number of word to determine the mood. However some cases the tweet have same count for more than one mood.     
    

## Reference
- [1] F. S. Tabak and V. Evrim, "Comparison of emotion lexicons," 2016 HONET-ICT, Nicosia, 2016, pp. 154-158, doi: 10.1109/HONET.2016.7753440. https://ieeexplore.ieee.org/document/7753440