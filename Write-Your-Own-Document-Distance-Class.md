***
NOTE: This is my interpretation of Lucene's scoring, having pieced together the steps in computation of a term's weight from the code and documentation. If you have a better and correct explanation please let me know.

***
Some familiarity with [document distance algorithms](http://kak.tx0.org/IR/TFxIDF) will help place this exposition in context. However, this chapter should be fairly self-explanatory. There are two  *types* of these algorithms, originating several decades ago in experiments done by researchers using two search engines, named *SMART* and *OKAPI*.  SMART's algorithm evolved into what is known as *pivoted document length normalization* (PDLN) and OKAPI's algorithms culminated in the *BM25* algorithm. Both of these use some variant of a *tf-idf* term-weighting equations. 

The weight of a term, `w`, or the tf-idf equation, then takes this form

```
w = tf(f) * df(n) * len(dl)
```

where,

```
w       - Weight of the term in the document.
f       - Term-frequency, or, frequency of the term in the document.
n       - Document-frequency, or, the number of documents the term is in.
dl      - Document length (number of terms).
tf(f)   - Function to modulate the term's local importance.
df(n)   - Function to modulate the term's global importance.
len(dl) - Function to modulate the document's length.
```

It is odd that *tf-idf* does not mention *l*, but that is how things are. To put it simply, the three functions are usually of the form:

```
tf(f)   = tf / (K + tf)
df(n)   = log(N / n)
len(dl) = 1 - s + s * (dl / adl)
```

where,

```
K   - Positive constant that attenuates tf, confining it to the range [0, 1].
log - Logarithmic function.
s   - Another positive constant.
adl - Average document length (in the corpus).
```
Without going any deeper into theory, the description to follow explains a stripped-down *similarity* class and how to add code that implements a computation of the form `f(tf(), df(), len())`, assuming a simplistic form as in

```
        tf           N     1
w =  -------- * log --- * ---
      K + tf         n     l
```

Because df(n) is of the form log(N / n), proportional to the inverse of the document-frequency, it is popularly known as *Inverse Document Frequency (IDF)*.

In the sections that follow, the computation of the above expression for `w` is pointed out in code.

***
### FILL IN A TEMPLATE

`TMPL.java` was derived from [BM25Similarity.java](https://lucene.apache.org/core/5_4_0/core/org/apache/lucene/search/similarities/BM25Similarity.html) by stripping it of most of its bell-n-whistles,

***
#### CODE

[TMPL.java](https://github.com/TheSeaOfRhun/LTR/blob/master/src/TMPL.java)

```java
public class TMPL extends Similarity {
    
    public TMPL() {}

    public float log(double x)
    {
	return (float)(Math.log(x) / Math.log(2.0D));
    }

    public float coord(int overlap, int maxOverlap)
    {
	return 1f;
    }

    public float queryNorm(float valueForNormalization)
    {
	return 1f;
    }

    @Override
    public final SimWeight computeWeight(CollectionStatistics collectionStats,
					 TermStatistics... termStats)
    {
	float N, n, idf, adl;
	idf = 1.0f;
	N   = collectionStats.maxDoc();
	adl = collectionStats.sumTotalTermFreq() / N;
	
	if (termStats.length == 1) {
	    n = termStats[0].docFreq();
	    idf = log(N/n);
	}
	else {
	    for (final TermStatistics stat : termStats) {
		n = stat.docFreq();
		idf += log(N/n);
	    }
	}
	
	return new TFIDFWeight(collectionStats.field(), idf, adl);
    }

    @Override
    public final SimScorer simScorer(SimWeight sw, LeafReaderContext context)
	throws IOException
    {
	TFIDFWeight tw = (TFIDFWeight) sw;
	return new TFIDFScorer(tw, context.reader().getNormValues(tw.field));
    }

    public class TFIDFScorer extends SimScorer
    {
	private final TFIDFWeight tw;
	private final NumericDocValues norms;
    
	TFIDFScorer(TFIDFWeight tw, NumericDocValues norms)
	    throws IOException
	{
	    this.tw    = tw;
	    this.norms = norms;
	}

	@Override
	public float score(int doc, float tf)
	{
	    float idf, dl, adl, K, w;
	    idf = tw.idf;
	    adl = tw.adl;
	    dl = (float)norms.get(doc);
	    K = 1.0f;
	    w = 1.0f;
	    return w;
	}

	@Override
	public float computeSlopFactor(int distance)
	{
	    return 1.0f / (distance + 1);
	}

	@Override
	public float computePayloadFactor(int doc, int start, int end, BytesRef payload)
	{
	    return 1.0f;
	}
    }
  
    public static class TFIDFWeight extends SimWeight
    {
	private final String field;
	private final float idf;
	private final float adl;
	
	public TFIDFWeight(String field, float idf, float adl)
	{
	    this.field = field;
	    this.idf   = idf;
	    this.adl   = adl;
	}

	@Override
	public float getValueForNormalization()
	{
	    return 1.0f;
	}

	@Override
	public void normalize(float queryNorm, float boost) {}
    }    

    @Override
    public final long computeNorm(FieldInvertState state)
    {
	return state.getLength();
    }
}
```

***
#### PARTS TO MODIFY

`TMPL` is modified in two places; `computeWeight()` where the `IDF` is computed and `TFIDFScorer.score()` where the term's weight `w` is computed.

```java
    @Override
    public final SimWeight computeWeight(CollectionStatistics collectionStats,
					 TermStatistics... termStats)
    {
	float N, n, idf, adl;
	idf = 1.0f;
	N   = collectionStats.maxDoc();
	adl = collectionStats.sumTotalTermFreq() / N;
	
	if (termStats.length == 1) {
	    n = termStats[0].docFreq();
	    idf = log(N/n);
	}
	else {
	    for (final TermStatistics stat : termStats) {
		n = stat.docFreq();
		idf += log(N/n);
	    }
	}
	
	return new TFIDFWeight(collectionStats.field(), idf, adl);
    }
```

```java
    public class TFIDFScorer extends SimScorer
    {

     //...

	@Override
	public float score(int doc, float tf)
	{
	    float idf, dl, adl, K, w;
	    idf = tw.idf;
	    adl = tw.adl;
	    dl = (float)norms.get(doc);
	    K = 1.2f;
	    w = (tf / (K + tf)) * idf * (1 / dl);
	    return w;
	}

    //...

    }
```

Extra parentheses is used in the expression for `w` in `TFIDFScorer.score()` so that it visually resembles the expression for `w` shown in the previous section.

***
### COMPUTATION OF THE BM25 ALGORITHM

Here is a more complex computation for `w`; the BM25 algorithm.

``` 
          (k1 + 1) * tf                N - n + 0.5       
w =  ---------------------- * log(1 + ------------- )
                       dl                n + 0.5
     k1 * (1 - b + b * ---)
                       adl
```

where,

```
k1, b - Positive constants.
```

***
#### CODE

[BM25.java](https://github.com/TheSeaOfRhun/LTR/blob/master/src/BM25.java)

The constants `k1` and `b` are initialized in the constructor `BM25()`. The term-frequency, document-frequency, document-length and average-document-length values (`tf`, `idf`, `dl`, `adl`) are available to the `BM25Scorer` object in the method `BM25Scorer.score()` and this is where `w` is computed.

`IDF` is computed in `BM25.computeWeight()`.

Some of the functions whose return values end up in a chain of multiplication later, is made to return `1.0` to prevent them from changing `w`.

```java
public class BM25 extends Similarity
{
    private static float k1;
    private static float b;
    
    public BM25()
    {
	k1 = 1.2f;
	b  = 0.75f;
    }

    public BM25(float k1, float b)
    {
	k1 = k1;
	b  = b;
    }

    public float log(double x)
    {
	return (float)(Math.log(x) / Math.log(2.0D));
    }

    public float coord(int overlap, int maxOverlap)
    {
	return 1f;
    }

    public float queryNorm(float valueForNormalization)
    {
	return 1f;
    }

    @Override
    public final SimWeight computeWeight(CollectionStatistics collectionStats,
					 TermStatistics... termStats)
    {
	float N, n, idf, adl;

	idf = 1.0f;
	
	N = collectionStats.maxDoc();

	if (termStats.length == 1) {
	    n = termStats[0].docFreq();
	    idf = log(1.0f + (N - n + 0.5f) / (n + 0.5f));
	}
	else {
	    for (final TermStatistics stat : termStats) {
		n = stat.docFreq();
		idf += log(1.0f + (N - n + 0.5f) / (n + 0.5f));
	    }
	}
	
	adl = collectionStats.sumTotalTermFreq() / N;

	return new BM25Weight(collectionStats.field(), idf, adl);
    }

    @Override
    public final SimScorer simScorer(SimWeight sw, LeafReaderContext context)
	throws IOException
    {
	BM25Weight bw = (BM25Weight) sw;
	return new BM25Scorer(bw, context.reader().getNormValues(bw.field));
    }

    public class BM25Scorer extends SimScorer
    {
	private final BM25Weight bw;
	private final NumericDocValues norms;

    
	BM25Scorer(BM25Weight bw, NumericDocValues norms)
	    throws IOException
	{
	    this.bw    = bw;
	    this.norms = norms;
	}

	@Override
	public float score(int doc, float tf)
	{
	    float idf, dl, adl, K, w;
	    idf = bw.idf;
	    adl = bw.adl;
	    dl  = (float)norms.get(doc);
	    K   = k1 * (1.0f - b + b * (dl / adl));
	    w   = ((k1 + 1.0f) * tf) / (K + tf) * idf;
	    return w;
	}

	@Override
	public float computeSlopFactor(int distance)
	{
	    return 1.0f / (distance + 1);
	}

	@Override
	public float computePayloadFactor(int doc, int start, int end, BytesRef payload)
	{
	    return 1.0f;
	}
    }
  
    public static class BM25Weight extends SimWeight
    {
	private final String field;
	private final float idf;
	private final float adl;
	
	public BM25Weight(String field, float idf, float adl)
	{
	    this.field = field;
	    this.idf   = idf;
	    this.adl   = adl;
	}

	@Override
	public float getValueForNormalization()
	{
	    return 1.0f;
	}

	@Override
	public void normalize(float queryNorm, float boost) {}
    }    

    @Override
    public final long computeNorm(FieldInvertState state)
    {
	return state.getLength();
    }
}
```
