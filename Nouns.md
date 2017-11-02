A **#Noun** is a `'person, place, or thing'` that a sentence can be about. Nouns can be grabbed from a text with: 
```js
var doc = nlp('Rob Ford was the mayor of Toronto');
var nouns=doc.nouns()
nouns.out('array')
//['rob ford', 'mayor of toronto']

//or match each noun individually,
doc.match('#Noun')
['rob','ford','mayor','toronto']
```

nouns can also be tagged as
```coffee
Singular, Plural

Person:
  FirstName, LastName, Honorific
  MaleName, FemaleName

Place
  Country
  City
  Address

Organization
  Company
  SportsTeam
  School

Pronoun, Actor, Unit, Demonym, Possessive
```

## Noun inflection
compromise can convert nouns and noun-phrases into singular and plural forms, and back again.

This is done using a list of rules taken from [Damian Conway's paper](http://users.monash.edu/~damian/papers/HTML/Plurals.html), [Bermi Ferrer's library](https://github.com/bermi/Python-Inflector/blob/master/rules/english.py) and learned from stress-testing.

```js
var doc = nlp('dinosaur')
doc.nouns().toPlural()
doc.out('text')
// 'dinosaurs'

doc.nouns().toSingular()
doc.out('text')
// 'dinosaur'
```

notably, compromise will interpret 'noun-phrases' like `mayor of chicago' as one noun:
```js
var doc = nlp('baseball bat')
doc.nouns().toPlural()
doc.out('text')
// 'baseball bats'
```

all pluralizing/inflection logic is found in [./src/text/subset/nouns](https://github.com/nlp-compromise/compromise/tree/dev/src/result/subset/nouns). Terms tagged as a `#Noun` will be passed into there as NounPhrases, to be interpreted.