A typical Information Retrieval (IR) experiment pipeline has the following stages: 

`parse -> index -> search -> evaluate`

This write-up describes Java code that implements the first three stages. The classes involved are:

- `IndexTREC`
  - public static EnumSet<FileVisitOption> visitor_opts
  - public static class DocVisitor extends SimpleFileVisitor<Path>
    - IndexWriter writer
    - DocVisitor(IndexWriter writer_)
    - public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) 
  - private IndexTREC()
  - static void indexDocs(final IndexWriter writer, Path path)
  - static void parseDoc(IndexWriter writer, Path file)
  - public static void main(String[] args)
 - `TrecAnalyzer`
   - String stemmer
   - CharArraySet stopwords
   - public TrecAnalyzer(String[] opt)
   - TokenStreamComponents createComponents(String fieldName)

[TREC](http://trec.nist.gov) is a IR evaluation workshop that maintains data sets composed of documents, queries and relevance judgments (judgments mapping relevant documents to queries) for the IR research community to use for experiments. This mod of Lucene-5.4.0 can process TREC data sets, and provide a way for the researcher to implement her own search algorithm (aka retrieval model).

#### PARSING & INDEXING A CORPUS

The command-line invocation is

```
java -cp LTR/lib/* IndexTREC -index [w]
     	 	   	     -docs  [x]
			     -stop  [y]
			     -stem  [z]
```

where

```
[w] - Directory where the index will be placed.
[x] - Directory containing the document corpus.
[y] - A file containing the stop words.
[z] - The class that implements a particular stemming algorithm.
```

The input to `IndexTREC is a large number of plain text files, each containing a set of documents enclosed in the `<DOC>` & `</DOC>` tags.

```xml
<DOC>
 <DOCNO>A</DOCNO>
The Hatter opened his eyes very wide on hearing this; but all he 
said was, 'Why is a raven like a writing-desk?'
</DOC>
<DOC>
 <DOCNO>B</DOCNO>
 LEWIS CARROLL himself proposed an answer in the 1897 final revision
 of Alice's Adventures. "Because it can produce a few notes, though
 they are very flat; and it is never put with the wrong end in front!"
</DOC>
<DOC>
 <DOCNO>C</DOCNO>
 Martin Gardner, in More Annotated Alice (1990) gave two possible
 answers, sent in by readers: "both have quills dipped in ink" and
 "because it slopes with a flap".
</DOC>
```

##### CODE

[IndexTREC.java](https://github.com/sauparna/LTR/blob/master/src/IndexTREC.java)

In this block of code in `main()`, objects are instantiated and the parsing and indexing starts from the call to `indexDocs()`. This function uses a `DocVisitor` object to walk a directory tree and gobble up files (following symbolic links if they exist).

```java
	    Directory dir = FSDirectory.open(Paths.get(indexPath));
	    TrecAnalyzer analyzer = new TrecAnalyzer(opt);
	    IndexWriterConfig iwc = new IndexWriterConfig(analyzer);
	    iwc.setOpenMode(OpenMode.CREATE);
	    iwc.setRAMBufferSizeMB(mem);
	    iwc.setUseCompoundFile(false);
	    IndexWriter writer = new IndexWriter(dir, iwc);
	    indexDocs(writer, docDir);
	    writer.close();
```

The steps may be summarized like a chain of function calls. This is a conceptual view, where I have quoted the actual object and function names from the code, and is not syntactically correct. Nonetheless it sketches the idea:

`indexDocs(IndexWriter(Directory, IndexWriterConfig(TrecAnalyzer(stop, stem))))`

The chain of calls

`indexDocs(DocVisitor.visitFile(parseDoc()))`

initiates parsing of the input files. `parseDoc()` uses the [jsoup](https://jsoup.org) library to go over the (XML-like) mark-up in TREC documents and pick the content between any `<DOC>` & `</DOC>` tags (a unit of TREC document).

```java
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
```

Lucene's internal representation of a document `doc` has a set of fields for storing the document's contents. `doc.add()` stores the contents of the `<DOCNO>` & `</DOCNO>` tags, which is used as a unique identifier of a document, in the `docno` field, and, the entire text grabbed from between the `<DOC>` & `</DOC>` tags is stored in the `contents` field.

#### CODE

[TrecAnalyzer.java](https://github.com/TheSeaOfRhun/LTR/blob/master/src/TrecAnalyzer.java)

In this class the steps for tokenizing text and the processing of each token is specified. The constructor reads a list of stop words into memory and also stows away the a string naming the stemming algorithm. Then in `createComponents()` the term-processing pipeline is set up, as a series of transformations

`TokenStreamComponents(StemmerX(StopFilter(LowerCaseFilter(WhitespaceTokenizer()))))`

whose details is in this shortened version of the code

```java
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
```
The TrecAnalyzer object sets up the following processing steps:

- Token separators - Using `WhitespaceTokenizer()` input text is split into tokens at white spaces.
- Letter casing - `LowerCaseFilter()` transforms characters to lower case.
- Stop words - In the constructor, a `StopFilter` is instantiated with a list of common words to ignore (like `and`, `a`, `the`, `is`, `this`).
- Stemming algorithm - The choice of algorithm to normalize inflections like `ran` and `running`, to `run`. The class is chosen at run-time using reflection.

Finally the specifications are returned, encapsulated in a `TokenStreamComonents` object.