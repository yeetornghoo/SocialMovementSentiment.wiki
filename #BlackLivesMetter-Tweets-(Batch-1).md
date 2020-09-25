The tweets were downloaded by using [Python](https://github.com/yeetornghoo/PythonTweetDownload). \
Dataset Size: 16,874 Records \
Repository Folder: [dataset/blm_minesota](https://github.com/yeetornghoo/SocialMovementSentiment/tree/master/dataset/blm_minesota) \
Dataset: 
- `Tweets from 15 May to 15 July`
- `Retweet count and favarioute count larger than 20`
- `From Minnesota`

## Process
### Data Cleaning and NLP Tasks
#### I. [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
- Filtered by only english - [01-post-translate-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/01-post-translate-dataset.csv) (16,143 Records)
- Cleaned Tweets - [02-post-cleaning-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/02-post-cleaning-dataset.csv) 
- Tokenized and Lemmatized - [03-post-nlp-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/03-post-nlp-dataset.csv) 
#### II. [Sentiment Classification](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon)
- Labelled With Standard Sentiment Mode - [04-post-sentiment-True-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/04-post-sentiment-True-dataset.csv)
- Labelled With Lexicon Own Sentiment Mode - [04-post-sentiment-False-dataset.csv](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/04-post-sentiment-False-dataset.csv)


## Preliminary Check
Following line chart shows the number of tweets by day. The higher peak is approximately 25k tweets around 28-30 May 2020. There are few days need to remember in order to understand the chart:
-  25 May - Death of George Floyd
-  28 May - Declared State Emergency
-  30 May - Unrest Subside
-  31 May - National Guard Troops Involved
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/01-raw-dataset-count.jpg)

# Sentiment Result
The dataset is classified by the Lexicon Libraries NRC and DepecheMood++. Below are the several method to compare the results

## 1. Intensity Score or Tweet Count
This section will compare the outcome for the classification result either the intensity score or the number of tweet count better? In order to look into this topic, the dataset will be look into it from different angles.

#### 1.1. Smaller Data Range (Linear) 
Following 2 charts only show the data from smaller date range. This date range is few days before and after the death of George Floyd. Following are few interesting observations.
- `joy` is higher in __count__ 
- `sadness` and `anger` are closer in __Intensity Score__
##### a. Intensity Score
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/nrc/lineplot/score_lineplot_by_day_by_period_linear.png)
##### b. Count
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/nrc/lineplot/count_lineplot_by_day_by_period_linear.png)

#### 1.2. Smaller Data Range (Logarithm) 
Same date range but in __logarithm__ view. No obvious different
##### a. Intensity Score
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/nrc/lineplot/score_lineplot_by_day_by_period_log.png)
##### b. Count
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/nrc/lineplot/count_lineplot_by_day_by_period_log.png)

#### 1.3. All Dates
Following 2 charts show all tweets collected, from 1st April to end of July 2020. Following are few interesting observations.
- In general, the `joy` line lower in __intensity score__ but higher in __count__. My understanding count be `joy` actually have no much weight. This is why when we view it in __score__ it become lower. Because it does not catty much weight on `joy`
- By looking at the spike on mid July, `fear` is high in __score__ but lower in __count__. I think this is the opposite of `joy`. Where __intensity score__ brings out the weight of `fear`
##### a. Intensity Score
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/nrc/lineplot/score_lineplot_by_day_linear.png)
##### b. Count
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/nrc/lineplot/count_lineplot_by_day_linear.png)

### Discussion
By comparing the all 6 images above to find out if the Intensity Score or Tweet Count is better. Since both has not obvious different but however the intensity score can bring out more information on July's Spike. __Intensity Score__ is recommended to be used. ❓ To discuss with Dr. Ridzwan, it's ok to use Intensity Score. Currently I just sum the score for each words. 

