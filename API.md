#generic methods

###inspect:

####[data()](https://nlp-expo.firebaseapp.com/docs#inspect/data)

> *return a handy array of meta-data for this subset. Default subset is sentences, but it can be anything.*

```js
 ${generic[header][fn].example}
```


####[found()](https://nlp-expo.firebaseapp.com/docs#inspect/found)

> *is the match empty or not*

```js
 ${generic[header][fn].example}
```


####[all()](https://nlp-expo.firebaseapp.com/docs#inspect/all)

> *zooms-out from a subset back to the whole input*

```js
 ${generic[header][fn].example}
```


####[debug()](https://nlp-expo.firebaseapp.com/docs#inspect/debug)

> *pretty-print the current selection to the console*

```js
 ${generic[header][fn].example}
```


####[out()](https://nlp-expo.firebaseapp.com/docs#inspect/out)

> *render parsed data as an output. supports `text`, `normal`, `array`, `html`, `grid`, `color`, `debug`*

```js
 ${generic[header][fn].example}
```


####[whitespace()](https://nlp-expo.firebaseapp.com/docs#inspect/whitespace)

> *set before or after whitespace on each match*

```js
 ${generic[header][fn].example}
```


####[normalize()](https://nlp-expo.firebaseapp.com/docs#inspect/normalize)

> *transforms whitespace, case, punctuation, contractions and values, so that they are more standard and workable*

```js
 ${generic[header][fn].example}
```


###array:

####[clone()](https://nlp-expo.firebaseapp.com/docs#array/clone)

> *copy the object, so changes no longer effect the original (make it ~immutable)*

```js
 ${generic[header][fn].example}
```


####[length()](https://nlp-expo.firebaseapp.com/docs#array/length)

> *how many individual matches in the result*

```js
 ${generic[header][fn].example}
```


####[slice()](https://nlp-expo.firebaseapp.com/docs#array/slice)

> *grab a subset of the results*

```js
 ${generic[header][fn].example}
```


####[sort()](https://nlp-expo.firebaseapp.com/docs#array/sort)

> *set a new ordering for the sentences/results. Accepts `alphabetical`, `chronological`, `length`, `wordcount`, `frequency`*

```js
 ${generic[header][fn].example}
```


####[concat()](https://nlp-expo.firebaseapp.com/docs#array/concat)

> *combine two results into one*

```js
 ${generic[header][fn].example}
```


####[flatten()](https://nlp-expo.firebaseapp.com/docs#array/flatten)

> *turn a list of results into one result*

```js
 ${generic[header][fn].example}
```


###case:

####[toTitleCase()](https://nlp-expo.firebaseapp.com/docs#case/toTitleCase)

> *set the first letter of each term as a capital*

```js
 ${generic[header][fn].example}
```


####[toUpperCase()](https://nlp-expo.firebaseapp.com/docs#case/toUpperCase)

> *set all the letters as a capital*

```js
 ${generic[header][fn].example}
```


####[toLowerCase()](https://nlp-expo.firebaseapp.com/docs#case/toLowerCase)

> *set all the letters as a not-capital. Even acronyms and first-letters of sentences*

```js
 ${generic[header][fn].example}
```


####[toCamelCase()](https://nlp-expo.firebaseapp.com/docs#case/toCamelCase)

> *remove whitespace and titlecase the words*

```js
 ${generic[header][fn].example}
```


###punctuation:

####[hyphenate()](https://nlp-expo.firebaseapp.com/docs#punctuation/hyphenate)

> *remove whitespace and add a hyphenate between the words*

```js
 ${generic[header][fn].example}
```


####[dehyphenate()](https://nlp-expo.firebaseapp.com/docs#punctuation/dehyphenate)

> *remove hyphens and add normal whitespace between words*

```js
 ${generic[header][fn].example}
```


###insert:

####[insertBefore()](https://nlp-expo.firebaseapp.com/docs#insert/insertBefore)

> *append a word (or words) before each match*

```js
 ${generic[header][fn].example}
```


####[insertAfter()](https://nlp-expo.firebaseapp.com/docs#insert/insertAfter)

