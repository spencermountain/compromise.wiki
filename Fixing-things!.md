Because it will never be perfect, debugging and fixing issues ought to be as streamlined-as-possible.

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