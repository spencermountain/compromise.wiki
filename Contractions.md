`compromise` puts a 'silent token' into the phrase for contractions. Otherwise a meaningful part-of-speech could be neglected, and pos-tagging rules busted.
```javascript
nlp("i'm good.").terms().data()
 [{
   text:"i'm",
   implicit:"i",
   pos:{"PRP":true}
 },
 {
   text:"",
   implicit:"am",
   pos:{"CP":true}
 },
 {
   text:"good.",
   implicit:"",
   pos:{"JJ":true}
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