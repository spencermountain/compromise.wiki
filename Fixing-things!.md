Because it will never be perfect, debugging and fixing issues ought to be as streamlined-as-possible.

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

## Verb Conjugation Issues:
to fix one-off errors in conjugations, the easiest way is to add to the irregular verbs list. Once the terms are tagged as a `#Verb`, a verbPhrase is pulled-apart into: 
* auxiliaries (like 'will have had'), 
* adverbs (like 'really'), 
* negations (like 'not'), 
* the main verb (like 'walked')

The main verb is first converted into infinitive form - like 'walk'. We then check 'walk' a list of irregulars, and then against a series of rules + patterns to generate its conjugated forms. All conjugation logic is found in [./src/result/subset/verbs](https://github.com/nlp-compromise/compromise/tree/dev/src/result/subset/verbs/methods). It's not too fancy.

## Noun Plural/Singular Issues:
all pluralizing/inflection logic is found in [./src/result/subset/nouns](https://github.com/nlp-compromise/compromise/tree/dev/src/result/subset/nouns). Terms tagged as a `#Noun` will be passed into there as NounPhrases, to be interpreted.

## Value Parsing Issues:
compromise first checks to see if consecutive values are valid, like 'seven hundred eleven' and not `seven eleven`. It then attempts to interpret the value, using a custom parsing strategy.
all number-parsing logic is found in [./src/result/subset/values](https://github.com/nlp-compromise/compromise/tree/dev/src/result/subset/values). Terms tagged as a `#Value` will be passed into there to be picked-at and understood.