***
NOTE: There is another version of `TMPL.java`, named `TMPLe.java` that involves the bits of code that quantizes `dl` values. The discussion on quantizing `dl`, that follows, should be read along with [TMPLe.java](https://github.com/TheSeaOfRhun/LTR/blob/master/src/TMPLe.java).
***

The document length `dl` is obtained in `TFIDFScorer.score()` by calling

`norms.get(doc)`

Lucene stows away the `dl` for each document at a point in time before score computations take place, and, packs these integers in a single byte; which of course is lossy but is done for reasons of efficiency. Since `dl` is a byte, it has only 256 possible values. `NORM[]` is initialized as a 256-element array of floating point representations of the integers `0` through `255`.

The method `encodeNorm()` is used elsewhere to pack `dl` into a byte. `norms.get(doc)` retrieves that byte, `dl`, for a particular doc. `decodeNorm()` unpacks that byte to a `float` using the look-up table `NORM[]`. The unpacked byte, converted to a `float`, is then used in subsequent computations.

The pieces of code involved in this follow with bits of commentary.

Populate `NORM[]` with 256 possible values and implement the packing and unpacking technique; they are inverse operations of each other;

```java
private static final float[] NORM = new float[256];
static {
   for (int i = 0; i < 256; i++) {
   NORM[i] = SmallFloat.byte315ToFloat((byte)i);
  }
}

//...

protected float decodeNorm(byte b)
{
    return NORM[b & 0xFF];
}

//...

protected byte encodeNorm(int dl)
{
    return SmallFloat.floatToByte315(dl);
}
```

Pick the particular value of `dl` corresponding to a byte returned by `norms.get()`. `norms` is of type `NumericDocValues` which encapsulates a per-document numeric value. Then `dl` is used in the computation of `w`.

```java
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
	    dl = decodeNorm((byte)((byte)norms.get(doc) & 0xFF));
	    K = 1.0f;
	    w = 1.0f;
	    return w;
	}

    //...

}
```
