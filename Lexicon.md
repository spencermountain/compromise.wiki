The `compromise` lexicon is a javascript object containing a seed of known words, and their most common part-of-speech.

It's built at runtime through conjugation and transformation of a [few seed datasets](https://github.com/nlp-compromise/compromise/tree/master/src/lexicon).

It's not intended to be used independently, as it is been diffed with the word-suffix rules, as to not offer redundant classification.

Because **compromise** can conjugate all sorts of forms, it only needs to store one grammatical form.
The lexicon was built using the [American National Corpus](http://www.americannationalcorpus.org/), then intersected with the regex rule-list. For example, it lists only 300 verbs, then blasts-out their 1200+ derived forms. You can augment this lexicon by passing in a custom one...

# Adding words
the lexicon can be dynamically updated and changed, to fit your application.
```javascript
var myWords={
  'apple':'Person'
}
var r = nlp('Apple is nice', myWords)
r.out('tags')[0]
// {text:'Apple', tags:['Person', 'Noun']}
```
The keys in the lexicon should be [normalized](./Normalization) terms, (in lowercase), and the values can map to the internal [Part-of-Speech tags](https://github.com/nlp-compromise/compromise/blob/master/src/tags/tree.js), or you can just set things to your own tags.


Multiple-word terms also work. The lexicon can see-past most inflections & punctuation. You can set any custom tags you'd like.
```javascript
var myWords={
  'university of toronto':'Organization',
  'girble':'CuteThing'
}
var r = nlp('he studied girbles at the University-of-Toronto', myWords)
r.match('#CuteThing').found
//true
r.organizations().length
//1
```