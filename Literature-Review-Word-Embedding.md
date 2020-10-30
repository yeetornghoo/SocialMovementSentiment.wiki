




#### [What's the difference between word vectors, word representations and vector embeddings?](https://www.quora.com/Whats-the-difference-between-word-vectors-word-representations-and-vector-embeddings)
There are many ways to represent words in NLP / Computational Linguistics. Two prominent approaches use vectors as their representations. These are, largely speaking:

- **Distributional Semantics**: represent a word with a very high-dimensional sparse vector, where each dimension reflects a context in which the word occurred in the corpus. For example, a context could be another word that appeared in proximity.

- **Word Embeddings***: represent a word with a low-dimensional vector (e.g. 100 dimensions). The dimensions are usually latent, and often obtained using the information as in the distributional semantics approach (e.g. LSA, word2vec).

These vectors are usually used to capture some notion of similarity through dot-products or other vectorial operations.