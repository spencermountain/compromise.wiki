# generic methods

### inspect:

#### [data()](https://nlp-expo.firebaseapp.com/docs#inspect/data)

> *return a handy array of meta-data for this subset. Default subset is sentences, but it can be anything.*

```js
 nlp('The stage was set for the Alan Parsons Project! Which I believe was some sort of hovercraft.').data()
//[{normal:'the stage was set...'}]
```


#### [found()](https://nlp-expo.firebaseapp.com/docs#inspect/found)

> *is the match empty or not*

```js
 nlp('oh say can you see?').match('see').found
//true
```


#### [all()](https://nlp-expo.firebaseapp.com/docs#inspect/all)

> *zooms-out from a subset back to the whole input*

```js
 nlp('this is yelling').verbs().toTitleCase().all().out()
//this IS yelling
```


#### [debug()](https://nlp-expo.firebaseapp.com/docs#inspect/debug)

> *pretty-print the current selection to the console*

```js
 nlp('wayne’s world, party time, excellent- weeeyooweeeyoo!').debug().out()
```


#### [out()](https://nlp-expo.firebaseapp.com/docs#inspect/out)

> *render parsed data as an output. supports `text`, `normal`, `array`, `html`, `grid`, `color`, `debug`*

```js
 nlp('you might say there’s a little Uter in all of us').match('#Adjective uter').out('html')
//<span><span class="nl-Adjective">little</span>&nbsp;<span class="nl-Person nl-FirstName">Uter</span></span>
```


#### [whitespace()](https://nlp-expo.firebaseapp.com/docs#inspect/whitespace)

> *set before or after whitespace on each match*

```js
 nlp('We like Roy! We like Roy!').whitespace.before('   ').out()
//We like Roy!   We like Roy!
```


#### [normalize()](https://nlp-expo.firebaseapp.com/docs#inspect/normalize)

> *transforms whitespace, case, punctuation, contractions and values, so that they are more standard and workable*

```js
 nlp(' so... you like   DONUTS? have all the donuts in the WORLD!!!').normalize().sentences(0).out()
//So you like donuts?
```


### array:

#### [clone()](https://nlp-expo.firebaseapp.com/docs#array/clone)

> *copy the object, so changes no longer effect the original (make it ~immutable)*

```js
 nlp('would somebody please think of the children').clone().toUpperCase().parent.out()
//would somebody please think of the children
```


#### [length()](https://nlp-expo.firebaseapp.com/docs#array/length)

> *how many individual matches in the result*

```js
 nlp('jackie kennedy and aristotle onassis').people().length
//2
```


#### [slice()](https://nlp-expo.firebaseapp.com/docs#array/slice)

> *grab a subset of the results*

```js
 nlp('Homer, have you been eating that sandwich again?').terms().slice(0, 3).out()
//Homer, have you
```


#### [sort()](https://nlp-expo.firebaseapp.com/docs#array/sort)

> *set a new ordering for the sentences/results. Accepts `alphabetical`, `chronological`, `length`, `wordcount`, `frequency`*

```js
 nlp('Larry, Curly, and Moe').people().sort('alphabetical').out('array')
//Curly, Larry, Moe
```


#### [concat()](https://nlp-expo.firebaseapp.com/docs#array/concat)

> *combine two results into one*

```js
 nlp('My name is Otto.').concat(nlp('i love to get blotto')).length()
//2
```


#### [flatten()](https://nlp-expo.firebaseapp.com/docs#array/flatten)

> *turn a list of results into one result*

```js
 nlp('sex cauldron? I thought they closed that place down.').flatten().length()
//1
```


### case:

#### [toTitleCase()](https://nlp-expo.firebaseapp.com/docs#case/toTitleCase)

> *set the first letter of each term as a capital*

```js
 nlp('jupiter, pluto and mars').nouns().toTitleCase().all().out()
//Jupiter, Pluto and Mars.
```


#### [toUpperCase()](https://nlp-expo.firebaseapp.com/docs#case/toUpperCase)

> *set all the letters as a capital*

```js
 nlp('Dental plan. Lisa needs braces.').match('dental .').toUpperCase().out()
//DENTAL PLAN.
```


#### [toLowerCase()](https://nlp-expo.firebaseapp.com/docs#case/toLowerCase)

