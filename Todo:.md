lots of work to do! free bugs!

```js
var nlp=require('compromise')

// support greedy '+' better
nlp('would have not had been walking').match('#Auxillary+ #Verb').debug();

// support gerund as nouns
nlp('i like running').sentences().toNegative().debug();

// apostrophe years
nlp('1998\'s collection').debug();

// 'would not'
nlp('I would like that').sentences(0).toNegative().debug()

// inline clone
nlp('parent should not be uppercase').clone().toUpperCase().parent.debug()

// adds 'a' when making singular
nlp('men go').sentences().toPastTense().nouns().toSingular().debug();

// concat guesses sentence-completion
nlp('this is a complete sentence.').concat('this is a second sentence.').sentences().length //1

// escape regex-characters somehow
var r = nlp('it is + politic').debug();
r.match('is \\+', true).debug();
```

other cool ideas:

* Support parsing/conversion of roman numerals

* automatic redaction of people/places/addresses etc

* support a [syllable parsing/output format](https://github.com/nlp-compromise/nlp-syllables)

* support for [US/UK localization](https://github.com/nlp-compromise/nlp-locale)

* front-end text highlighting element/component

* conversion between units - `.temperatures().toCelcius()`

* formality/jargon/readability measurement and conversion

for more ideas, see the [open issues by tag](https://github.com/nlp-compromise/compromise/labels)