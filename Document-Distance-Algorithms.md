Lucene has a variety of implementations of *document distance algorithms* to compute the similarity between a query and a document. In Lucene's code and documentation they are called *similarity* classes. In Information Retrieval parlance they are known as *retrieval model* or *model*, because it is a mathematical model of similarity.

The models in LTR are to in the [models](https://github.com/TheSeaOfRhun/LTR) file. Here is a table where the first column are short names LTR uses to identify the actual Java classes.

```
--------------------------------------------------------------------------------------------
Name         Java class name         Notes
--------------------------------------------------------------------------------------------
bm25L        BM25Similarity          Implementation of the BM25 algorithm.
bm25         BM25                    A more accurate BM25 (different from BM25L).
bm25e        BM25e                   BM25 with document-length-encoding.
dfrL         DFRSimilarity
defaultL     DefaultSimilarity       Default computation packaged in Lucene.
ibL          IBSimilarity
lmdirichletL LMDirichletSimilarity   *Language modeling* algorithm.
tmpl         TMPL                    Template for implementing document distance algorithms.
tmple        TMPLe                   Template with document-length-encoding code.
--------------------------------------------------------------------------------------------
```

A full list of models available in Lucene-5.4.0 is on the page [org.apache.lucene.search.similarities](https://lucene.apache.org/core/5_4_0/core/org/apache/lucene/search/similarities/package-summary.html).