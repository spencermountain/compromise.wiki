**compromise** tries to make it easy to 'zoom in' to specific parts of a text, and use them the same way you use anything - operate-on or collect sub-matches easily.

you can use the [.match() syntax](https://github.com/nlp-compromise/compromise/wiki/Match-syntax) to grab any arbitary text or grammatical pattern, but for ease of use, we've defined a few-dozen of the most-common matches - complete with _pretty-careful_ attention to their details and idiosyncracies.

these include:
```coffee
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

checkout the [full API docs](https://observablehq.com/@spencermountain/compromise-api) for more information