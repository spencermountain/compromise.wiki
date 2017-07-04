a Part-of-Speech refers to whether a term is being used as a `Verb, Noun, Adjective`, or so on.

It's important to have a sense of how a word is being used, to know which methods & transformations are appropriate for each word. In `compromise`, a term may have any number of POS tags, like:

```javascript
nlp("John's family").terms(0).data() /* => 
[{
  text:'John\'s',
  tags:[
    'Person',
    'Noun', 
    'Possessive'
  }
}] */
```
## Process
The [brill-based](https://en.wikipedia.org/wiki/Brill_tagger) pos-tagger used in nlp_compromise briefly works as follows:

* **[[Lexicon]] lookup** for known-words and their most-frequent tag, like *'walk'*
* **Suffix/Regex patterns** to identify unknown words, like *'All mimsy were the borogoves'*
* **Sentence-level post-processing** to identify mis-identified terms, like *'walk the walk' (Verb the Noun)*
* **[[Chunking|Tokenization]]** of neighbouring words, where appropriate
* **Eventual fallback to Nouns** of unknown words, like *'lactobacillus'*
it runs a few times, until settled. It's pretty quick.
you can view the high-level source [here](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/sentence/pos/tagger.js#L52).

Some tags in nlp_comp are also classes, with ad-hoc methods to extend `Term`.

For example, when a term `t` becomes recognised as a Verb, it earns the method `t.conjugate()`.

nlp_compromise does not use a standard tagset, and avoids three-letter naming-schemes in its API. It maps pretty-closely to [the Penn Tagset](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html), and you can find an up-to-date version of the tagset [here](https://github.com/nlp-compromise/compromise/blob/master/src/tags/tree.js)


## Tagging Issues:
the easiest way to debug a tagging problem is to run `.verbose()` and view the output:
```js
var nlp=require('compromise')
nlp.verbose('tagger'); //show logging for the tagger only
nlp('it is supercalifragilisticexpialidocious')
// 'it'          ->   Pronoun   (lexicon-match)
// 'is'          ->   Copula    (lexicon-match)
//               ->   Verb      (parent-tag)
// 'supercal...' ->   Adjective (suffix-lookup)
```
if you want to change the tagging behaviour, a quick grep will find the 'suffix-lookup' logic, etc.

Tagging is done in a few-dozen separate steps, and in a somewhat-delicate order. Changing tagging behaviour in one place may have unexpected effects, so be sure to run `npm test` :+1: 