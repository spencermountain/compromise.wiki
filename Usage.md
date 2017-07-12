we built **compromise** to be the easiest way to handle, and understand natural english text.
It's built with the trade-offs of standard [rule-based NLP](https://en.wikipedia.org/wiki/Rule-based_system), meaning it is small, and fast-enough to be included easily in a website, and run on keypress.

### Tutorials:
* [Geocoding Social Conversations with NLP and JavaScript](https://www.microsoft.com/reallifecode/2017/06/06/geocoding-social-conversations-nlp-javascript/) - Microsoft real-life-code
* [Text Parsing With NLP Compromise Library](https://eventn.com/recipes/text-parsing-with-nlp-compromise) - Eventn Microservice Recipe
* [Coding Chat Bots](https://www.youtube.com/watch?v=c_hmwFwvO0U) - KahWee Teng- JSConf.Asia 2016
* [Programming with Text](https://www.youtube.com/watch?v=tk_JGu2AbJY) - The Coding Train (older version)

### General Usage:
```js
var nlp = require('compromise')
var doc = nlp('Now this is a story all about how..')
```
The text you enter is immediately:
* [parsed into sentences and into terms](./Tokenization)
* [internally normalized](./Normalization),
* [part-of-speech tagged](./Part-of-Speech-Tagging)

This all happens pretty quickly. You can parse a large novel in [a second or two](./Speed).

you can always get your text back out, doing:
```js
doc.out('text')
```

but to see the stuff it figured-out:
```js
console.log(parsed.out('tags'))
//[ {text:'Now', tags:['Preposition']}, ... ]

//or to pretty-print it in the terminal:
parsed.debug()
//   'Now'           - Preposition
//   'this'          - Determiner
//   'is'            - Copula, Verb, VerbPhrase, PresentTense
//   'a'             - Determiner
//   'story'         - Singular, Noun
```

These [.out()](./Output) methods are handy, but they really become interesting when you grab **a subset** of the text...
```js
parsed.verbs().out('array')
// ['is']

parsed.match('a #Noun').out('normal')
//'a story'

parsed.nouns().out('freq')
//[{text:'story', count:1},
//{text:'life', count:1}]
```

Once you've grabbed these parts of your text, you can also transform them:
```js
var weezer = nlp("Oh-oh and you're Mary-Tyler Moore")
weezer.people().toUpperCase()
weezer.out('text')
//"Uh-oh and you're MARY-TYLER MOORE"

//or inline,
weezer.people().dehyphenate().all().out()
//"Uh-oh and you're MARY TYLER MOORE"
​```

Sometimes you're changing part of a document, but don't want the rest of the document changed at all:
```js
var main = nlp("I don't care what they say about us, anyway")
//make a quick copy:
var clone = main.clone()
clone.contractions().expand() //make a change on it
​
clone.out('text') //'I do not care...'
main.out('text')  //'I don't care...'
```

### Grabbing parts of a text
'zooming-in' to a part of a text that you want is a fun thing to do, and shouldn't require any `for loops` or (much) linguistic jargon.

All subsets of a document, even if it's just one word, share the same API as the whole document - so you can chain your complex stuff together, and act on it in a clean way.

```js
var doc = nlp(freshPrince)

doc.places()
//['West Philidelphia', 'Bel-Air']

doc.match('a couple of #Noun').match('Plural')
//[ 'guys' ]

doc.contractions().length
// 11
```
you can match any pattern you want with the [.match() syntax](./Match-Syntax),
but for the most-common things,
it comes built-in with some pre-tweaked selectors:
```js
var nlp = require('compromise')
var doc = nlp( myManuscript )
doc.people()     // 'Homer J. Simpson'
doc.places()     // 'Ankara, Turkey'
doc.nouns()      // 'riboflavin'
doc.verbs()      // 'will have walked'
doc.values()     // '2 thousand fourty-fourth'
doc.adjectives() // 'nice', 'juicy'
doc.dates()      // 'Tuesday Sept. 4rth'
​
//and a lot more niche ones:
doc.hashtags()      //#Belieber
doc.phoneNumbers()  //'1 (800) 555-4796'
doc.lists()         //'truly, madly, deeply'
doc.clauses()     //'i would', 'but you're on my foot'
doc.questions()     //'how the?'
```
you can see all of them in the [api documentation](http://compromise.cool/docs)

These subsets also provide more methods, for their niche behaviors:
```js
//nouns can do this:
doc.nouns().toPlural()   //'dinosaurs'
doc.nouns().toSingular() //'dinosaur'
​
//verbs can do this:
doc.verbs().toPastTense()  //'walked'
doc.verbs().toInfinitive() //'walk'
​
//values can do this:
doc.values().toCardinal()  //'5'
doc.values().toOrdinal()   //'5th'
doc.values().toTextValue() //'five'
​
✖️nope✖️:
doc.nouns().toPastTense() //✖️ 'dinosaured?'
```
These subsets help clear-up the api. They also let methods overload, so:
```js
doc.people().normalize()
//'Mister J Simpson' -> 'Mr. J. Simpson'
​
doc.values().normalize()
//'Seventy-fifth' -> '75th'
​
doc.acronyms().normalize()
//'F.B.I' -> 'FBI'
```
There will ofcourse never be a perfect subset for every use. To dig into a more specifc part, try a .match():
```js
let r = nlp('in West-Philidelphia, born and raised..')
r.match('(east|west) #Place').out('normal')
//'west philidelphia'
```
in some ways, this resembles a regular-expression, but with grammatical information available 🎈

### More Examples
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
