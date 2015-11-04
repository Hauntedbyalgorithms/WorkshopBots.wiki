# Natural Language Processing (NLP)

Our bots are little automatic language machines, often using a corpus, a lexicon, tweets, headlines, full books, etc. as the starting point for different forms of language combinatorics.

We will be using different forms of [Natural Language Processing (NLP)](https://en.wikipedia.org/wiki/Natural_language_processing) which is a form of computational linguistics where syntaxical and grammatical rules have been formalized into coded procedures.

As we will be working in nodejs we will use String and Array manipulations coupled with regular expressions as a starting point. But we will also use the [Rita](http://rednoise.org/rita) library which has a large spectrum of NLP tools.

## Allison Parrish

A good starting point for understanding the concepts is Allison Parrish's introduction to thinking about Natural Language Processing called [Natural Language Basics with TextBlob](http://rwet.decontextualize.com/book/textblob/?utm_content=buffer138a1&utm_medium=social&utm_source=facebook.com&utm_campaign=buffer). It describes the Python library TextBlob but the concepts can be applied to Rita / nodejs. Python is another computer language (named after Monty Python) which in its syntax is very similar to JavaScript.

On [her website](http://www.decontextualize.com) which has lots of examples on language processing, I recommend looking at her class [Reading and Writing Electronic Text](http://www.decontextualize.com/teaching/rwet/) which is a set of great introductory tutorials.

And I recommend reading the excellent transcript of a talk she gave called [Exploring (Semantic) Space With (Literal) Robots](http://opentranscripts.org/transcript/semantic-space-literal-robots/).

## Daniel Shiffman

During the Introduction to [Programming using P5 workshop](https://github.com/Hauntedbyalgorithms/Workshop_P5/wiki) last week we used Daniel Shiffman's tutorials a lot.
He has also written some of the best tutorials on NLP and his examples use either P5 (client-side) or nodejs (server-side)!!! This is a gold mine for ideas and code.

- [Programming from A to Z tutorials](Programming from A to Z)
- [Programming from A to Z source code](https://github.com/shiffman/A2Z-F15)

## Darius Kazemi

On his [Github](https://github.com/dariusk) [Darius Kazemi](http://tinysubversions.com) has created [a set of lists of things](https://github.com/dariusk/corpora) (in JSON) which you can use in your projects. As he calls it "This project is a collection of static corpora (plural of "corpus") that are potentially useful in the creation of weird internet stuff."

He often posts tutorials of his projects, for example [Metaphor-a-minute](http://tinysubversions.com/2012/05/how-i-built-metaphor-a-minute/). We will be using a template for using Rita that is derived from his [Sorting-bot](http://tinysubversions.com/notes/sorting-bot/).

# Constant

A lot of the ideas for this workshop stem from discussions with [Anne Laforet](http://www.sakasama.net) who is part of the group [Constant](http://www.constantvzw.org/site/). For example, they have made all the [source code](https://gitlab.com/relearn/relearn2014/tree/master) from [Relearn](http://relearn.be/2015/) available.

## Natural Language Programming libraries

- [Nltk - Python](http://www.nltk.org)
- [Natural Language Processing with Python](http://www.nltk.org/book) - an excellent book which explains a lot of NLP concepts and puts then to use
- [Rita - Javascript/Nodejs](http://rednoise.org/rita)
- [TextBlob - Python](http://textblob.readthedocs.org) - a simpler version of NLTK
- [Pattern - Python](http://www.clips.ua.ac.be/pattern) - this includes a French Parser
- [Stanford CoreNLP - Java](http://nlp.stanford.edu/software/corenlp.shtml) - This is a great library which is also ported in languages other than Java.
