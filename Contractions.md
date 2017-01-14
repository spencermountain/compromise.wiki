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