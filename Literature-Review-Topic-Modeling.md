# Literature Review

## [A review of topic modeling methods](https://sci-hub.se/10.1016/j.is.2020.101582) (2020.4) 
`Topic modeling` `Probabilistic` `Bayesian networks` `Text analysis` `Topic correlation` `Temporal Analysis` `Social Media Analysis` `Inference Algorithms`
- **Year & Author**: Vayansky, I., & Kumar, S. A. P. (2020)
- **Objective**: Compare few different TM to find best performance
- **Problem Statement**：Various TM available and each of them have different pro and con for text analysis,  as well as the ability to handle short texts such as encountered in social media or sparse text data
- **Methods**：
  - Use tf-idf on the text dataset to reduce the scheme / corpus into a V-by-D dimensional matrix. 
  - Run on 7 TM and compare the results
    - Basic Approaches: **LDA** (Latent Dirichlet Allocation)
    - Topic Models with Advanced Topic Relationship: **CTM** (Correlated Topic Model), **PAM** (Pachinko Allocation Model)
    - Time-based Topic Models: **DTM**(Dynamic Topic Models), **CTTM**(Continuous-Time Topic Modeling)
    - Short Text Optimized Topic Models: **SATM** (Self-Aggregating Topic Models)
    - Other Significant Topic Model Designs
- **Findings**:
  - **LDA (Latent Dirichlet Allocation)** - Prone to fault and requires significant optimization for quality results;  optimization is crucial to producing meaningful data and techniques should be thoroughly reviewed to suit the needs.
  - **CTM (Correlated Topic Model)** - LDA samples from a Dirichlet distribution, the topic mixtures in CTM are sampled from a logistic normal distribution;  The CTM is less sensitive to k compared to LDA, but this still presents an obstacle for researchers using this method. One noteworthy limitation of this method is that correlations can only take place between two topics at once; there is no consideration for larger or more complex document relationships. Overall, this is a suitable approach for most any data and would work well with sets which are expected to have strongly correlating topics. 
  - **PAM (Pachinko Allocation Model)** - creates a directed acyclic graph (DAG) mixture model in order to capture a variety of different kinds of topic relationships; involve more optimization and computational expense than LDA, but the relationships it models are unique in that it does not just consider single relationships between two topics like CTM, it considers hierarchies and levels of topics. This is most likely best suited for studies where a detailed topic structure is desired as a result, such as topic modeling for consumer trends or very broad focus datasets for the purpose of pattern discovery
  - **DTM (Dynamic Topic Models)** - LDA treated all documents in a corpus are interchangeably, hence in a sets which span long periods of time LDA may not accurately reflect the changes that occur in topics over time. DTM consider of evolving topics was performed using state space models on the natural parameter space for both the underlying topic multinomials and for logistic normal distributions, which will be used for modeling document specific topic proportions. DTM  is well suited to corpora which span significant time periods, at least several years. Sets which cover less than a year would likely not benefit from the evolution of topics as changes in topic distributions would be much less significant and more difficult to represent in distinct time slices. It has been highly cited in works involving studies on social media and online trends
  - **CTTM (Continuous-Time Topic Modeling)** 🧪 - Topics within social media and networks may change very quickly as a result of viral trends but may still
be influenced by reoccurring temporal events, such as holidays or elections, or by unpredictable external or global events, such as war, civil unrest, and disasters. All these influences may span different periods of time or co-occur during the same time periods. LDA and correlated topic model algorithms has  poor topic coherence and high levels of perplexity. DTM better but it still cannot realistically map the changing patterns
over time.  This model would be recommended for any research which is highly dependent on complex or irregular temporal events, historical events, and viral trends. Overall, this approach is highly versatile and could be used for nearly any application, however its value for temporal and correlated data analysis should be considered predominantly when selecting over other topic modeling processes
  - **SATM (Self-Aggregating Topic Models)** 🧪 - Topic modeling is frequently used for online document classification and trend analysis, it has been shown that traditional topic modeling approaches struggle when it comes to documents gathered from social media sites, which are often subject to a character limit and thus have a significantly shorter document length. This model does not aggregate by author or by keyword metrics, such as hashtags, but instead aggregates short texts with similar topics. Using data from news websites, titles for conference papers in several computer science fields, questions asked on a particular website, and labeled website-linked tweets, it was demonstrated that _SATM outperformed LDA, MU, and DSTM_ consistently at short text topic modeling, although other methods may have been competitive
