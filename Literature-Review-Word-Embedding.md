
#### [Introduction to Word Embedding and Word2Vec](https://towardsdatascience.com/introduction-to-word-embedding-and-word2vec-652d0c2060fa)
* Word2Vec is a method to construct such an embedding. It can be obtained using two methods (both involving Neural Networks): Skip Gram and Common Bag Of Words (CBOW)


#### [What's the difference between word vectors, word representations and vector embeddings?](https://www.quora.com/Whats-the-difference-between-word-vectors-word-representations-and-vector-embeddings)
There are many ways to represent words in NLP / Computational Linguistics. Two prominent approaches use vectors as their representations. These are, largely speaking:

- **Distributional Semantics**: represent a word with a very high-dimensional sparse vector, where each dimension reflects a context in which the word occurred in the corpus. For example, a context could be another word that appeared in proximity.

- **Word Embeddings**: represent a word with a low-dimensional vector (e.g. 100 dimensions). The dimensions are usually latent, and often obtained using the information as in the distributional semantics approach (e.g. LSA, word2vec).

These vectors are usually used to capture some notion of similarity through dot-products or other vectorial operations.

***

## Reference
- How to use BERT/HuggingFace for Sentiment Analysis
  - https://www.youtube.com/watch?v=Osj0Z6rwJB4
  - https://www.youtube.com/watch?v=8N-nM3QW7O0&feature=youtu.be

***

## Notes
- Type of Transformer: BERT, GPT, XLNET
