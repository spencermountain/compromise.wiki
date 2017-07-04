There is some judgement and decisions about how a text is broken into units, which can effect some applications. Broadly, any input is parsed into a **Text** object, which is understood as a collection of **Terms** objects, which are a collection of **Term** objects. That way, if you have a whole novel, or just one word, you can use the same api.

## Sentences
***compromise*** has a crafty rule-based method for interpreting when a sentence begins and ends.
```javascript
let doc=nlp("Hi Dr. Miller the price is 4.59 for the U.C.L.A. Ph.Ds.")
doc.sentences().length
// 1
```
It can handle non-sentence uses of periods, exclamation marks, and question marks.
A newline is frequently interpreted as a new sentence marker, since `v5.1.0`.

you can browse the source [here](https://github.com/nlp-compromise/compromise/blob/master/src/text/tokenize.js).

## Terms
Some subjective judgement has been put into decisions about where and when to lump/split terms.
It is also a careful matter in which order things are lumped, while POS-judgements are being made.

'black pudding' is one thing, so was one word, in earlier versions of compromise.
that ran into a bunch of gotchas, when it came to conjugating, or pluralizing, or hyphenating, or basically doing anything with the term, without 're-parsing' it.
additionally, 'black' is an adjective too, so should probably be included in a result for `.adjectives()`, and so on..

In brief:
* "President of Mexico" - a collection of terms, but one `.nouns()` result
* "lock up"    - a phrasal verb
* "i wanna"    - a contraction
* "New York"  - a multiple-word term

### Lumping
you can forcefully combine multiple words into one term object, using `.lump()`
```js
var doc=nlp('drove to New York')
doc.places().lump()
doc.out('array')
//['drove','to','new york']
```

### Contractions
see [Contractions](#Contractions)