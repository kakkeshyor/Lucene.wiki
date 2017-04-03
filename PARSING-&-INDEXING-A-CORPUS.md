#### PARSING & INDEXING A CORPUS

A typical Information Retrieval (IR) experiment pipeline has the following stages: `parse -> index -> search -> evaluate`. This brief write-up describes the Java code that implements the first two stages. The classes involved are `IndexTREC` and `TrecAnalyzer`. TREC is a IR evaluation workshop that maintains data collections composed of documents, queries and relevance judgments (mapping documents relevant to queries) for the IR research community to use for experiments. This mod of Lucene-5.4.0 processes TREC data sets.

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

##### CODE: IndexTREC

[IndexTREC.java](https://github.com/sauparna/LTR/blob/master/src/IndexTREC.java)

Here is a rundown on modifying Lucene's indexing structures to process
TREC data. Everything happens with this block of code in main(), after
command-line arguments have been parsed and starting points
determined:

```Java
Directory dir         = FSDirectory.open(Paths.get(indexPath));
TrecAnalyzer analyzer = new TrecAnalyzer(opt);
IndexWriterConfig iwc = new IndexWriterConfig(analyzer);
iwc.setOpenMode(OpenMode.CREATE);
IndexWriter writer    = new IndexWriter(dir, iwc);
indexDocs(writer, docDir);
writer.close();
```

Functionality for parsing the corpus is implemented in these
functions:

```Java
public static class DocVisitor extends SimpleFileVisitor<Path>
static void parseDoc(IndexWriter writer, Path file)
static void indexDocs(final IndexWriter writer, Path path)
```

A parser, `parseDoc()` is plugged into
`DocVisitor.visitFile()`. `parseDoc()` uses the Jsoup library to parse the
mark-up (XML-like) in TREC documents and pick all the content between
any tag that may exist within a <DOC> tag (which is a unit of TREC
document), except the contents of the <DOCNO> tag, which it passes on
to Lucene to be used as unique identifiers for the
documents. `indexDocs()` uses a `DocVisitor` object to walk a directory
tree and gobble up files. From the programmer's point of view, the
parser is the only bit of engineering that she is able to do, and the
rest of the work is wiring loose ends and plugging open ports. The
block of code in `main()`, is a series of transformations up to the
point of leaving it to `indexDocs()` which sets the ball rolling:

```
indexDocs(IndexWriter(Directory, IndexWriterConfig(TrecAnalyzer(stop, stem))))
```

##### CODE: TrecAnalyzer

[TrecAnalyzer.java](https://github.com/sauparna/LTR/blob/master/src/TrecAnalyzer.java)

The constructor reads a list of stop words into memory and stows away
the name of the stemmer object. Then in TokenStreamComponents the
term-processing pipeline is set up, as before, in a series of
transformations:

```
TokenStreamComponents(StemmerX(StopFilter(LowerCaseFilter(WhitespaceTokenizer()))))
```

This is a conceptual view, where I have quoted the actual object name
from the code (except `StemmerX` which is meant to be one of several
stemmer object from Lucene's libraries chosen at run-time using
reflection), and is not syntactically correct. Nonetheless it sketches
the idea.