- **Dataset**:
- **Experiment**:
- **Conclusion**:
LDA is the most frequently use method for topic modeling but it cannot handle more complex scenarios as mentioned above. So can refer to the diagram below and pick the right Topic Modeling according to the needs.

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/wiki/lr/lr-2020.4-1.jpg)

- **Quote** 

| Page | Quote |
| ------------- | ------------- |
| 1 | Topic modeling is a popular statistical tool for extracting latent variables from large datasets. It is particularly well suited for use with text data; however, it has also been used for analyzing bioinformatics data, social data, and environmental data. |
| 2 | Topic modeling was originally developed in the 1980’s and branched off from the subject area of “generative probabilistic modeling”. This type of modeling assumes that observed variables interact with unobserved, or latent, parameters in a specific probabilistic relationship which then generates the data within a dataset. |
| 6 | For most real-world applications using topic modeling, there is not an ideal number of topics established for a corpus prior to generating a model. The means for best determining this value is not well-defined for the majority of topic modeling methods, including LDA. In order to determine this value, researchers often iteratively generate topic models for the same data using different k values and then analyze certain metrics, such as perplexity, to compare the results |
| 6 | For large datasets this is inefficient and imprecise, as the perplexity value of results can fluctuate due to the random nature of the LDA approximation algorithms and internal weight sampling; this process also takes up more time and computational power as the size of the corpus increases, since each individual topic model takes longer to produce [21]. The second assumption made in LDA is that **all the topics are independent of each other**, and therefore this model does not account for correlation between topics. Such correlations are a common part of many types of data, especially text and social media data 
| 6 | There have been a variety of derivations of LDA proposed for specific tasks and improvements. A few examples of these models are the latent Dirichlet mixture model (**LDMM**), matrix factorization through LDA (**fLDA**), and the Hierarchical Latent Dirichlet Allocation (**hLDA**). Each of these new methods combine the traditional features of LDA with another probabilistic or statistical process in order to improve performance, integrate inference or optimization, or consider advance topic relationships while maintaining the basic LDA approach | |
| 10 | **Continuous-Time Topic Modeling**. The consideration of evolving topics was performed using state space models on the natural parameter space for both the underlying topic multinomials and for logistic normal distributions, which will be used for modeling document specific topic proportions. Its basic approach was to chain together a sequence of models based on a defined unit of time, t, which could range from a period of days to a period of years depending on the needs of the dataset. This unit is considered a ‘slice’ of time and is used to form distinct K-component models in which topics produced for slice t are developed from the topics found for slice t-1 [8]. |

## [Using Topic Modeling Methods for Short-Text Data: A Comparative Analysis](https://www.frontiersin.org/articles/10.3389/frai.2020.00042/full) (2020.5)
`Aspect-based` `LDA` `Short-Text` `LSA` `non-negative matrix factorization` `random projection` `PCA`
- **Year & Author**: 2020, Rania Albalawi1
- **Objective**: investigates the topic modeling subject and its common application areas, methods, and tools. Also, we examine and compare five frequently used topic modeling methods, as applied to short textual social data, to show their benefits practically in detecting important topics.
- **Problem Statement**：With the growth of online social network platforms and applications, large amounts of textual user-generated content are created daily in the form of comments, reviews, and short-text messages. As a result, users often find it challenging to discover useful information or more on the topic being discussed from such content. Machine learning and natural language processing algorithms are used to analyze the massive amount of textual social media data available online, including topic modeling techniques that have gained popularity in recent years
- **Methods**：Use **latent semantic analysis**, **latent Dirichlet allocation**, **non-negative matrix factorization**, **random projection**, and **principal component analysis**. Two textual datasets were selected to evaluate the performance of included topic modeling methods based on the topic quality and some standard statistical evaluation metrics, like recall, precision, F-score, and topic coherence. 
  - Steps
    1. Data Processing: stop-word removal, stemming, lemmatizing, tokenization, identifying n-gram procedures, and other data cleanings like lowercase