> *set all the letters as a not-capital. Even acronyms and first-letters of sentences*

```js
 nlp('Careful! They’re RUFFLED!!').toLowerCase().out()
//careful! they’re ruffled!!
```


#### [toCamelCase()](https://nlp-expo.firebaseapp.com/docs#case/toCamelCase)

> *remove whitespace and titlecase the words*

```js
 nlp('natural language processing').toCamelCase().out()
//NaturalLanguageProcessing
```


### punctuation:

#### [hyphenate()](https://nlp-expo.firebaseapp.com/docs#punctuation/hyphenate)

> *remove whitespace and add a hyphenate between the words*

```js
 nlp('natural language processing').hyphenate().out()
//natural-language-processing
```


#### [dehyphenate()](https://nlp-expo.firebaseapp.com/docs#punctuation/dehyphenate)

> *remove hyphens and add normal whitespace between words*

```js
 nlp('natural-language processing').dehyphenate().out()
//natural language processing
```


### insert:

#### [insertBefore()](https://nlp-expo.firebaseapp.com/docs#insert/insertBefore)

> *append a word (or words) before each match*

```js
 nlp('stupid flanders').match('flanders').insertBefore('sexy').all().out()
//stupid sexy flanders
```


#### [insertAfter()](https://nlp-expo.firebaseapp.com/docs#insert/insertAfter)

> *append a word (or words) after each match*

```js
 nlp('i know so many words').insertAfter('bigly').all().out()
//i know so many words bigly
```


#### [insertAt()](https://nlp-expo.firebaseapp.com/docs#insert/insertAt)

> *insert a word or words at a known index (zero-based)*

```js
 nlp('so you are from Africa?').insertAt(2, 'like,').all().out()
//so you are like, from africa?
```


#### [lump()](https://nlp-expo.firebaseapp.com/docs#insert/lump)

> *merge matches into one term, with shared tags.*

```js
 nlp('Keanu Reeves said whoa').match('#Person').lump().all().out('terms')
//['Keanu Reeves', 'said', 'whoa']
```


### replace:

#### [replaceWith()](https://nlp-expo.firebaseapp.com/docs#replace/replaceWith)

> *turn the current selection into something else. Essentially just delete() -> insertAt().*

```js
 nlp('it was the worst of times').match('worst').replaceWith('blurst').all().out()
//it was the blurst of times
```


#### [replace()](https://nlp-expo.firebaseapp.com/docs#replace/replace)

> *turn a new selection into something else. Essentially just match() -> delete() -> insertAt().*

```js
 nlp('trust me folks, big league.').replace('big league','bigly').all().out()
//trust me folks, bigly.
```


#### [delete()](https://nlp-expo.firebaseapp.com/docs#replace/delete)

> *remove a match from the Text permanently. For a temporary filter, see `.not()`*

```js
 nlp('you don’t win friends with salad').delete('do not').out()
//you win friends with salad
```


### match:

#### [match()](https://nlp-expo.firebaseapp.com/docs#match/match)

