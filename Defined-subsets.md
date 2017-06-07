a main goal of *compromise* is to make it easy to 'zoom in' to a specific part of a text, and operate or collect the matches easily.

you can use the [.match() syntax](https://github.com/nlp-compromise/compromise/wiki/Match-syntax) to grab any arbitary text or grammatical pattern, but for ease of use, we've defined a few-dozen of the most-common matches - complete with _pretty-careful_ attention to their details and idiosyncracies.

these include:
```
.contractions()
.dates()
.ngrams()
.nouns()
.sentences()
.people()
.values()
.verbs()
.acronyms()
.adjectives()
.adverbs()
.clauses()
.hashTags()
.startGrams()
.endGrams()
.organizations()
.phoneNumbers()
.places()
.questions()
.quotations()
.statements()
.terms()
.topics()
.urls()
```
you can find the source for many of these selections [here](https://github.com/nlp-compromise/compromise/blob/master/src/result/subsets.js)

checkout the [full API docs](http://compromise.cool/docs) for more information
