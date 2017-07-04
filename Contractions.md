`compromise` puts a 'silent token' into the phrase for contractions. Otherwise a meaningful part-of-speech could be neglected, and pos-tagging rules busted.
```javascript
nlp("i'm good.").out('terms')
 [{
   text:"i'm",
   silent_term:'i',
   tags:['Pronoun', 'Noun']
 },
 {
   text:"",
   silent_term:'am',
   tags:['Copula', 'Verb']
 },
 {
   text:'good.',
   silent_term:'',
   tags:['Adjective']
 }]
```
There is a meaningful difference between contractions and possessives. Care is taken not to tag `john's house` as a possible contraction ('john is house'?).

# .contractions()
calling `.contractions()` returns both contracted, and *possible contractions* as a list:
```js
r= nlp(`john is nice. john's cool.`)
r.contractions().out('array')
//['john is', 'john\'s']

r.contractions().expand()
// john is nice. john is cool.

r.contractions.contract()
// john's nice. john's cool.
```