> *zoom-in to a subset of the text, using a [regex-like syntax](https:
//github.com/nlp-compromise/compromise/wiki/Match-syntax)*

```js
 nlp('we understand, we are from the land of chocolate.').match('land of #Noun').out()
//land of chocolate
```


#### [not()](https://nlp-expo.firebaseapp.com/docs#match/not)

> *return parts of the text that do not match. Like .match() but opposite.*

```js
 nlp('wait, there’s a new mexico?').places().not('new').out()
//mexico
```


#### [if()](https://nlp-expo.firebaseapp.com/docs#match/if)

> *returns only the sets which contain this match. Like a Array.filter() method, for your results*

```js
 nlp('We’re here, we’re clear, we don’t want anymore bears.').clauses().if('anymore').out()
//we don't want anymore bears
```


#### [ifNo()](https://nlp-expo.firebaseapp.com/docs#match/ifNo)

> *removes any sets that have this match*

```js
 nlp('We’re here, we’re clear, we don’t want anymore bears.').clauses().ifNo('anymore').out()
//We're here, we're clear,
```


### split:

#### [splitOn()](https://nlp-expo.firebaseapp.com/docs#split/splitOn)

> *split matches into [before, match, after]*

```js
 nlp('Monorail...Once again! Monorail... Monorail!').splitOn('monorail').get(0).out()
//Monorail
```


#### [splitBefore()](https://nlp-expo.firebaseapp.com/docs#split/splitBefore)

> *split matches into [before,  match + after]*

```js
 nlp('Monorail...Once again! Monorail... Monorail!').splitBefore('monorail').get(0).out()
//Monorail...Once again!
```


#### [splitAfter()](https://nlp-expo.firebaseapp.com/docs#split/splitAfter)

> *split matches into [before + match,  after]*

```js
 nlp('Monorail...Once again! Monorail... Monorail!').splitAfter('monorail').get(0).out()
//Monorail
```


### tag:

#### [tag()](https://nlp-expo.firebaseapp.com/docs#tag/tag)

> *set a particular interpretation for these terms. Can tag your match as anything. Supported tags do dependency/conflict logic.*

```js
 nlp('Michael Apple ate a delicious apple.').match('#FirstName apple').tag('Person').people().out()
//Michael Apple
```


#### [unTag()](https://nlp-expo.firebaseapp.com/docs#tag/unTag)

> *remove a particular tag for all these terms. Passing in a '*' removes all the current tags.*

```js
 nlp('they made a catch & scored a run').match(['run','catch']).unTag('#Verb').nouns().out('array')
//catch, run
```


#### [canBe()](https://nlp-expo.firebaseapp.com/docs#tag/canBe)

> *return only terms that have no conflicts with this tag*

```js
 nlp('it’s fusilli jerry!').canBe('Person').out()
//fusilli jerry
```

# subset methods


### contractions()

#### [data()](https://nlp-expo.firebaseapp.com/docs#contractions/data)

> *return a handy array of meta-data for this the contractions in this text*

```js
 nlp(' I’d like to request seventeen dollars for a push broom rebristling').contractions().data()
//[{text:'I'd'}]
```


#### [expand()](https://nlp-expo.firebaseapp.com/docs#contractions/expand)

> *turn `didn't` into `did not`, etc*

```js
 nlp('He’s the greatest guy in history').contractions().expand().out('')
//He is
```


#### [contract()](https://nlp-expo.firebaseapp.com/docs#contractions/contract)

> *turn did not into didn't, etc.*

```js
 nlp('He is about to hit a chestnut tree').contractions().contract().out('')
//He's
```


#### [contracted()](https://nlp-expo.firebaseapp.com/docs#contractions/contracted)

> *show only the contractions that are currently contracted -eg. `i'll` but not `i will`*

```js
 nlp('Lisa, I’d like to buy your rock.').contractions().contracted().out('')
//I'd
```


#### [expanded()](https://nlp-expo.firebaseapp.com/docs#contractions/expanded)

> *show only the contractions that are currently not contracted -eg. `he would` but not `he'd`*

```js
 nlp('Lisa, I would like to buy your rock.').contractions().expanded().out('')
//I would
```


### dates()

#### [data()](https://nlp-expo.firebaseapp.com/docs#dates/data)

> *return an array of meta-data about the dates and times in this text*

```js
 nlp('Finally, I just stopped caring. Luckily for me, it was 1980 and no one noticed.').dates().data()
//[{text:'1980'}]
```


#### [toShortForm()](https://nlp-expo.firebaseapp.com/docs#dates/toShortForm)

> *turn 'Thurs' and 'Sept' into `Thursday` and `September`*

```js
 nlp('April, June, and Sept').dates().toShortForm().all().out()
//Apr, Jun, and Sept
```


#### [toLongForm()](https://nlp-expo.firebaseapp.com/docs#dates/toLongForm)

> *turn `Thursday` and `September` into 'Thurs' and 'Sept'*

```js
 nlp('April, June, and Sept').dates().toShortForm().all().out()
//April, June, and September
```


### ngrams()

#### [data()](https://nlp-expo.firebaseapp.com/docs#ngrams/data)

> *return a handy array of meta-data for the n-grams in this text*

```js
 nlp('love love me do.').ngrams().data()
//[{text:'love', count:2, size:1}..]
```


#### [unigrams()](https://nlp-expo.firebaseapp.com/docs#ngrams/unigrams)

> *return only the ngrams of size 1*

```js
 nlp('University of Toronto, in toronto').ngrams().unigrams(0).data()
//[{normal:'toronto', count:2, size:1}]
```


#### [bigrams()](https://nlp-expo.firebaseapp.com/docs#ngrams/bigrams)

> *return only the ngrams of size 2*

```js
 nlp('The University of Ryerson and University of Toronto, in toronto').ngrams().bigrams(0).data()
//[{normal:'university of', count:2, size:2}]
```


#### [trigrams()](https://nlp-expo.firebaseapp.com/docs#ngrams/trigrams)

> *return only the ngrams of size 3*

```js
 nlp('we like Roy! we like Roy!').ngrams().trigrams(0).data()
//[{normal:'we like roy', count:2, size:3}]
```


#### [sort()](https://nlp-expo.firebaseapp.com/docs#ngrams/sort)

> *the default sort for ngrams - count, then size, then character length. (called by default)*

```js
 nlp('i scream, you scream, we all scream for icecream.').ngrams().sort().first().out()
//scream
```


### nouns()

#### [data()](https://nlp-expo.firebaseapp.com/docs#nouns/data)

> *return a handy array of meta-data for the nouns in this text*

```js
 nlp('Lunchlady Doris, have you got any grease?').nouns().data()
//[{text:'Lunchlady Doris'}, {text:'grease'}]
```


#### [isPlural()](https://nlp-expo.firebaseapp.com/docs#nouns/isPlural)

> *return only the plural nouns*

```js
 nlp('All my life I’ve had one dream, to accomplish my many goals.').nouns().isPlural().out()
//goals
```


#### [hasPlural()](https://nlp-expo.firebaseapp.com/docs#nouns/hasPlural)

> *return only the nouns which can be plural (sometimes called 'countable' nouns)*

```js
 nlp('bring joy to the air, water, earth, and sky.').nouns().hasPlural().length()
//0
```


#### [toPlural()](https://nlp-expo.firebaseapp.com/docs#nouns/toPlural)

> *transform singular nouns into their plural (inflected) forms*

```js
 nlp('the purple dinosaur').nouns().toPlural().all().out()
//the purple dinosaurs
```


#### [toSingular()](https://nlp-expo.firebaseapp.com/docs#nouns/toSingular)

> *transform plural nouns into their singular forms*

```js
 nlp('the king’s men').nouns().toSingular().out()
//the king's man
```


### sentences()

#### [data()](https://nlp-expo.firebaseapp.com/docs#sentences/data)

> *return a handy array of meta-data for the sentences in this text*

```js
 nlp('hi everybody! Hi Dr. Nick!').sentences().data().length
//[{normal:'hi everybody'}, {normal:'hi dr nick'}]
```


#### [prepend()](https://nlp-expo.firebaseapp.com/docs#sentences/prepend)

> *add a word (or words) at the beginning of these sentences, and move the sentnece's titlecase appropriately*

```js
 nlp('I know so many words.').sentences().prepend('believe me').out()
//Believe me, I know so many words.
```


#### [append()](https://nlp-expo.firebaseapp.com/docs#sentences/append)

> *add a word (or words) at the end of these sentences, and move the sentnece's punctuation appropriately*

```js
 nlp('I know so many words.').sentences().append('big league').out()
//I know so many words big league.
```


#### [toPastTense()](https://nlp-expo.firebaseapp.com/docs#sentences/toPastTense)

> *transform the sentences so that they are in the past tense*

```js
 nlp('I pay the Homer tax.').sentences().toPastTense().out()
//I paid the Homer tax.
```


#### [toPresentTense()](https://nlp-expo.firebaseapp.com/docs#sentences/toPresentTense)

> *transform the sentences so that they are in the present tense*

```js
 nlp('I paid the Homer tax.').sentences().toPresentTense().out()
//I pay the Homer tax.
```


#### [toFutureTense()](https://nlp-expo.firebaseapp.com/docs#sentences/toFutureTense)

> *transform the sentences so that they are in the future tense*

```js
 nlp('That’s the home-owner tax.').sentences().toFutureTense().out()
//That will be the home-owner tax
```


#### [toNegative()](https://nlp-expo.firebaseapp.com/docs#sentences/toNegative)

> *turn the sentence negative, so that it means the opposite thing*

```js
 nlp('Now make like my pants, and split.').sentences(0).toNegative().out()
//Now do not make like my pants, and split.
```


#### [toPositive()](https://nlp-expo.firebaseapp.com/docs#sentences/toPositive)

> *if the sentence is negatively-stated, make it say the opposite thing*

```js
 nlp('The goggles do nothing!').sentences().toPositive().out()
//The goggles do everything!
```


#### [isPassive()](https://nlp-expo.firebaseapp.com/docs#sentences/isPassive)

> *return only sentences that are passive-tense*

```js
 nlp('you were saved by the bell').sentences().isPassive().out()
//you were saved by the bell
```


#### [toExclamation()](https://nlp-expo.firebaseapp.com/docs#sentences/toExclamation)

> *replace the sentence's end punctuation with an exclamation point*

```js
 nlp('sweet balls of fire?').sentences().toExclamation().out()
//sweet balls of fire!
```


#### [toQuestion()](https://nlp-expo.firebaseapp.com/docs#sentences/toQuestion)

> *turn the sentence into a question*

```js
 nlp('Stupider like a fox.').sentences().toQuestion().out()
//Stupider like a fox?
```


#### [toStatement()](https://nlp-expo.firebaseapp.com/docs#sentences/toStatement)

> *turn the sentence into a statement. Replace it's end punctuation with a period*

```js
 nlp('Go out on a Tuesday? Who am I, Charlie Sheen?').sentences(0).toStatement().out()
//Go out on a Tuesday. Who am I, Charlie Sheen?
```


### people()

#### [data()](https://nlp-expo.firebaseapp.com/docs#people/data)

> *return a handy array of meta-data of people mentioned in the text*

```js
 nlp('The bong-rattling bass of Mel Schacher? The competent drum work of Don Brewer?').people().data()
//[{text:' Mel Schacher'}, {text:'Don Brewer'}]
```


#### [pronoun()](https://nlp-expo.firebaseapp.com/docs#people/pronoun)

> *find the pronoun used to refer to the person, or suggest one based on their inferred gender.*

```js
 nlp('Tony Hawk did a 900').people().pronoun()
//'he'
```


### values()

#### [data()](https://nlp-expo.firebaseapp.com/docs#values/data)

> *return a handy array of meta-data for the numbers and values in this text*

```js
 nlp('I’d like to request seventeen dollars for a push broom rebristling').values().data()
//[{number:17, TextValue:{ Ordinal:'seventeenth'}, NumericValue:{ Ordinal:'17th'}} ]
```


#### [noDates()](https://nlp-expo.firebaseapp.com/docs#values/noDates)

> *remove numbers that are also dates, like in 'June 5th 1999'.*

```js
 nlp('in 2016, I’m going to party like it’s on sale for $19.99.').values().noDates().length
//1
```


#### [toNumber()](https://nlp-expo.firebaseapp.com/docs#values/toNumber)

> *turn a written number like `five thousand five hundred` into it's numerical form, like `5500`*

```js
 nlp('ten things i hate about you').values().toNumber().all().out()
//10 things i hate about you
```


#### [toTextValue()](https://nlp-expo.firebaseapp.com/docs#values/toTextValue)

> *turn a number like `5,500` into it's textual form, like `five thousand five hundred`*

```js
 nlp('10 things i hate about you').values().toTextValue().all().out()
//ten things i hate about you
```


#### [toNiceNumber()](https://nlp-expo.firebaseapp.com/docs#values/toNiceNumber)

> *turn a number into numerical form, but with nice commas, like `5,500`*

```js
 nlp('five hundred sixty two thousand, four hundred and seven').values().toTextValue().all().out()
//'562,407'
```


#### [toCardinal()](https://nlp-expo.firebaseapp.com/docs#values/toCardinal)

> *turn `fifth` into `five`, and `5th` into `5`*

```js
 nlp('twenty-third of december').values().toCardinal().all().out()
//23rd of december
```


#### [toOrdinal()](https://nlp-expo.firebaseapp.com/docs#values/toOrdinal)

> *turn `five` into `fifth` and `5` into `5th`*

```js
 nlp('three strikes').values().toOrdinal().all().nouns().toSingular().all().out()
//third strike
```


#### [numbers()](https://nlp-expo.firebaseapp.com/docs#values/numbers)

> *return the actual javascript integers (or floats)*

```js
 nlp('at the seven eleven').values().numbers()
// [7, 11]
```


### verbs()

#### [data()](https://nlp-expo.firebaseapp.com/docs#verbs/data)

> *return a handy array of meta-data for the verbs and their auxillaries in this text*

```js
 nlp('he will have been walking quickly').verbs().data()
//[{verb:'walking', auxillary:'will have been', adverb:'quickly'}]

```


#### [conjugation()](https://nlp-expo.firebaseapp.com/docs#verbs/conjugation)

> *which form of is the verb in currently? PastTense, PresentTense, Infinitive, etc*

```js
 nlp('My cat’s breath smells like cat food').verbs().conjugation()
//['PresentTense']

```


#### [conjugate()](https://nlp-expo.firebaseapp.com/docs#verbs/conjugate)

> *blast-out all conjugated forms of these verbs*

```js
 nlp('she walked the walk').verbs().conjugate()
//[{Infinitive:'walk', ...}]

```


#### [isSingular()](https://nlp-expo.firebaseapp.com/docs#verbs/isSingular)

> *return only the verbs that are singular, like 'is' but not 'are'*

```js
 nlp('we were discussing Wittgenstein over a game of backgammon').verbs().isSingular().out('array')
//[{text:'were discussing'}]

```


#### [isPlural()](https://nlp-expo.firebaseapp.com/docs#verbs/isPlural)

> *return only the verbs that are plural, like 'are' but not 'is'*

```js
 nlp('We were sitting in Barney’s car').verbs().isPlural().out('array')
//[]

```


#### [isPositive()](https://nlp-expo.firebaseapp.com/docs#verbs/isPositive)

> *return only the verbs that are not negative, like 'would sing' but not 'would not sing'*

```js
 nlp('Dear Miss Hoover, you have Lyme disease.').verbs().isNegative().length()
    //1
    
```


#### [isNegative()](https://nlp-expo.firebaseapp.com/docs#verbs/isNegative)

> *return only the verbs that are negative, like 'would not sing' but not 'would sing'*

```js
 nlp('Dear Miss Hoover, you have Lyme disease.').verbs().isNegative().length()
//0

```


#### [toNegative()](https://nlp-expo.firebaseapp.com/docs#verbs/toNegative)

> *make the verbs mean the opposite thing - `walk`->`did not walk` etc*

```js
 nlp('Dear Miss Hoover, you have Lyme disease.').verbs().toNegative().out()
//do not have

```


#### [toPositive()](https://nlp-expo.firebaseapp.com/docs#verbs/toPositive)

> *if the verb is negative, make it not negative*

```js
 nlp('Dear Miss Hoover, you do not have Lyme disease').verbs().toPositive().out()
//have

```


#### [toPastTense()](https://nlp-expo.firebaseapp.com/docs#verbs/toPastTense)

> *turn the verb into past tense - `walk`->`walked` etc.*

```js
 nlp('It tastes like burning.').verbs().toPastTense().out()
//tasted

```


#### [toPresentTense()](https://nlp-expo.firebaseapp.com/docs#verbs/toPresentTense)

> *turn the verb into present tense - `walked`->`walks` etc.*

```js
 nlp('you ate the sandwich?').verbs().toPresentTense().out()
//you eat the sandwich?

```


#### [toFutureTense()](https://nlp-expo.firebaseapp.com/docs#verbs/toFutureTense)

> *turn the verb into future tense - `walked`->`will walk` etc.*

```js
 nlp('I’m a furniture! ').verbs().toFutureTense().out()
//will be
```


#### [asAdjective()](https://nlp-expo.firebaseapp.com/docs#verbs/asAdjective)

> *conjugate the verb to its adjectival form - `walk`->`walkable`*

```js
 nlp('strain').verbs().asAdjective()
//strenuous
```


### acronyms()

#### [data()](https://nlp-expo.firebaseapp.com/docs#acronyms/data)

> *return an array of meta-data for the acronyms in this text*

```js
 nlp('In the USA, the big CIA. The Bloods and the Crips, and the KKK.').acronyms().data()
//[{text:'USA'...}]
```


### adjectives()

#### [data()](https://nlp-expo.firebaseapp.com/docs#adjectives/data)

> *return an array of meta-data for the adjectives and their adverbs*

```js
 nlp('Guys, we have to assume our guns are useless. Throw them in the lake.').adjectives().data()
//[{text:'useless'}]
```


### adverbs()

#### [data()](https://nlp-expo.firebaseapp.com/docs#adverbs/data)

> *return an array of meta-data for the adverbs in this text*

```js
 nlp('truly, madly, deeply').adverbs().data()
//[{text:'truly'...}]
```


### clauses()

#### [data()](https://nlp-expo.firebaseapp.com/docs#clauses/data)

> *return an array of words split by sentence phrase (clause)*

```js
 nlp('All right, Colossus, you’re free to go, but stay away from Death Mountain').clauses().data()
//[{normal:'all right'}, {normal:'Colossus'}, {normal:'you're free to go'},]
```


### hashTags()

#### [data()](https://nlp-expo.firebaseapp.com/docs#hashTags/data)

> *return an array of parsed hashtags used in the text*

```js
 nlp('oh, but where is the #anykey').hashTags().data()
//[{normal:'anykey'}]
```


### startGrams()

#### [data()](https://nlp-expo.firebaseapp.com/docs#startGrams/data)

> *return an array of subsequences beginning at the start of each sentence or match*

```js
 nlp('Who controls the British crown? Who keeps the metric system down?').startGrams().data()
//[{normal:'who', size:1, count:2}...]
```


### endGrams()

#### [data()](https://nlp-expo.firebaseapp.com/docs#endGrams/data)

> *return an array of subsequences ending at the end of each sentence or match*

```js
 nlp('you think that’s a knife? I’ll show you a knife.').endGrams().data()
//[{normal:'knife', count:2, size:1}...]
```


### organizations()

#### [data()](https://nlp-expo.firebaseapp.com/docs#organizations/data)

> *return an array of named-organizations in this text*

```js
 nlp('Your dreams may vary from those of Globex Corporation, its subsidiaries and shareholders.').organizations().data()
//[{text:'Globex Corporation'}]
```


### phoneNumbers()

#### [data()](https://nlp-expo.firebaseapp.com/docs#phoneNumbers/data)

> *return an array of parsed phonenumbers in this text*

```js
 nlp('Moe Sizlak. That’s right. I’m a surgeon. (800) 555-0000.').phoneNumbers().data()
//[{text:'(800) 555-0000'}]
```


### places()

#### [data()](https://nlp-expo.firebaseapp.com/docs#places/data)

> *return an array of locations mentioned in this text*

```js
 nlp('you could still go to McGill, the Harvard of Canada!').places().data()
//[{normal:'canada'}]
```


### questions()

#### [data()](https://nlp-expo.firebaseapp.com/docs#questions/data)

> *return an array of question sentences in this text*

```js
 nlp('are you saying boo, or boo-urns?').questions().data().length
//1
```


### quotations()

#### [data()](https://nlp-expo.firebaseapp.com/docs#quotations/data)

> *return an array of meta-data with the parsed quoations*

```js
 nlp('the he said "crazy like a fox!".').quotations().data().length
//1
```


### statements()

#### [data()](https://nlp-expo.firebaseapp.com/docs#statements/data)

> *return an array of sentences that are not questions*

```js
 nlp('i was saying boo-urns.').statements().data()
//[{normal:'i was saying boo-urns'}]
```


### terms()

#### [data()](https://nlp-expo.firebaseapp.com/docs#terms/data)

> *split all words into individual results, and return their metadata*

```js
 nlp('we should all be more like little Ruttiger').terms().data()
//[{text:'we'}, {text:'should'}...]
```


### topics()

#### [data()](https://nlp-expo.firebaseapp.com/docs#topics/data)

> *return the people, places, and organizations of this text*

```js
 nlp('Hey everybody, I’m lookin’ for Amanda Hugginkiss').topics().data()
//[{text:'Amanda Hugginkiss'}]
```


### urls()

#### [data()](https://nlp-expo.firebaseapp.com/docs#urls/data)

> *return an array of urls mentioned in this text*

```js
 nlp('👏 http://simpsons.wikia.com').urls().data()
//[{text:'http://simpsons.wikia.com'}]
```




## Noun methods:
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

## Verb methods:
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

## Doin stuff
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

# Augmenting the lexicon
you can pass in your own lexicon, so that things are [interpreted how you want them](https://github.com/nlp-compromise/compromise/wiki/Lexicon)
