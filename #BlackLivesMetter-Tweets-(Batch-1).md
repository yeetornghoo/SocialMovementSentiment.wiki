The tweets were downloaded by using [Python](https://github.com/yeetornghoo/PythonTweetDownload). \
Dataset Size: 16,874 Records \
Repository Folder: [dataset/blm_minesota](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/blm_minesota) \
Dataset : 
- `Tweets from 15 May to 15 July`
- `Retweet count and favarioute count larger than 20`
- `From Minnesota`

## Preliminary Check
#### Line Chart - Number of Tweets Per Day
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/01-raw-dataset-count.jpg)

## Process
### Data Cleaning and NLP Tasks
1. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
   - Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/01-post-translate-dataset.csv) (16,143 Records)
   - Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/02-post-cleaning-dataset.csv) 
   - Tokenized and Lemmatized - [03-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/03-post-nlp-dataset.csv) 

2. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
   - Labelled With Standard Sentiment Mode - [04-post-sentiment-True-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/04-post-sentiment-True-dataset.csv)
   - Labelled With Lexicon Own Sentiment Mode - [04-post-sentiment-False-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/04-post-sentiment-False-dataset.csv)

# Sentiment Result
The dataset is classified by the Lexicon Libraries NRC and DepecheMood++. Below are the several method to compare the results

## 1. Intensity Score or Tweet Count
This section will compare the outcome for the classification result either the intensity score or the number of tweet count better? Following diagram.

#### 25 May to 05 June 2020
Following 2 diagrams are focus on the time from 25 May to 05 June. First image is the line chart by using Intensity Score and the second image is the tweet count as Y-Axis. By comparing both image, bascially is has not much obviously different between these two images.
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/lineplot/nrc/score_lineplot_by_day_by_period_linear.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/lineplot/nrc/count_lineplot_by_day_by_period_linear.png)

#### 25 May to 05 June 2020 (Log)
Same date range but in __logarithm__ view. No obvious different
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/lineplot/nrc/score_lineplot_by_day_by_period_log.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/lineplot/nrc/count_lineplot_by_day_by_period_log.png)

#### All Dates
Following images are using the full date range collected (April to end of July). Just like the results from above, the outcome from both are not obvious, however if we look at the __July spike, the first image (Intensity Score) is higher. We can assumed that the intensity score can bring out the depth of the sentiment more compare to just number of count__
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/lineplot/nrc/score_lineplot_by_day_linear.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/lineplot/nrc/count_lineplot_by_day_linear.png)

### Conclusion
By comparing the all 6 images above to find out if the Intensity Score or Tweet Count is better. Since both has not obvious different but however the intensity score can bring out more information on July's Spike. __Intensity Score__ is recommended to be used.

 ## 2. NRC or Depechemood++ Lexicon Library