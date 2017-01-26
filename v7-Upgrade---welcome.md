#:dancer: v7! :dancer:

version 7 is our biggest and most-needed change to this library. It's a many-fold rewrite to the existing api, beginning November 2016, and consisting of 700 commits. It softens many corners in the original workflow, and offers a pretty-fun fresh way of working and playing with english text in all forms.

basically:
```javascript
nlp(myText, myLexicon).mySubset().aSubsetFn().out(myOutput)
```
the idea is to make it simple to 1) *reach-in*, 2) make a change, 3) output any way. 
```javascript
// give it text to structure, parse + interpret
var r = nlp(`Finally, the api is stable.`, {})
//grab a subset and make a transformation..
r.nouns().toUpperCase()
//call a subset-specific method
r.sentences().toExclamation()
//output the new thing as whatever
r.out('text')
//"Finally, the API is stable!"
```

## major takeaways:
* it's now simply called `compromise` (Thanks [Joshua!](https://github.com/jnewman))
* all functionality are now sentence/terms level, instead of the single-term-level
* features a *regex-like* matching scheme for subsets + patterns
* only one universal input, which is consistently tagged/parsed
* structured behavior about consistent/dependent/conflicting POS tags

#### minor takeaways:
demands less working knowledge of internals + grammar :boom: clears-up some immutable/mutable ambiguities :boom: more playful and 'bottom up' :boom: easier adhoc match->tag flows :boom: more traceable decisions

```bash
npm install compromise
```

#so,
###no more `nlp.person(), nlp.value()...`
**every input** will now be pos-tagged, and automatically supplied the appropriate methods of each term.
```javascript
nlp('five years old').values().toNumber().all().out('text')
// '5 years old'
```
if you don't trust this, you can co-erce the POS:
```javascript
nlp('john is cool').tagAs('Noun').toPlural().out('text')
//john is cools
```

###the sentence is what matters
Instead of `Term` objects having the methods & tooling, the library now hoists all this functionality to the main API, so you can filter-down, act-upon, and inspect a list of terms, just as easy as acting on a single term.

... One word is now just a list of words, of length 1.

The idea is that now you can work on **arbitrary** text without **arbitrary** `nlp_compromise` choices getting in the way:
```javascript
r= nlp('singing').verbs().toPastTense()
// sang

r= nlp('would have been singing').verbs().toPastTense()
// would have sang

r= nlp('john is singing. Sara was singing.').verbs().toPastTense().out('array')
//[is, was]
```

##Match/subset-lookup `.match()`
see [match syntax](https://github.com/nlp-compromise/compromise/wiki/Match-syntax)
```javascript
nlp('john is cool and jane is nice').match('#Person is').out('array')
//[ 'john is', 'jane is']
```
more functionality:
```javascript
nlp('john is cool and jane is nice').matchOne('#Person is').out('array')
//[ 'john is']
nlp('john is cool and jane is nice').not('#Person is').out('array')
//[ 'cool', 'nice']
```

##outing, return, output `.out()`
```javascript
nlp('John is cool').out('normal');
nlp('John is cool').out('text');
nlp('John is cool').out('html');
//also allows a cleaner, less-crowded result
nlp('John is cool').out('json');
//and adhoc-scripting
nlp('John is cool').out(myFunction);
```


to see all the new features, see [compromise.cool/demos](http://compromise.cool/demos)

a huge thank you to our [45! contributors](https://github.com/nlp-compromise/compromise/graphs/contributors) to the work.

for low-hanging fruit, checkout [our todo list](https://github.com/nlp-compromise/compromise/wiki/Fun-things-to-try)
