## Subset Methods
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

checkout the [full API docs](http://compromise.cool/docs) for more information

## Mutability
`compromise` was built to make both editing and matching of text documents easy. These two tasks are sometimes at conflict though, because when editing a subset of the text, it is sometimes unclear which changes *_go-through_* to the original, and which ones don't.

Most edits do mutate the original. Any time you change the text, like this, it mutates: 
```js
var r=nlp('I don\'t know what we\'re yelling about')
r.match('yelling about').toUpperCase()
r.out()
//I don\'t know what we\'re YELLING ABOUT
``` 

sentence-ordering, slicing, and appending also mutate:
```js
var r = nlp('he is nice')
r.match('#Adjectives').append('really')
r.out('text')
//'he is really nice'
```

# .clone()
calling `.clone()` removes all references to the parent object, so that no changes will pass-through:
```js
var r = nlp('he is nice')
var myR = r.clone()
myR.match('#Adjectives').append('really')
myR.out('text')
//'he is really nice'
r.out('text')
//'he is nice'
```