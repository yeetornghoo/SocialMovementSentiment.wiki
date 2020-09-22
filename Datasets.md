## Primary Dataset
Primary dataset is the raw dataset collected manually from twitter for sentiment analysis. Currently I have 40k tweets from Minnesota from April to July 2020.

## Secondary Dataset
Secondary dataset download from internet, it can be used to train the model for prediction / classification.
### Saint Paul
- [Crime Incident Report](https://information.stpaul.gov/Public-Safety/Crime-Incident-Report-Dataset/gppb-g9cg)
- [Traffic Stops](https://information.stpaul.gov/Public-Safety/Traffic-Stop-Dataset/kkd6-vvns)
### Minneapolismn
- https://opendata.minneapolismn.gov/datasets/police-stop-data/data
- https://opendata.minneapolismn.gov/datasets/shots-fired/data
- https://opendata.minneapolismn.gov/datasets/police-incidents-2020

## Benchmark Dataset
- ISEAR (International Survey on Emotion Antecedents and Reactions) [link 1](http://www.affective-sciences.org/researchmaterial), [Link 2](https://github.com/PoorvaRane/Emotion-Detector/blob/master/ISEAR.csv)
  - 2020 - [GoEmotions: A Dataset of Fine-Grained Emotions](https://www.aclweb.org/anthology/2020.acl-main.372.pdf)
  - 2020 - [Measuring Emotions in the COVID-19 Real World Worry Dataset](https://arxiv.org/abs/2004.04225)
  - 2020 - [What Sparks Joy: The AffectVec Emotion Database](https://dl.acm.org/doi/abs/10.1145/3366423.3380068)
  - 2019 - [Emotions in texts](https://pubs.ascee.org/index.php/businta/article/view/256)
  - 2019 - [Crowdsourcing and Validating Event-focused Emotion Corpora for German and English](https://arxiv.org/abs/1905.13618)
  - 2019 - [Classifying Text-Based Emotions Using Logistic Regression](https://vfast.org/journals/index.php/VTCS/article/view/551)
- [SamEval 2018 - Task 1](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/SamEval-2018-Task-1:-Affect-in-Tweets)
- [SamEval 2019 - Task3](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/SamEval-2019-Task-3:-EmoContext:-Contextual-Emotion-Detection-in-Text)

# NOTE:
We consider the nine benchmark datasets from Bostan and Klinger (2018)’s Unified Dataset, which vary in terms of their size, domain, quality and taxonomy. In the interest of space, we only discuss three of these datasets here, chosen based on their diversity of domains. In our experiments,
we observe similar trends for the additional benchmarks
1. The International Survey on Emotion Antecedents and Reactions (ISEAR) (Scherer and Wallbott, 1994) is a collection of personal reports
on emotional events, written by 3000 people from different cultural backgrounds. The dataset contains 8k sentences, each labeled with a single emotion. The categories are anger, disgust, fear, guilt, joy, sadness and shame.
2. EmoInt (Mohammad et al., 2018) is part of the SemEval 2018 benchmark, and it contains crowdsourced annotations for 7k tweets. The labels are intensity annotations for anger, joy, sadness, and fear. We obtain binary annotations for these emotions by using .5 as the cutoff.
3. Emotion-Stimulus (Ghazi et al., 2015) contains annotations for 2.4k sentences generated based on FrameNet’s emotion-directed frames. Their taxonomy is anger, disgust, fear, joy, sadness, shame and surprise