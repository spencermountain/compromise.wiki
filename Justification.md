`compromise` is not the most accurate, or most clever nlp toolkit. It is though, pretty fun to use.

[![Video](http://img.youtube.com/vi/WuPVS2tCg8s/0.jpg)](http://www.youtube.com/watch?v=WuPVS2tCg8s)

## Justification
If the 80-20 rule applies for most things, the ''94-6 rule'' applies when working with language - by [Zipfs law](http://www.businessinsider.com/zipfs-law-and-the-most-common-words-in-english-2013-10):
>The **[top 10 words](http://www.businessinsider.com/zipfs-law-and-the-most-common-words-in-english-2013-10)** account for 25% of used language.

>The **top 100 words** account for 50% of used language.

>The **top 50,000 words** account for 95% of used language.

On the [Penn treebank](http://www.cis.upenn.edu/~treebank/), for example, this is possible:

* just a 1 thousand word lexicon: **45% accuracy**
* ... then falling back to nouns: **70% accuracy**
* ... then some suffix regexes: **74% accuracy**
* ... then some sentence-level postprocessing: **81% accuracy**

The process is to get some curated data, find the patterns, and list the exceptions. Bada bing, bada boom.
In this way a satisfactory NLP library can be built with breathtaking lightness.

Namely, it can be run right on the user's computer instead of a server.

#### Lexicon
Because the library can conjugate all sorts of forms, it only needs to store one grammatical form.
The lexicon was built using the [American National Corpus](http://www.americannationalcorpus.org/), then intersected with the regex rule-list. For example, it lists only 300 verbs, then blasts-out their 1200+ derived forms. You can augment this lexicon by doing [this](https://github.com/nlp-compromise/compromise/wiki/Lexicon#adding-words)

#### Contractions
It puts a 'silent token' into the phrase for contractions. Otherwise a meaningful part-of-speech could be neglected.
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