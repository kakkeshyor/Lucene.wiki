A typical Information Retrieval (IR) experiment pipeline has the following stages: 

`parse -> index -> search -> evaluate`

This write-up describes Java code that implements the first three stages. The classes involved are:

- `IndexTREC`
- `TrecAnalyzer`
- `BatchSearch`

[TREC](http://trec.nist.gov) is a IR evaluation workshop that maintains data sets composed of documents, queries and relevance judgments (judgments mapping relevant documents to queries) for the IR research community to use for experiments. This mod of Lucene-5.4.0 can process TREC data sets, and provide a way for the researcher to implement her own search algorithm (aka retrieval model).
***
### PARSE & INDEX A CORPUS

The command-line invocation is

```
java -cp LTR/lib/* IndexTREC -index [w] -doc [x] -stop [y] -stem [z]
```

where

```
[w] - Directory where the index will be placed.
[x] - Directory containing the document corpus.
[y] - A file containing the stop words.
[z] - The class that implements a particular stemming algorithm.
```

The input to `IndexTREC` is a large number of plain text files, each containing a set of documents enclosed in the `<DOC>`, `</DOC>` tags.

```xml
<DOC>
 <DOCNO>A</DOCNO>
 The Hatter opened his eyes very wide on hearing this; but all he 
 said was, 'Why is a raven like a writing-desk?'
</DOC>
<DOC>
 <DOCNO>B</DOCNO>
 LEWIS CARROLL himself proposed an answer in the 1897 final revision
 of Alice's Adventures.
</DOC>
<DOC>
 <DOCNO>C</DOCNO>
 Martin Gardner, in More Annotated Alice (1990) gave two possible
 answers, sent in by readers.
</DOC>
```
***
#### CODE

[IndexTREC.java](https://github.com/sauparna/LTR/blob/master/src/IndexTREC.java)

In this block of code in `main()`, objects are instantiated and the parsing and indexing starts from the call to `indexDocs()`. This function uses a `DocVisitor` object to walk a directory tree and gobble up files (following symbolic links if they exist).

```java
//...

Directory dir         = FSDirectory.open(Paths.get(indexPath));
TrecAnalyzer analyzer = new TrecAnalyzer(opt);
IndexWriterConfig iwc = new IndexWriterConfig(analyzer);
iwc.setOpenMode(OpenMode.CREATE);
iwc.setRAMBufferSizeMB(mem);
iwc.setUseCompoundFile(false);
IndexWriter writer    = new IndexWriter(dir, iwc);
indexDocs(writer, docDir);
writer.close();

//...
```

The steps may be summarized like a chain of function calls. This is a conceptual view, where I have quoted the actual object and function names from the code, and is not syntactically correct. Nonetheless it sketches the idea:

`indexDocs(IndexWriter(Directory, IndexWriterConfig(TrecAnalyzer(stop, stem))))`

The chain of calls

`indexDocs(DocVisitor.visitFile(parseDoc()))`

initiates parsing of the input files. `parseDoc()` uses the [jsoup](https://jsoup.org) library to go over the (XML-like) mark-up in TREC documents and pick the content between any `<DOC>`, `</DOC>` tags (a unit of TREC document).

```java
//...

for (Element elm : soup.select("DOC")) {
	    docno = "x";
	    txt   = "x";
	    for (Element elm_ : elm.children()) {
		if(elm_.tagName().equals("docno")) {
		    docno = elm_.text().trim();
		    elm_.remove();
		}
	    }
	    txt = elm.text();
	    Document doc = new Document();
	    doc.add(new StringField("docno", docno, Field.Store.YES));
	    doc.add(new TextField("contents", txt, Field.Store.NO));
	    writer.addDocument(doc);
}

//...
```

Lucene's internal representation of a document `doc` has a set of fields for storing the document's contents. `doc.add()` stores the contents of the `<DOCNO>`, `</DOCNO>` tags, which is used as a unique identifier of a document, in the `docno` field, and, the entire text grabbed from between the `<DOC>`, `</DOC>` tags is stored in the `contents` field.
***
#### CODE

[TrecAnalyzer.java](https://github.com/TheSeaOfRhun/LTR/blob/master/src/TrecAnalyzer.java)

In this class the steps for tokenizing text and the processing of each token is specified. The constructor reads a list of stop words into memory and also stows away the string naming the stemming algorithm. Then in `createComponents()` the term-processing pipeline is set up, as a series of transformations

`TokenStreamComponents(StemmerX(StopFilter(LowerCaseFilter(WhitespaceTokenizer()))))`

whose details is in this shortened version of the code

```java
public class TrecAnalyzer extends Analyzer
{
    String       stemmer   = null;
    CharArraySet stopwords = null;

    public TrecAnalyzer(String[] opt)
    {
	super();

	if (!opt[0].equals("None")) {
	    Scanner s = new Scanner(new File(opt[0]));
	    ArrayList<String> list = new ArrayList<String>();
	    while (s.hasNext())
		list.add(s.next());
	    s.close();
	    stopwords = StopFilter.makeStopSet(list);
	}
	    
	if (!opt[1].equals("None"))
	    stemmer = opt[1];
    }

    @Override
    protected TokenStreamComponents createComponents(String fieldName)
    {
	Tokenizer   source = new WhitespaceTokenizer();
	TokenStream filter = new LowerCaseFilter(source); // all the stemmers need lower case tokens
	String      pkg    = "org.apache.lucene.analysis.en.";
	 
	if (stopwords != null)
	    filter = new StopFilter(filter, stopwords);

	if (stemmer != null) {
            filter = (TokenStream)Class
                .forName(pkg + stemmer)
                .getConstructor(TokenStream.class)
                .newInstance(filter);
	}

        return new TokenStreamComponents(source, filter);
    }
}
```

The TrecAnalyzer object sets up the following processing steps:

- Token separators - Using `WhitespaceTokenizer()` input text is split into tokens at white spaces.
- Letter casing - `LowerCaseFilter()` transforms characters to lower case.
- Stop words - In the constructor, a `StopFilter` is instantiated with a list of common words to ignore (like `and`, `a`, `the`, `is`, `this`).
- Stemming algorithm - The choice of algorithm to normalize inflections like `ran` and `running`, to `run`. The class is chosen at run-time using reflection.

Finally the specifications are returned, encapsulated in a `TokenStreamComonents` object.
***
### SEARCH

The command-line invocation is

```
java -cp LTR/lib/* BatchSearch -index [v] -queries [w] -similarity [y] -stop [y] -stem [z]
```

where

```
[v] - Path to the directory that contains the index.
[w] - The file containing TREC queries.
[x] - The class name of Lucene's similarity model.
[y] - A file containing the stop words.
[z] - The class that implements a particular stemming algorithm.
```

The class is named `BatchSearch` because it searches a corpus using a batch of queries, which is what typically an IR experiment involves. A set of search results is evaluated (that is, it's quality is measured), and the evaluation measure is averaged over the set of queries.
***
#### CODE

[BatchSearch.java](https://github.com/TheSeaOfRhun/LTR/blob/master/src/BatchSearch.java)

Its interface is not unlike `IndexTREC` in that command-line arguments are parsed to determine the starting points and the block of code in main() does everything.

```java

//...

IndexReader reader       = DirectoryReader.open(FSDirectory.open(Paths.get(index)));
IndexSearcher searcher   = new IndexSearcher(reader);
searcher.setSimilarity(similarity);
TrecAnalyzer analyzer    = new TrecAnalyzer(opt);
SimpleQueryParser parser = new SimpleQueryParser(analyzer, field);

org.jsoup.nodes.Document soup;
String str, qid, txt;
str  = FileUtils.readFileToString(new File(queries));
soup = Jsoup.parse(str);

for (Element elm : soup.select("TOP")) {
    qid = elm.child(0).text().trim();
    txt = elm.child(1).text();
    Query query = parser.parse(txt);
    doBatchSearch(searcher, qid, query, simstr, NUMRET);
}

reader.close();

//...
```

The query parser `parse()` is initialized with the identical `TrecAnalyzer` object used for indexing because document and query text must be parsed using the same rules. Otherwise, if a document's words are normalized using a stemming algorithm, reducing `running` to `run`, while the query's words are not, then a query containing `running` will never match documents containing `running`.

`doBatchSearch()` performs the search, retrieving `numTotalHits` documents and keeping `min(numTotalHits, numret)` documents to prettyprint as the search result. A `HashMap` keeps track of query IDs and is looked up each time to ensure duplicate documents don't get reported in the result.

The view as a series of transformations, in sketchy pseudocode looks like

```
i = IndexSearcher(IndexReader(DirectoryReader(index)))
i.setSimilarity(SimilarityX)
q = SimpleQueryParser(TrecAnalyzer(stop, stem)).parse()

doBatchSearch(i, q)
{
    result = i.search(q, M)
    prettyprint(result)
}
```

`SimilarityX` refers to the name of the similarity class chosen at run-time using reflection. `M` is the number of documents to retrieve. *Similarity* here refers to the concept of computing the similarity of two pieces of text. In Lucene there exists a large variety of classes that implement models of similarity.