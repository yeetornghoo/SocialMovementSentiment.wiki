## [A review of topic modeling methods](https://sci-hub.se/10.1016/j.is.2020.101582) (2020.4) 
`Topic modeling` `Probabilistic` `Bayesian networks` `Text analysis` `Topic correlation` `Temporal Analysis` `Social Media Analysis` `Inference Algorithms`
- **Year & Auther**: Vayansky, I., & Kumar, S. A. P. (2020)
- **Objective**: Compare few different TM to find best performance
- **Problem Statement**：\
Various TM available and each of them have different pro and con for text analysis,  as well as the ability to handle short texts such as encountered in social media or sparse text data
- **Methods**：
  - Use tf-idf on the text dataset to reduce the scheme / corpus into a V-by-D dimensional matrix. 
  - Run on 7 TM and compare the results
    - Basic Approaches: **LDA** (Latent Dirichlet Allocation)
    - Topic Models with Advanced Topic Relationship: **CTM** (Correlated Topic Model), **PAM** (Pachinko Allocation Model)
    - Time-based Topic Models: **DTM**(Dynamic Topic Models), **CTTM**(Continuous-Time Topic Modeling)
    - Short Text Optimized Topic Models
    - Other Significant Topic Model Designs
- **Findings**:
  - **LDA (Latent Dirichlet Allocation)** - Prone to fault and requires significant optimization for quality results;  optimization is crucial to producing meaningful data and techniques should be thoroughly reviewed to suit the needs.
  - **CTM (Correlated Topic Model)** - LDA samples from a Dirichlet distribution, the topic mixtures in CTM are sampled from a logistic normal distribution;  The CTM is less sensitive to k compared to LDA, but this still presents an obstacle for researchers using this method. One noteworthy limitation of this method is that correlations can only take place between two topics at once; there is no consideration for larger or more complex document relationships. Overall, this is a suitable approach for most any data and would work well with sets which are expected to have strongly correlating topics. 
  - **PAM (Pachinko Allocation Model)** - creates a directed acyclic graph (DAG) mixture model in order to capture a variety of different kinds of topic relationships; involve more optimization and computational expense than LDA, but the relationships it models are unique in that it does not just consider single relationships between two topics like CTM, it considers hierarchies and levels of topics. This is most likely best suited for studies where a detailed topic structure is desired as a result, such as topic modeling for consumer trends or very broad focus datasets for the purpose of pattern discovery
  - **DTM (Dynamic Topic Models)** - LDA treated all documents in a corpus are interchangeably, hence in a sets which span long periods of time LDA may not accurately reflect the changes that occur in topics over time. DTM consider of evolving topics was performed using state space models on the natural parameter space for both the underlying topic multinomials and for logistic normal distributions, which will be used for modeling document specific topic proportions. DTM  is well suited to corpora which span significant time periods, at least several years. Sets which cover less than a year would likely not benefit from the evolution of topics as changes in topic distributions would be much less significant and more difficult to represent in distinct time slices. It has been highly cited in works involving studies on social media and online trends


- **Dataset
- **Experiment
- **Conclusion




| Page | Quote |
| ------------- | ------------- |
| 1 | Topic modeling is a popular statistical tool for extracting latent variables from large datasets. It is particularly well suited for use with text data; however, it has also been used for analyzing bioinformatics data, social data, and environmental data. |
| 2 | Topic modeling was originally developed in the 1980’s and branched off from the subject area of “generative probabilistic modeling”. This type of modeling assumes that observed variables interact with unobserved, or latent, parameters in a specific probabilistic relationship which then generates the data within a dataset. |
| 6 | For most real-world applications using topic modeling, there is not an ideal number of topics established for a corpus prior to generating a model. The means for best determining this value is not well-defined for the majority of topic modeling methods, including LDA. In order to determine this value, researchers often iteratively generate topic models for the same data using different k values and then analyze certain metrics, such as perplexity, to compare the results |
| 6 | For large datasets this is inefficient and imprecise, as the perplexity value of results can fluctuate due to the random nature of the LDA approximation algorithms and internal weight sampling; this process also takes up more time and computational power as the size of the corpus increases, since each individual topic model takes longer to produce [21]. The second assumption made in LDA is that **all the topics are independent of each other**, and therefore this model does not account for correlation between topics. Such correlations are a common part of many types of data, especially text and social media data 
| 6 | There have been a variety of derivations of LDA proposed for specific tasks and improvements. A few examples of these models are the latent Dirichlet mixture model (**LDMM**), matrix factorization through LDA (**fLDA**), and the Hierarchical Latent Dirichlet Allocation (**hLDA**). Each of these new methods combine the traditional features of LDA with another probabilistic or statistical process in order to improve performance, integrate inference or optimization, or consider advance topic relationships while maintaining the basic LDA approach | |
| 10 | **Continuous-Time Topic Modeling**. The consideration of evolving topics was performed using state space models on the natural parameter space for both the underlying topic multinomials and for logistic normal distributions, which will be used for modeling document specific topic proportions. Its basic approach was to chain together a sequence of models based on a defined unit of time, t, which could range from a period of days to a period of years depending on the needs of the dataset. This unit is considered a ‘slice’ of time and is used to form distinct K-component models in which topics produced for slice t are developed from the topics found for slice t-1 [8]. |

## [Aspect-based Sentiment Analysis on mobile phone reviews with LDA](https://sci-hub.se/10.1145/3340997.3341012) (2020.6)