> *append a word (or words) after each match*

```js
 ${generic[header][fn].example}
```


####[insertAt()](https://nlp-expo.firebaseapp.com/docs#insert/insertAt)

> *insert a word or words at a known index (zero-based)*

```js
 ${generic[header][fn].example}
```


###replace:

####[replaceWith()](https://nlp-expo.firebaseapp.com/docs#replace/replaceWith)

> *turn the current selection into something else. Essentially just delete() -> insertAt().*

```js
 ${generic[header][fn].example}
```


####[replace()](https://nlp-expo.firebaseapp.com/docs#replace/replace)

> *turn a new selection into something else. Essentially just match() -> delete() -> insertAt().*

```js
 ${generic[header][fn].example}
```


####[delete()](https://nlp-expo.firebaseapp.com/docs#replace/delete)

> *remove a match from the Text permanently. For a temporary filter, see `.not()`*

```js
 ${generic[header][fn].example}
```


###match:

####[match()](https://nlp-expo.firebaseapp.com/docs#match/match)

> *zoom-in to a subset of the text, using a [regex-like syntax](https:
//github.com/nlp-compromise/compromise/wiki/Match-syntax)*

```js
 ${generic[header][fn].example}
```


####[not()](https://nlp-expo.firebaseapp.com/docs#match/not)

> *return parts of the text that do not match. Like .match() but opposite.*

```js
 ${generic[header][fn].example}
```


####[if()](https://nlp-expo.firebaseapp.com/docs#match/if)

> *returns only the sets which contain this match. Like a Array.filter() method, for your results*

```js
 ${generic[header][fn].example}
```


####[ifNo()](https://nlp-expo.firebaseapp.com/docs#match/ifNo)

> *removes any sets that have this match*

```js
 ${generic[header][fn].example}
```


###split:

####[splitOn()](https://nlp-expo.firebaseapp.com/docs#split/splitOn)

> *split matches into [before, match, after]*

```js
 ${generic[header][fn].example}
```


####[splitBefore()](https://nlp-expo.firebaseapp.com/docs#split/splitBefore)

> *split matches into [before,  match + after]*

```js
 ${generic[header][fn].example}
```


####[splitAfter()](https://nlp-expo.firebaseapp.com/docs#split/splitAfter)

> *split matches into [before + match,  after]*

```js
 ${generic[header][fn].example}
```


###tag:

####[tag()](https://nlp-expo.firebaseapp.com/docs#tag/tag)

> *set a particular interpretation for these terms. Can tag your match as anything. Supported tags do dependency/conflict logic.*

```js
 ${generic[header][fn].example}
```


####[unTag()](https://nlp-expo.firebaseapp.com/docs#tag/unTag)

> *remove a particular tag for all these terms.*

```js
 ${generic[header][fn].example}
```


####[canBe()](https://nlp-expo.firebaseapp.com/docs#tag/canBe)

> *return only terms that have no conflicts with this tag*

```js
 ${generic[header][fn].example}
```

#subset methods


###contractions()

####[data()](https://nlp-expo.firebaseapp.com/docs#contractions/data)

> *return a handy array of meta-data for this the contractions in this text*

```js
 ${subsets[header][fn].example}
```


####[expand()](https://nlp-expo.firebaseapp.com/docs#contractions/expand)

> *turn `didn't` into `did not`, etc*

```js
 ${subsets[header][fn].example}
```


####[contract()](https://nlp-expo.firebaseapp.com/docs#contractions/contract)

> *turn did not into didn't, etc.*

```js
 ${subsets[header][fn].example}
```


####[contracted()](https://nlp-expo.firebaseapp.com/docs#contractions/contracted)

> *show only the contractions that are currently contracted -eg. `i'll` but not `i will`*

```js
 ${subsets[header][fn].example}
```


####[expanded()](https://nlp-expo.firebaseapp.com/docs#contractions/expanded)

> *show only the contractions that are currently not contracted -eg. `he would` but not `he'd`*

```js
 ${subsets[header][fn].example}
```


###dates()

####[data()](https://nlp-expo.firebaseapp.com/docs#dates/data)

> *return an array of meta-data about the dates and times in this text*

```js
 ${subsets[header][fn].example}
```


####[toShortForm()](https://nlp-expo.firebaseapp.com/docs#dates/toShortForm)

> *turn 'Thurs' and 'Sept' into `Thursday` and `September`*

```js
 ${subsets[header][fn].example}
```


####[toLongForm()](https://nlp-expo.firebaseapp.com/docs#dates/toLongForm)

> *turn `Thursday` and `September` into 'Thurs' and 'Sept'*

```js
 ${subsets[header][fn].example}
```


###ngrams()

####[data()](https://nlp-expo.firebaseapp.com/docs#ngrams/data)

> *return a handy array of meta-data for the n-grams in this text*

```js
 ${subsets[header][fn].example}
```


####[unigrams()](https://nlp-expo.firebaseapp.com/docs#ngrams/unigrams)

> *return only the ngrams of size 1*

```js
 ${subsets[header][fn].example}
```


####[bigrams()](https://nlp-expo.firebaseapp.com/docs#ngrams/bigrams)

> *return only the ngrams of size 2*

```js
 ${subsets[header][fn].example}
```


####[trigrams()](https://nlp-expo.firebaseapp.com/docs#ngrams/trigrams)

> *return only the ngrams of size 3*

```js
 ${subsets[header][fn].example}
```


####[sort()](https://nlp-expo.firebaseapp.com/docs#ngrams/sort)

> *the default sort for ngrams - count, then size, then character length. (called by default)*

```js
 ${subsets[header][fn].example}
```


###nouns()

####[data()](https://nlp-expo.firebaseapp.com/docs#nouns/data)

> *return a handy array of meta-data for the nouns in this text*

```js
 ${subsets[header][fn].example}
```


####[isPlural()](https://nlp-expo.firebaseapp.com/docs#nouns/isPlural)

> *return only the plural nouns*

```js
 ${subsets[header][fn].example}
```


####[hasPlural()](https://nlp-expo.firebaseapp.com/docs#nouns/hasPlural)

> *return only the nouns which can be plural (sometimes called 'countable' nouns)*

```js
 ${subsets[header][fn].example}
```


####[toPlural()](https://nlp-expo.firebaseapp.com/docs#nouns/toPlural)

> *transform singular nouns into their plural (inflected) forms*

```js
 ${subsets[header][fn].example}
```


####[toSingular()](https://nlp-expo.firebaseapp.com/docs#nouns/toSingular)

> *transform plural nouns into their singular forms*

```js
 ${subsets[header][fn].example}
```


###sentences()

####[data()](https://nlp-expo.firebaseapp.com/docs#sentences/data)

> *return a handy array of meta-data for the sentences in this text*

```js
 ${subsets[header][fn].example}
```


####[prepend()](https://nlp-expo.firebaseapp.com/docs#sentences/prepend)

> *add a word (or words) at the beginning of these sentences, and move the sentnece's titlecase appropriately*

```js
 ${subsets[header][fn].example}
```


####[append()](https://nlp-expo.firebaseapp.com/docs#sentences/append)

> *add a word (or words) at the end of these sentences, and move the sentnece's punctuation appropriately*

```js
 ${subsets[header][fn].example}
```


####[toPastTense()](https://nlp-expo.firebaseapp.com/docs#sentences/toPastTense)

> *transform the sentences so that they are in the past tense*

```js
 ${subsets[header][fn].example}
```


####[toPresentTense()](https://nlp-expo.firebaseapp.com/docs#sentences/toPresentTense)

> *transform the sentences so that they are in the present tense*

```js
 ${subsets[header][fn].example}
```


####[toFutureTense()](https://nlp-expo.firebaseapp.com/docs#sentences/toFutureTense)

> *transform the sentences so that they are in the future tense*

```js
 ${subsets[header][fn].example}
```


####[toNegative()](https://nlp-expo.firebaseapp.com/docs#sentences/toNegative)

> *turn the sentence negative, so that it means the opposite thing*

```js
 ${subsets[header][fn].example}
```


####[toPositive()](https://nlp-expo.firebaseapp.com/docs#sentences/toPositive)

> *if the sentence is negatively-stated, make it say the opposite thing*

```js
 ${subsets[header][fn].example}
```


####[isPassive()](https://nlp-expo.firebaseapp.com/docs#sentences/isPassive)

> *return only sentences that are passive-tense*

```js
 ${subsets[header][fn].example}
```


####[toExclamation()](https://nlp-expo.firebaseapp.com/docs#sentences/toExclamation)

> *replace the sentence's end punctuation with an exclamation point*

```js
 ${subsets[header][fn].example}
```


####[toQuestion()](https://nlp-expo.firebaseapp.com/docs#sentences/toQuestion)

> *turn the sentence into a question*

```js
 ${subsets[header][fn].example}
```


####[toStatement()](https://nlp-expo.firebaseapp.com/docs#sentences/toStatement)

> *turn the sentence into a statement. Replace it's end punctuation with a period*

```js
 ${subsets[header][fn].example}
```


###people()

####[data()](https://nlp-expo.firebaseapp.com/docs#people/data)

> *return a handy array of meta-data of people mentioned in the text*

```js
 ${subsets[header][fn].example}
```


####[pronoun()](https://nlp-expo.firebaseapp.com/docs#people/pronoun)

> *find the pronoun used to refer to the person, or suggest one based on their inferred gender.*

```js
 ${subsets[header][fn].example}
```


###values()

####[data()](https://nlp-expo.firebaseapp.com/docs#values/data)

> *return a handy array of meta-data for the numbers and values in this text*

```js
 ${subsets[header][fn].example}
```


####[noDates()](https://nlp-expo.firebaseapp.com/docs#values/noDates)

> *remove numbers that are also dates, like in 'June 5th 1999'.*

```js
 ${subsets[header][fn].example}
```


####[toNumber()](https://nlp-expo.firebaseapp.com/docs#values/toNumber)

> *turn a written number like `five thousand five hundred` into it's numerical form, like `5500`*

```js
 ${subsets[header][fn].example}
```


####[toTextValue()](https://nlp-expo.firebaseapp.com/docs#values/toTextValue)

> *turn a number like `5,500` into it's textual form, like `five thousand five hundred`*

```js
 ${subsets[header][fn].example}
```


####[toNiceNumber()](https://nlp-expo.firebaseapp.com/docs#values/toNiceNumber)

> *turn a number into numerical form, but with nice commas, like `5,500`*

```js
 ${subsets[header][fn].example}
```


####[toCardinal()](https://nlp-expo.firebaseapp.com/docs#values/toCardinal)

> *turn `fifth` into `five`, and `5th` into `5`*

```js
 ${subsets[header][fn].example}
```


####[toOrdinal()](https://nlp-expo.firebaseapp.com/docs#values/toOrdinal)

> *turn `five` into `fifth` and `5` into `5th`*

```js
 ${subsets[header][fn].example}
```


####[numbers()](https://nlp-expo.firebaseapp.com/docs#values/numbers)

> *return the actual javascript integers (or floats)*

```js
 ${subsets[header][fn].example}
```


###verbs()

####[data()](https://nlp-expo.firebaseapp.com/docs#verbs/data)

> *return a handy array of meta-data for the verbs and their auxillaries in this text*

```js
 ${subsets[header][fn].example}
```


####[conjugation()](https://nlp-expo.firebaseapp.com/docs#verbs/conjugation)

> *which form of is the verb in currently? PastTense, PresentTense, Infinitive, etc*

```js
 ${subsets[header][fn].example}
```


####[conjugate()](https://nlp-expo.firebaseapp.com/docs#verbs/conjugate)

> *blast-out all conjugated forms of these verbs*

```js
 ${subsets[header][fn].example}
```


####[isSingular()](https://nlp-expo.firebaseapp.com/docs#verbs/isSingular)

> *return only the verbs that are singular, like 'is' but not 'are'*

```js
 ${subsets[header][fn].example}
```


####[isPlural()](https://nlp-expo.firebaseapp.com/docs#verbs/isPlural)

> *return only the verbs that are plural, like 'are' but not 'is'*

```js
 ${subsets[header][fn].example}
```


####[isPositive()](https://nlp-expo.firebaseapp.com/docs#verbs/isPositive)

> *return only the verbs that are not negative, like 'would sing' but not 'would not sing'*

```js
 ${subsets[header][fn].example}
```


####[isNegative()](https://nlp-expo.firebaseapp.com/docs#verbs/isNegative)

> *return only the verbs that are negative, like 'would not sing' but not 'would sing'*

```js
 ${subsets[header][fn].example}
```


####[toNegative()](https://nlp-expo.firebaseapp.com/docs#verbs/toNegative)

> *make the verbs mean the opposite thing - `walk`->`did not walk` etc*

```js
 ${subsets[header][fn].example}
```


####[toPositive()](https://nlp-expo.firebaseapp.com/docs#verbs/toPositive)

> *if the verb is negative, make it not negative*

```js
 ${subsets[header][fn].example}
```


####[toPastTense()](https://nlp-expo.firebaseapp.com/docs#verbs/toPastTense)

> *turn the verb into past tense - `walk`->`walked` etc.*

```js
 ${subsets[header][fn].example}
```


####[toPresentTense()](https://nlp-expo.firebaseapp.com/docs#verbs/toPresentTense)

> *turn the verb into present tense - `walked`->`walks` etc.*

```js
 ${subsets[header][fn].example}
```


####[toFutureTense()](https://nlp-expo.firebaseapp.com/docs#verbs/toFutureTense)

> *turn the verb into future tense - `walked`->`will walk` etc.*

```js
 ${subsets[header][fn].example}
```


####[asAdjective()](https://nlp-expo.firebaseapp.com/docs#verbs/asAdjective)

> *conjugate the verb to its adjectival form - `walk`->`walkable`*

```js
 ${subsets[header][fn].example}
```


###acronyms()

####[data()](https://nlp-expo.firebaseapp.com/docs#acronyms/data)

> *return an array of meta-data for the acronyms in this text*

```js
 ${subsets[header][fn].example}
```


###adjectives()

####[data()](https://nlp-expo.firebaseapp.com/docs#adjectives/data)

> *return an array of meta-data for the adjectives and their adverbs*

```js
 ${subsets[header][fn].example}
```


###adverbs()

####[data()](https://nlp-expo.firebaseapp.com/docs#adverbs/data)

> *return an array of meta-data for the adverbs in this text*

```js
 ${subsets[header][fn].example}
```


###clauses()

####[data()](https://nlp-expo.firebaseapp.com/docs#clauses/data)

> *return an array of words split by sentence phrase (clause)*

```js
 ${subsets[header][fn].example}
```


###hashTags()

####[data()](https://nlp-expo.firebaseapp.com/docs#hashTags/data)

> *return an array of parsed hashtags used in the text*

```js
 ${subsets[header][fn].example}
```


###startGrams()

####[data()](https://nlp-expo.firebaseapp.com/docs#startGrams/data)

> *return an array of subsequences beginning at the start of each sentence or match*

```js
 ${subsets[header][fn].example}
```


###endGrams()

####[data()](https://nlp-expo.firebaseapp.com/docs#endGrams/data)

> *return an array of subsequences ending at the end of each sentence or match*

```js
 ${subsets[header][fn].example}
```


###organizations()

####[data()](https://nlp-expo.firebaseapp.com/docs#organizations/data)

> *return an array of named-organizations in this text*

```js
 ${subsets[header][fn].example}
```


###phoneNumbers()

####[data()](https://nlp-expo.firebaseapp.com/docs#phoneNumbers/data)

> *return an array of parsed phonenumbers in this text*

```js
 ${subsets[header][fn].example}
```


###places()

####[data()](https://nlp-expo.firebaseapp.com/docs#places/data)

> *return an array of locations mentioned in this text*

```js
 ${subsets[header][fn].example}
```


###questions()

####[data()](https://nlp-expo.firebaseapp.com/docs#questions/data)

> *return an array of question sentences in this text*

```js
 ${subsets[header][fn].example}
```


###quotations()

####[data()](https://nlp-expo.firebaseapp.com/docs#quotations/data)

> *return an array of meta-data with the parsed quoations*

```js
 ${subsets[header][fn].example}
```


###statements()

####[data()](https://nlp-expo.firebaseapp.com/docs#statements/data)

> *return an array of sentences that are not questions*

```js
 ${subsets[header][fn].example}
```


###terms()

####[data()](https://nlp-expo.firebaseapp.com/docs#terms/data)

> *split all words into individual results, and return their metadata*

```js
 ${subsets[header][fn].example}
```


###topics()

####[data()](https://nlp-expo.firebaseapp.com/docs#topics/data)

> *return the people, places, and organizations of this text*

```js
 ${subsets[header][fn].example}
```


###urls()

####[data()](https://nlp-expo.firebaseapp.com/docs#urls/data)

> *return an array of urls mentioned in this text*

```js
 ${subsets[header][fn].example}
```




##Noun methods:
```javascript
nlp("earthquakes").nouns().toSingular()
//earthquake

nlp("earthquake").nouns().toPlural()
//earthquakes

nlp('veggie burger').nouns().isPlural()
//false

nlp('church').nouns().toPlural()
//churches
nlp('mayors of toronto').nouns().toPlural()
//mayor of toronto
```

##Verb methods:
```javascript
nlp("walked").verbs().conjugate()
//{ infinitive: 'walk',
//  present: 'walks',
//  past: 'walked',
//  gerund: 'walking'}
nlp('swimming').verbs().toPastTense()
//swam
nlp('swimming').verbs().toPresentTense()
//swims
nlp('swimming').verbs().toFutureTense()
//will swim
```

##Doin stuff
### Sentence segmentation
```javascript
nlp("Hi Dr. Miller the price is 4.59 for the U.C.L.A. Ph.Ds.").sentences().length
// 1
nlp("Tony Danza sells sea-shells").terms().length
// 5
```

### Contractions
```javascript
const t = nlp(`i'll be there`);
t.contractions().expand();
t.out('text')
// "i will be there"
```

### Normalization
compromise is useful for reducing/normalizing text to specific levels:
```javascript
const t = nlp.text(`Dr. John Smith is   five feet tall.`);
t.out('text')
// "Dr. John Smith is   five feet tall."
t.out('normal')
// "dr john smith is 5 feet tall"
t.out('root')
// "john smith is 5 feet tall"
```
* *text*  - returns a pixel-perfect recreation of the input text.
* *normal*  - returns a highly-standardized but readable version of the text. Punctuation, whitespace, numbers, and case are coerced.
* *root*  - returns an 'aggressive-but-accurate' machine-readable reduction. Ordinals -> cardinals, verbs -> infinitive...

### Named-Entity Recognition
```javascript
const str="Oo-ee-oo I look just like Buddy Holly. Oh-oh, and you're Mary Tyler Moore"
nlp(str).topics()
// [ { text: 'mary tyler moore' },
//   { text: 'buddy holly' }
// ]
```
A `Named-Entity` is not always agreed-upon, but it shouldn't be too hard to cherry-pick what you'd like:
```javascript
nlp('').people()
nlp('').organizations()
nlp('').places()
```

### Date parsing
```javascript
nlp("I married April for the 2nd time on June 5th 1998 ").dates().data()
// [{text:'June 5th 1998', year: 1998, month: 5, day: 5 }]
```
### Number parsing
```javascript
nlp("two thousand five hundred and sixty").values()[0].number
// 2560
-nlp("twenty one hundred").values()[0].number
// 2100
-nlp("nine two hundred").values()[0].number
// null
```

#Augmenting the lexicon
you can pass in your own lexicon, so that things are [interpreted how you want them](https://github.com/nlp-compromise/compromise/wiki/Lexicon)
