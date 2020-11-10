# Dataset Detail
Dataset: https://data.world/crowdflower/sentiment-analysis-in-text \
Dataset Size: 40,000 Records \
Repository Folder: dataset/labeled/crownflower

# Generate Baseline Dataset
### [Data Cleaning and NLP Tasks](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning)
* Step 1: Translation (39,230 Records)
* Step 2: Data Cleaning (39,230 Records) 
* Step 3: Spelling Correction (39,230 Records) 
* Step 4: Rename the columns name to Plutchik's (39,230 Records) 
* Step 5: Generate Final [Baseline Dataset](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/baseline-dataset.csv)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/0_dataset_sentiment_count.png)

# Baseline Dataset Visualization

## Verb
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/verb_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/verb_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/verb_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/verb_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/verb_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/verb_disgust_word_viz.png)

## Adjective
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/adj_surprise_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/adj_anger_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/adj_sadness_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/adj_fear_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/adj_joy_word_viz.png)
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/baseline/adj_disgust_word_viz.png)



# Lexicon Test
The dataset is executed by using [Lexicon](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon). Table below shows the comparison of the original mood and newly labeled mood.

| Dataset | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| surprise (2,159) 🤏 |  |  |  |
| anger (109) 🤏 |  |  |  |
| sadness (5,114) 🤏 |  |  |  |
| fear (8,369) 🤏 `worry` |  |  |  |
| joy (5,089) 🤏 `happiness` |  |  |  |
| disgust (1,303) 🤏 `hate` |  |  |  |
| boredom (178) |  |  |  |
| empty (795) |  |  |  |
| enthusiasm (744) |  |  |  |
| fun (1,746) |  |  |  |
| love (3,7963) |  |  |  |
| neutral (8,348) |  |  |  |
| relief (1,513) |  |  |  |


### Accuracy Check
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_nrc.png)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_dpm.png)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/bar_crownflower_vs_esn.png)

## References / Citation



***

# Baseline Model Experiment
This section will use the ISEAR dataset to test on Machine Leaning algorithm

## Experiment 01

| Methods | Accuracy | F1 | Precision | Recall | CM |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| MultinomialNB with BOW |  0.4658 |  0.244 |  0.3288 |  0.2574 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/validation/0_preliminary/bow_multinomialnb_confusion_matrix.png) |
| SVN with BOW |  0.4074 |  0.2891 |  0.3334 |  0.2811 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/validation/0_preliminary/bow_svn_confusion_matrix.png) |
| LinearSVC with BOW |  0.4309 |  0.2941 |  0.3024 |  0.2912 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/validation/0_preliminary/bow_linearsvc_confusion_matrix.png) |
| MultinomialNB with TF-IDF |  0.4219 |  0.1564 |  0.2457 |  0.2016 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/validation/0_preliminary/tf-idf_multinomialnb_confusion_matrix.png) |
| SVN with TF-IDF |  0.4263 |  0.2835 |  0.3355 |  0.2749 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/validation/0_preliminary/tf-idf_svn_confusion_matrix.png) |
| LinearSVC with TF-IDF |  0.4596 |  0.2998 |  0.3331 |  0.2959 | ![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/crownflower/img/validation/0_preliminary/tf-idf_linearsvc_confusion_matrix.png) |