## 2. NRC or Depechemood++ Lexicon Library Comparison
This section will use the intensity score to compare the outcome of NRC and DepecheMood++. Following images are generated by using the KDE diagrams, it will show the date with higher density of the tweets by mood.

#### 2.1. Standardized the Mood Set (One Chart)
This is a single chart show all the mood __standardized to 6 moods__ ([how to standardized](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Grained-Sentiment-Classification-By-Lexicon)). First one is generated by using NRC and second is from Depechemood++. Following are few interesting observations.
- __NRC__ top 3 moods: `fear`, `joy`, and (`anger` or `sadness`)
- __DepecheMood++__ top 3 moods: `surprise`, `anger`, and `joy`
##### a. NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/nrc/kdeplot/score_kdeplot_by_day_by_period.png)
##### a. DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/dpm/kdeplot/score_kdeplot_by_day_by_period.png)

#### 2.2. Standardized the Mood Set (By Mood)
Following 2 images are the 2 combined charts, each of the chart has 6 sub charts show the line plot and KDE together for each mood.
##### a. NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/nrc/kdeplot/score_kdeplot_by_day_by_period_facetgrid.png) 
##### a. DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/standard/dpm/kdeplot/score_kdeplot_by_day_by_period_facetgrid.png)

#### 2.3. Individual Lexicon Own the Mood Set (One Chart)
##### a. NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/score_kdeplot_by_day_by_period.png)
##### a. DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/dpm/kdeplot/score_kdeplot_by_day_by_period.png)

#### 2.4. Individual Lexicon Own the Mood Set (By Mood)
##### a. NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/score_kdeplot_by_day_by_period_facetgrid.png) 
##### a. DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/dpm/kdeplot/score_kdeplot_by_day_by_period_facetgrid.png)


### Discussion
- As mentioned above, the outcome of the mood from the tweets by using 2 different libraries are quite different.
  - Individual / Own Mood Set
    - __NRC__ top 3 moods: trust`, `fear`, and (`joy` or `anger`)
    - __DepecheMood++__ top 3 moods: `Inspired`, `anger`, and `joy`. (`inspired` is same to `surprise` in standard mood set)
  - Standard / Combined Mood Set
    - __NRC__ top 3 moods: `fear`, `joy`, and (`anger`, `sadness` )
    - __DepecheMood++__ top 3 moods: `surprise`, `anger`, and `joy`
- According to James M. Jasper's [The Emotions of Protest: Affective and Reactive Emotions in and around Social Movements, page 407, Table II](https://sci-hub.tw/10.2307/684696). Following are the example of the "Emotions by Social Setting" suggested by him.
  - Inside the Movement
    - `Anger`, `Outrage`, `indignation` over government actions, reactions to movement demands, responses of media.
  - Outside the Movement
    - `Shock` at loved one's death information ot `Anger` at government decision. 
    - `Outrage` at plans for nuclear plant. 
    - `Indignation` over siting of waste dump.
    - `Resignation` over government inaction.

❓ To discuss with Dr Ridzwan, is __NRC__ or __DepecheMood++__ is better?
If we use
- NRC
  - Original Mood Set will show large number of `trust`
  - Combine Mood set will ignore the `trust`
- DepecheMood++
  - Original or Combined Mood Set will show large number `inspired` or `surprise`
  - `inspired` or `surprise` is too large until the other mood become less obvious.

# More Visualization
## WordClouds
#### Adjective
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/wordcloud/adj_wordclould.png)
#### Noun
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/wordcloud/noun_wordclould.png)
#### Propn
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/wordcloud/propn_wordclould.png)
#### Verb
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/wordcloud/verb_wordclould.png)
## NRC Contour By Mood
### Anger
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_anger.png)
### Disgust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_disgust.png)
### Fear
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_fear.png)
### Joy
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_joy.png)
### Sadness
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_sadness.png)
### Surprise
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_surprise.png)


### Trust
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/blm_minesota/img/individual/nrc/kdeplot/count_kdeplot_by_day_by_period_trust.png)