transformation and punctuation removal
    2. TF-IDF and Run with TM, check **R**ecall, **P**recision, **F**-score
- **Findings**:

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/wiki/lr/lr-2020.5-1.jpg)

- **Dataset**: [20-newsgroup](http://people.csail.mit.edu/jrennie/20Newsgroups/) and [Facebook conversations](https://github.com/Rania2016/20-FACEBOOK-CONVERSATIONS)
- **Experiment**:
- **Conclusion**: LDA has better performance than other, PCA second, NMF third

## [Aspect-based Sentiment Analysis on mobile phone reviews with LDA](https://sci-hub.se/10.1145/3340997.3341012) (2020.6)
`TM` `LDA`
- **Year & Author**: 2020, Ye Yiran
- **Objective**:  aspects should also be weighted for highlighting significance of various aspects appropriate to a domain
- **Problem Statement**：
- **Methods**：
  1. Topic Modeling: LDA 
  2. Download Data and Label topic and sentiment (SentiWordNet, +ve and -ve)
- **Findings**: The accuracy of aspect screen was measured at 81%, aspect camera was measured at 77%, and aspect battery was measured at 79%
- **Dataset**: Amazon Dataset

## [Short Text Topic Modeling Techniques, Applications, and Performance: A Survey](https://sci-hub.se/10.1109/tkde.2020.2992485) (2020.7)
`Topic modeling` `Short text` `Sparseness` `Short text topic modeling`
- **Year & Author**: 2020, Jipeng Qiang
- **Objective**: Comprehensive review of various short text topic modeling techniques proposed in the literature
- **Problem Statement**：Traditional long text topic modeling algorithms (e.g., PLSA and LDA) based on word co-occurrences cannot solve this problem very well since only very limited word co-occurrence information is available in short texts. 
- **Findings**:
  - Dirichlet multinomial mixture (DMM) based methods:
  - Global word co-occurrences based methods
  - Self-aggregation based methods
- **Dataset**: 6 datasets to verify the models
- **Conclusion**: word embeddings (LF-DMM, GPU-DMM, and GPUPDMM) are the most promising in short text topic modeling,

## [An evaluation of document clustering and topic modelling in two online social networks: Twitter and Reddit](https://sci-hub.se/10.1016/j.ipm.2019.04.002) (2019.13)
`Twitter` `Reddit`
- **Year & Author**: 2019, Stephan A. Curiskis
- **Objective**: Evaluate several techniques for document clustering and topic modelling on three datasets from Twitter and Reddit. We benchmark four different feature representations derived from term-frequency inverse-document-frequency (tf-idf) matrices and word embedding models combined with four
clustering methods, and we include a Latent Dirichlet Allocation topic model for comparison
- **Problem Statement**：Many techniques have been developed over the years, ranging from text mining and clustering methods to latent topic models and neural embedding approaches. However, many of these methods deliver poor results when applied to OSN data as such text is notoriously short and
noisy, and often results are not comparable across studies.
- **Methods**：
  1. Data Preparation: nltk (tokenize), TfidfVectorizer function from sklearn 0.19.1 for the tfidf method and the weighted word2vec
  2. Feature representations: tf-idf, word2vec, bag of words, doc2vec
  3. Clustering: k-means clustering algorithm, hierarchical agglomerative clustering algorithm, Non-negative Matrix Factorisation
(NMF) algorithm, DBSCAN clustering algorithm
- **Findings**:
- **Dataset**: 
  - Twitter stream filtered by #Auspol, 29,283 tweets
  - RepLab 2013 competition Twitter data, 2657 tweets
  - Reddit data from May 2015, 40,000 parent comments
- **Conclusion**: 
  - doc2vec and tf-idf weighted mean word embedding representations delivered better results than simple averages of word embedding vectors in document clustering tasks
  - k-means clustering provided the best performance with doc2vec embeddings