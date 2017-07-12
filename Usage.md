we built **compromise** to be the easiest way to handle, and understand natural english text.
It's built with the trade-offs of standard [rule-based NLP](https://en.wikipedia.org/wiki/Rule-based_system), meaning it is small, and fast-enough to be included easily in a website, and run on keypress.

### Tutorials:
* [Geocoding Social Conversations with NLP and JavaScript](https://www.microsoft.com/reallifecode/2017/06/06/geocoding-social-conversations-nlp-javascript/) - Microsoft real-life-code
* [Text Parsing With NLP Compromise Library](https://eventn.com/recipes/text-parsing-with-nlp-compromise) - Eventn Microservice Recipe
* [Coding Chat Bots](https://www.youtube.com/watch?v=c_hmwFwvO0U) - KahWee Teng- JSConf.Asia 2016
* [Programming with Text](https://www.youtube.com/watch?v=tk_JGu2AbJY) - The Coding Train (older version)

### Basic Usage:
```js
var nlp = require('compromise')
var doc = nlp('Now this is a story all about how..')
```
The text you enter is immediately:
* [parsed into sentences,
tokenized into terms](./Tokenization), 
* [internally normalized](./Normalization), 
* and [part-of-speech tagged](./Part-of-Speech-Tagging).
This all happens pretty quickly. You can parse a big document in [a few seconds](./Speed).

to see the whole-thing:
```js
console.log(parsed.out('tags'))
//or to pretty-print the terminal:
parsed.debug()
console.log(parsed.out('tags'))
//or to pretty-print the terminal:
parsed.debug()
//   --
//   'Now'                        - Preposition
//   'this'                       - Determiner
//   'is'                         - Copula, Verb, VerbPhrase, PresentTense
//   'a'                          - Determiner
//   'story'                      - Singular, Noun
//   ...
```
These .out() methods are handy, while we're at it:
```js
parsed.out('text') //character-perfect output
parsed.out('normal') //cleaned-up text format
parsed.out('terms') //individual-word data
parsed.out('html') //sanitized, formatted html
```
but they become more interesting when you grab **a subset** of the text:
```js
parsed.verbs().out('array') // ['is']
parsed.people().out('json') // [ ]
parsed.nouns().out('topk')
//[{text:'story', count:1},
//{text:'life', count:1}]
parsed.verbs().out('array') // ['is']
parsed.people().out('json') // [ ]
parsed.nouns().out('topk')
//[{text:'story', count:1},
//{text:'life', count:1}]
```
```js
var nlp = require('compromise'); // or nlp = window.nlp

nlp('speak').verbs().conjugate();
// [{ past: 'spoke',
//   infinitive: 'speak',
//   gerund: 'speaking',
//   actor: 'speaker',
//   present: 'speaks',
//   future: 'will speak',
//   perfect: 'have spoken',
//   pluperfect: 'had spoken',
//   future_perfect: 'will have spoken'
// }]

nlp('She sells seashells').sentences().toNegative().out('text')
// 'She doesn't sell seashells'

nlp('I fed the dog').replace('the #Noun', 'the cat').out('text')
// 'I fed the cat'

nlp('Tony Hawk did a kickflip').people().data();
// [{ text: 'Tony Hawk' ..}]

nlp('vacuum').nouns().article();
// 'a'

nlp('Tony Hawk').people().pronoun();
// ['he']

nlp('five hundred and sixty').values().toNumber();
// 560

nlp(my-friends-FanFic).topics().out('freq')
// [ { count: 2523, text: 'ross' },
//   { count: 1922, text: 'joey' },
//   { count: 1876, text: 'monica' },
//   ....
```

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

## Normalization:
compromise has three levels of text normalisation:
#### Text
Ensures sane whitespace:
* `nlp.person('Dr. John H. Smith').text()` -> 'Dr. John H. Smith'
* `nlp.text('He ate the eggs.').text()` -> 'He ate the eggs.'

#### Normal
Removes punctuation, capitalisation, hyphens. Still valid & readable:
* `nlp.person('Dr. John H. Smith').normal()` -> 'dr john h smith'
* `nlp.text('He ate the eggs.').normal()` -> 'he ate the eggs'

#### Root
Like lemmatisation, it inflects/conjugates/truncates and gorks the sentence into being more robot-understandable:
* `nlp.person('Dr. John H. Smith').root()` -> 'john smith'
* `nlp.text('He ate the eggs.').root()` -> 'he eat the egg'

## Mutation & .clone()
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

***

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