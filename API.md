#generic methods

###inspect:

####[data()](https://nlp-expo.firebaseapp.com/docs#inspect/data)

> *return a handy array of meta-data for this subset. Default subset is sentences, but it can be anything.*

<code>
nlp('The stage was set for the Alan Parsons Project! Which I believe was some sort of hovercraft.').data()
//[{normal:'the stage was set...'}]
</code>


####[found()](https://nlp-expo.firebaseapp.com/docs#inspect/found)

> *is the match empty or not*

<code>
nlp('oh say can you see?').match('see').found
//true
</code>


####[all()](https://nlp-expo.firebaseapp.com/docs#inspect/all)

> *zooms-out from a subset back to the whole input*

<code>
nlp('this is yelling').verbs().toTitleCase().all().out()
//this IS yelling
</code>


####[debug()](https://nlp-expo.firebaseapp.com/docs#inspect/debug)

> *pretty-print the current selection to the console*

<code>
nlp('wayne’s world, party time, excellent- weeeyooweeeyoo!').debug().out()
</code>


####[out()](https://nlp-expo.firebaseapp.com/docs#inspect/out)

> *render parsed data as an output. supports `text`, `normal`, `array`, `html`, `grid`, `color`, `debug`*

<code>
nlp('you might say there’s a little Uter in all of us').match('#Adjective uter').out('html')
//<span><span class="nl-Adjective">little</span>&nbsp;<span class="nl-Person nl-FirstName">Uter</span></span>
</code>


####[whitespace()](https://nlp-expo.firebaseapp.com/docs#inspect/whitespace)

> *set before or after whitespace on each match*

<code>
nlp('We like Roy! We like Roy!').whitespace.before('   ').out()
//We like Roy!   We like Roy!
</code>


####[normalize()](https://nlp-expo.firebaseapp.com/docs#inspect/normalize)

> *transforms whitespace, case, punctuation, contractions and values, so that they are more standard and workable*

<code>
nlp(' so... you like   DONUTS? have all the donuts in the WORLD!!!').normalize().sentences(0).out()
//So you like donuts?
</code>


###array:

####[clone()](https://nlp-expo.firebaseapp.com/docs#array/clone)

> *copy the object, so changes no longer effect the original (make it ~immutable)*

<code>
nlp('would somebody please think of the children').clone().toUpperCase().parent.out()
//would somebody please think of the children
</code>


####[length()](https://nlp-expo.firebaseapp.com/docs#array/length)

> *how many individual matches in the result*

<code>
nlp('jackie kennedy and aristotle onassis').people().length
//2
</code>


####[slice()](https://nlp-expo.firebaseapp.com/docs#array/slice)

> *grab a subset of the results*

<code>
nlp('Homer, have you been eating that sandwich again?').terms().slice(0, 3).out()
//Homer, have you
</code>


####[sort()](https://nlp-expo.firebaseapp.com/docs#array/sort)

> *set a new ordering for the sentences/results. Accepts `alphabetical`, `chronological`, `length`, `wordcount`, `frequency`*

<code>
nlp('Larry, Curly, and Moe').people().sort('alphabetical').out('array')
//Curly, Larry, Moe
</code>


####[concat()](https://nlp-expo.firebaseapp.com/docs#array/concat)

> *combine two results into one*

<code>
nlp('My name is Otto.').concat(nlp('i love to get blotto')).length()
//2
</code>


####[flatten()](https://nlp-expo.firebaseapp.com/docs#array/flatten)

> *turn a list of results into one result*

<code>
nlp('sex cauldron? I thought they closed that place down.').flatten().length()
//1
</code>


###case:

####[toTitleCase()](https://nlp-expo.firebaseapp.com/docs#case/toTitleCase)

> *set the first letter of each term as a capital*

<code>
nlp('jupiter, pluto and mars').nouns().toTitleCase().all().out()
//Jupiter, Pluto and Mars.
</code>


####[toUpperCase()](https://nlp-expo.firebaseapp.com/docs#case/toUpperCase)

> *set all the letters as a capital*

<code>
nlp('Dental plan. Lisa needs braces.').match('dental .').toUpperCase().out()
//DENTAL PLAN.
</code>


####[toLowerCase()](https://nlp-expo.firebaseapp.com/docs#case/toLowerCase)

> *set all the letters as a not-capital. Even acronyms and first-letters of sentences*

<code>
nlp('Careful! They’re RUFFLED!!').toLowerCase().out()
//careful! they’re ruffled!!
</code>


####[toCamelCase()](https://nlp-expo.firebaseapp.com/docs#case/toCamelCase)

> *remove whitespace and titlecase the words*

<code>
nlp('natural language processing').toCamelCase().out()
//NaturalLanguageProcessing
</code>


###punctuation:

####[hyphenate()](https://nlp-expo.firebaseapp.com/docs#punctuation/hyphenate)

> *remove whitespace and add a hyphenate between the words*

<code>
nlp('natural language processing').hyphenate().out()
//natural-language-processing
</code>


####[dehyphenate()](https://nlp-expo.firebaseapp.com/docs#punctuation/dehyphenate)

> *remove hyphens and add normal whitespace between words*

<code>
nlp('natural-language processing').dehyphenate().out()
//natural language processing
</code>


###insert:

####[insertBefore()](https://nlp-expo.firebaseapp.com/docs#insert/insertBefore)

> *append a word (or words) before each match*

<code>
nlp('stupid flanders').match('flanders').insertBefore('sexy').all().out()
//stupid sexy flanders
</code>


####[insertAfter()](https://nlp-expo.firebaseapp.com/docs#insert/insertAfter)

> *append a word (or words) after each match*

<code>
nlp('i know so many words').insertAfter('bigly').all().out()
//i know so many words bigly
</code>


####[insertAt()](https://nlp-expo.firebaseapp.com/docs#insert/insertAt)

> *insert a word or words at a known index (zero-based)*

<code>
nlp('so you are from Africa?').insertAt(2, 'like,').all().out()
//so you are like, from africa?
</code>


###replace:

####[replaceWith()](https://nlp-expo.firebaseapp.com/docs#replace/replaceWith)

> *turn the current selection into something else. Essentially just delete() -> insertAt().*

<code>
nlp('it was the worst of times').match('worst').replaceWith('blurst').all().out()
//it was the blurst of times
</code>


####[replace()](https://nlp-expo.firebaseapp.com/docs#replace/replace)

> *turn a new selection into something else. Essentially just match() -> delete() -> insertAt().*

<code>
nlp('trust me folks, big league.').replace('big league','bigly').all().out()
//trust me folks, bigly.
</code>


####[delete()](https://nlp-expo.firebaseapp.com/docs#replace/delete)

> *remove a match from the Text permanently. For a temporary filter, see `.not()`*

<code>
nlp('you don’t win friends with salad').delete('do not').out()
//you win friends with salad
</code>


###match:

####[match()](https://nlp-expo.firebaseapp.com/docs#match/match)

> *zoom-in to a subset of the text, using a [regex-like syntax](https:
//github.com/nlp-compromise/compromise/wiki/Match-syntax)*

<code>
nlp('we understand, we are from the land of chocolate.').match('land of #Noun').out()
//land of chocolate
</code>


####[not()](https://nlp-expo.firebaseapp.com/docs#match/not)

> *return parts of the text that do not match. Like .match() but opposite.*

<code>
nlp('wait, there’s a new mexico?').places().not('new').out()
//mexico
</code>


####[if()](https://nlp-expo.firebaseapp.com/docs#match/if)

> *returns only the sets which contain this match. Like a Array.filter() method, for your results*

<code>
nlp('We’re here, we’re clear, we don’t want anymore bears.').clauses().if('anymore').out()
//we don't want anymore bears
</code>


####[ifNo()](https://nlp-expo.firebaseapp.com/docs#match/ifNo)

> *removes any sets that have this match*

<code>
nlp('We’re here, we’re clear, we don’t want anymore bears.').clauses().ifNo('anymore').out()
//We're here, we're clear,
</code>


###split:

####[splitOn()](https://nlp-expo.firebaseapp.com/docs#split/splitOn)

> *split matches into [before, match, after]*

<code>
nlp('Monorail...Once again! Monorail... Monorail!').splitOn('monorail').get(0).out()
//Monorail
</code>


####[splitBefore()](https://nlp-expo.firebaseapp.com/docs#split/splitBefore)

> *split matches into [before,  match + after]*

<code>
nlp('Monorail...Once again! Monorail... Monorail!').splitBefore('monorail').get(0).out()
//Monorail...Once again!
</code>


####[splitAfter()](https://nlp-expo.firebaseapp.com/docs#split/splitAfter)

> *split matches into [before + match,  after]*

<code>
nlp('Monorail...Once again! Monorail... Monorail!').splitAfter('monorail').get(0).out()
//Monorail
</code>


###tag:

####[tag()](https://nlp-expo.firebaseapp.com/docs#tag/tag)

> *set a particular interpretation for these terms. Can tag your match as anything. Supported tags do dependency/conflict logic.*

<code>
nlp('Michael Apple ate a delicious apple.').match('#FirstName apple').tag('Person').people().out()
//Michael Apple
</code>


####[unTag()](https://nlp-expo.firebaseapp.com/docs#tag/unTag)

> *remove a particular tag for all these terms.*

<code>
nlp('they made a catch & scored a run').match(['run','catch']).unTag('#Verb').nouns().out('array')
//catch, run
</code>


####[canBe()](https://nlp-expo.firebaseapp.com/docs#tag/canBe)

> *return only terms that have no conflicts with this tag*

<code>
nlp('it’s fusilli jerry!').canBe('Person').out()
//fusilli jerry
</code>

#subset methods


###contractions()

####[data()](https://nlp-expo.firebaseapp.com/docs#contractions/data)

> *return a handy array of meta-data for this the contractions in this text*
<code>
nlp(' I’d like to request seventeen dollars for a push broom rebristling').contractions().data()
//[{text:'I'd'}]
</code>


####[expand()](https://nlp-expo.firebaseapp.com/docs#contractions/expand)

> *turn `didn't` into `did not`, etc*
<code>
nlp('He’s the greatest guy in history').contractions().expand().out('')
//He is
</code>


####[contract()](https://nlp-expo.firebaseapp.com/docs#contractions/contract)

> *turn did not into didn't, etc.*
<code>
nlp('He is about to hit a chestnut tree').contractions().contract().out('')
//He's
</code>


####[contracted()](https://nlp-expo.firebaseapp.com/docs#contractions/contracted)

> *show only the contractions that are currently contracted -eg. `i'll` but not `i will`*
<code>
nlp('Lisa, I’d like to buy your rock.').contractions().contracted().out('')
//I'd
</code>


####[expanded()](https://nlp-expo.firebaseapp.com/docs#contractions/expanded)

> *show only the contractions that are currently not contracted -eg. `he would` but not `he'd`*
<code>
nlp('Lisa, I would like to buy your rock.').contractions().expanded().out('')
//I would
</code>


###dates()

####[data()](https://nlp-expo.firebaseapp.com/docs#dates/data)

> *return an array of meta-data about the dates and times in this text*
<code>
nlp('Finally, I just stopped caring. Luckily for me, it was 1980 and no one noticed.').dates().data()
//[{text:'1980'}]
</code>


####[toShortForm()](https://nlp-expo.firebaseapp.com/docs#dates/toShortForm)

> *turn 'Thurs' and 'Sept' into `Thursday` and `September`*
<code>
nlp('April, June, and Sept').dates().toShortForm().all().out()
//Apr, Jun, and Sept
</code>


####[toLongForm()](https://nlp-expo.firebaseapp.com/docs#dates/toLongForm)

> *turn `Thursday` and `September` into 'Thurs' and 'Sept'*
<code>
nlp('April, June, and Sept').dates().toShortForm().all().out()
//April, June, and September
</code>


###ngrams()

####[data()](https://nlp-expo.firebaseapp.com/docs#ngrams/data)

> *return a handy array of meta-data for the n-grams in this text*
<code>
nlp('love love me do.').ngrams().data()
//[{text:'love', count:2, size:1}..]
</code>


####[unigrams()](https://nlp-expo.firebaseapp.com/docs#ngrams/unigrams)

> *return only the ngrams of size 1*
<code>
nlp('University of Toronto, in toronto').ngrams().unigrams(0).data()
//[{normal:'toronto', count:2, size:1}]
</code>


####[bigrams()](https://nlp-expo.firebaseapp.com/docs#ngrams/bigrams)

> *return only the ngrams of size 2*
<code>
nlp('The University of Ryerson and University of Toronto, in toronto').ngrams().bigrams(0).data()
//[{normal:'university of', count:2, size:2}]
</code>


####[trigrams()](https://nlp-expo.firebaseapp.com/docs#ngrams/trigrams)

> *return only the ngrams of size 3*
<code>
nlp('we like Roy! we like Roy!').ngrams().trigrams(0).data()
//[{normal:'we like roy', count:2, size:3}]
</code>


####[sort()](https://nlp-expo.firebaseapp.com/docs#ngrams/sort)

> *the default sort for ngrams - count, then size, then character length. (called by default)*
<code>
nlp('i scream, you scream, we all scream for icecream.').ngrams().sort().first().out()
//scream
</code>


###nouns()

####[data()](https://nlp-expo.firebaseapp.com/docs#nouns/data)

> *return a handy array of meta-data for the nouns in this text*
<code>
nlp('Lunchlady Doris, have you got any grease?').nouns().data()
//[{text:'Lunchlady Doris'}, {text:'grease'}]
</code>


####[isPlural()](https://nlp-expo.firebaseapp.com/docs#nouns/isPlural)

> *return only the plural nouns*
<code>
nlp('All my life I’ve had one dream, to accomplish my many goals.').nouns().isPlural().out()
//goals
</code>


####[hasPlural()](https://nlp-expo.firebaseapp.com/docs#nouns/hasPlural)

> *return only the nouns which can be plural (sometimes called 'countable' nouns)*
<code>
nlp('bring joy to the air, water, earth, and sky.').nouns().hasPlural().length()
//0
</code>


####[toPlural()](https://nlp-expo.firebaseapp.com/docs#nouns/toPlural)

> *transform singular nouns into their plural (inflected) forms*
<code>
nlp('the purple dinosaur').nouns().toPlural().all().out()
//the purple dinosaurs
</code>


####[toSingular()](https://nlp-expo.firebaseapp.com/docs#nouns/toSingular)

> *transform plural nouns into their singular forms*
<code>
nlp('the king’s men').nouns().toSingular().out()
//the king's man
</code>


###sentences()

####[data()](https://nlp-expo.firebaseapp.com/docs#sentences/data)

> *return a handy array of meta-data for the sentences in this text*
<code>
nlp('hi everybody! Hi Dr. Nick!').sentences().data().length
//[{normal:'hi everybody'}, {normal:'hi dr nick'}]
</code>


####[prepend()](https://nlp-expo.firebaseapp.com/docs#sentences/prepend)

> *add a word (or words) at the beginning of these sentences, and move the sentnece's titlecase appropriately*
<code>
nlp('I know so many words.').sentences().prepend('believe me').out()
//Believe me, I know so many words.
</code>


####[append()](https://nlp-expo.firebaseapp.com/docs#sentences/append)

> *add a word (or words) at the end of these sentences, and move the sentnece's punctuation appropriately*
<code>
nlp('I know so many words.').sentences().append('big league').out()
//I know so many words big league.
</code>


####[toPastTense()](https://nlp-expo.firebaseapp.com/docs#sentences/toPastTense)

> *transform the sentences so that they are in the past tense*
<code>
nlp('I pay the Homer tax.').sentences().toPastTense().out()
//I paid the Homer tax.
</code>


####[toPresentTense()](https://nlp-expo.firebaseapp.com/docs#sentences/toPresentTense)

> *transform the sentences so that they are in the present tense*
<code>
nlp('I paid the Homer tax.').sentences().toPresentTense().out()
//I pay the Homer tax.
</code>


####[toFutureTense()](https://nlp-expo.firebaseapp.com/docs#sentences/toFutureTense)

> *transform the sentences so that they are in the future tense*
<code>
nlp('That’s the home-owner tax.').sentences().toFutureTense().out()
//That will be the home-owner tax
</code>


####[toNegative()](https://nlp-expo.firebaseapp.com/docs#sentences/toNegative)

> *turn the sentence negative, so that it means the opposite thing*
<code>
nlp('Now make like my pants, and split.').sentences(0).toNegative().out()
//Now do not make like my pants, and split.
</code>


####[toPositive()](https://nlp-expo.firebaseapp.com/docs#sentences/toPositive)

> *if the sentence is negatively-stated, make it say the opposite thing*
<code>
nlp('The goggles do nothing!').sentences().toPositive().out()
//The goggles do everything!
</code>


####[isPassive()](https://nlp-expo.firebaseapp.com/docs#sentences/isPassive)

> *return only sentences that are passive-tense*
<code>
nlp('you were saved by the bell').sentences().isPassive().out()
//you were saved by the bell
</code>


####[toExclamation()](https://nlp-expo.firebaseapp.com/docs#sentences/toExclamation)

> *replace the sentence's end punctuation with an exclamation point*
<code>
nlp('sweet balls of fire?').sentences().toExclamation().out()
//sweet balls of fire!
</code>


####[toQuestion()](https://nlp-expo.firebaseapp.com/docs#sentences/toQuestion)

> *turn the sentence into a question*
<code>
nlp('Stupider like a fox.').sentences().toQuestion().out()
//Stupider like a fox?
</code>


####[toStatement()](https://nlp-expo.firebaseapp.com/docs#sentences/toStatement)

> *turn the sentence into a statement. Replace it's end punctuation with a period*
<code>
nlp('Go out on a Tuesday? Who am I, Charlie Sheen?').sentences(0).toStatement().out()
//Go out on a Tuesday. Who am I, Charlie Sheen?
</code>


###people()

####[data()](https://nlp-expo.firebaseapp.com/docs#people/data)

> *return a handy array of meta-data of people mentioned in the text*
<code>
nlp('The bong-rattling bass of Mel Schacher? The competent drum work of Don Brewer?').people().data()
//[{text:' Mel Schacher'}, {text:'Don Brewer'}]
</code>


####[pronoun()](https://nlp-expo.firebaseapp.com/docs#people/pronoun)

> *find the pronoun used to refer to the person, or suggest one based on their inferred gender.*
<code>
nlp('Tony Hawk did a 900').people().pronoun()
//'he'
</code>


###values()

####[data()](https://nlp-expo.firebaseapp.com/docs#values/data)

> *return a handy array of meta-data for the numbers and values in this text*
<code>
nlp('I’d like to request seventeen dollars for a push broom rebristling').values().data()
//[{number:17, TextValue:{ Ordinal:'seventeenth'}, NumericValue:{ Ordinal:'17th'}} ]
</code>


####[noDates()](https://nlp-expo.firebaseapp.com/docs#values/noDates)

> *remove numbers that are also dates, like in 'June 5th 1999'.*
<code>
nlp('in 2016, I’m going to party like it’s on sale for $19.99.').values().noDates().length
//1
</code>


####[toNumber()](https://nlp-expo.firebaseapp.com/docs#values/toNumber)

> *turn a written number like `five thousand five hundred` into it's numerical form, like `5500`*
<code>
nlp('ten things i hate about you').values().toNumber().all().out()
//10 things i hate about you
</code>


####[toTextValue()](https://nlp-expo.firebaseapp.com/docs#values/toTextValue)

> *turn a number like `5,500` into it's textual form, like `five thousand five hundred`*
<code>
nlp('10 things i hate about you').values().toTextValue().all().out()
//ten things i hate about you
</code>


####[toNiceNumber()](https://nlp-expo.firebaseapp.com/docs#values/toNiceNumber)

> *turn a number into numerical form, but with nice commas, like `5,500`*
<code>
nlp('five hundred sixty two thousand, four hundred and seven').values().toTextValue().all().out()
//'562,407'
</code>


####[toCardinal()](https://nlp-expo.firebaseapp.com/docs#values/toCardinal)

> *turn `fifth` into `five`, and `5th` into `5`*
<code>
nlp('twenty-third of december').values().toCardinal().all().out()
//23rd of december
</code>


####[toOrdinal()](https://nlp-expo.firebaseapp.com/docs#values/toOrdinal)

> *turn `five` into `fifth` and `5` into `5th`*
<code>
nlp('three strikes').values().toOrdinal().all().nouns().toSingular().all().out()
//third strike
</code>


####[numbers()](https://nlp-expo.firebaseapp.com/docs#values/numbers)

> *return the actual javascript integers (or floats)*
<code>
nlp('at the seven eleven').values().numbers()
// [7, 11]
</code>


###verbs()

####[data()](https://nlp-expo.firebaseapp.com/docs#verbs/data)

> *return a handy array of meta-data for the verbs and their auxillaries in this text*
<code>
nlp('he will have been walking quickly').verbs().data()
//[{verb:'walking', auxillary:'will have been', adverb:'quickly'}]

</code>


####[conjugation()](https://nlp-expo.firebaseapp.com/docs#verbs/conjugation)

> *which form of is the verb in currently? PastTense, PresentTense, Infinitive, etc*
<code>
nlp('My cat’s breath smells like cat food').verbs().conjugation()
//['PresentTense']

</code>


####[conjugate()](https://nlp-expo.firebaseapp.com/docs#verbs/conjugate)

> *blast-out all conjugated forms of these verbs*
<code>
nlp('she walked the walk').verbs().conjugate()
//[{Infinitive:'walk', ...}]

</code>


####[isSingular()](https://nlp-expo.firebaseapp.com/docs#verbs/isSingular)

> *return only the verbs that are singular, like 'is' but not 'are'*
<code>
nlp('we were discussing Wittgenstein over a game of backgammon').verbs().isSingular().out('array')
//[{text:'were discussing'}]

</code>


####[isPlural()](https://nlp-expo.firebaseapp.com/docs#verbs/isPlural)

> *return only the verbs that are plural, like 'are' but not 'is'*
<code>
nlp('We were sitting in Barney’s car').verbs().isPlural().out('array')
//[]

</code>


####[isPositive()](https://nlp-expo.firebaseapp.com/docs#verbs/isPositive)

> *return only the verbs that are not negative, like 'would sing' but not 'would not sing'*
<code>
nlp('Dear Miss Hoover, you have Lyme disease.').verbs().isNegative().length()
    //1
    
</code>


####[isNegative()](https://nlp-expo.firebaseapp.com/docs#verbs/isNegative)

> *return only the verbs that are negative, like 'would not sing' but not 'would sing'*
<code>
nlp('Dear Miss Hoover, you have Lyme disease.').verbs().isNegative().length()
//0

</code>


####[toNegative()](https://nlp-expo.firebaseapp.com/docs#verbs/toNegative)

> *make the verbs mean the opposite thing - `walk`->`did not walk` etc*
<code>
nlp('Dear Miss Hoover, you have Lyme disease.').verbs().toNegative().out()
//do not have

</code>


####[toPositive()](https://nlp-expo.firebaseapp.com/docs#verbs/toPositive)

> *if the verb is negative, make it not negative*
<code>
nlp('Dear Miss Hoover, you do not have Lyme disease').verbs().toPositive().out()
//have

</code>


####[toPastTense()](https://nlp-expo.firebaseapp.com/docs#verbs/toPastTense)

> *turn the verb into past tense - `walk`->`walked` etc.*
<code>
nlp('It tastes like burning.').verbs().toPastTense().out()
//tasted

</code>


####[toPresentTense()](https://nlp-expo.firebaseapp.com/docs#verbs/toPresentTense)

> *turn the verb into present tense - `walked`->`walks` etc.*
<code>
nlp('you ate the sandwich?').verbs().toPresentTense().out()
//you eat the sandwich?

</code>


####[toFutureTense()](https://nlp-expo.firebaseapp.com/docs#verbs/toFutureTense)

> *turn the verb into future tense - `walked`->`will walk` etc.*
<code>
nlp('I’m a furniture! ').verbs().toFutureTense().out()
//will be
</code>


####[asAdjective()](https://nlp-expo.firebaseapp.com/docs#verbs/asAdjective)

> *conjugate the verb to its adjectival form - `walk`->`walkable`*
<code>
nlp('strain').verbs().asAdjective()
//strenuous
</code>


###acronyms()

####[data()](https://nlp-expo.firebaseapp.com/docs#acronyms/data)

> *return an array of meta-data for the acronyms in this text*
<code>
nlp('In the USA, the big CIA. The Bloods and the Crips, and the KKK.').acronyms().data()
//[{text:'USA'...}]
</code>


###adjectives()

####[data()](https://nlp-expo.firebaseapp.com/docs#adjectives/data)

> *return an array of meta-data for the adjectives and their adverbs*
<code>
nlp('Guys, we have to assume our guns are useless. Throw them in the lake.').adjectives().data()
//[{text:'useless'}]
</code>


###adverbs()

####[data()](https://nlp-expo.firebaseapp.com/docs#adverbs/data)

> *return an array of meta-data for the adverbs in this text*
<code>
nlp('truly, madly, deeply').adverbs().data()
//[{text:'truly'...}]
</code>


###clauses()

####[data()](https://nlp-expo.firebaseapp.com/docs#clauses/data)

> *return an array of words split by sentence phrase (clause)*
<code>
nlp('All right, Colossus, you’re free to go, but stay away from Death Mountain').clauses().data()
//[{normal:'all right'}, {normal:'Colossus'}, {normal:'you're free to go'},]
</code>


###hashTags()

####[data()](https://nlp-expo.firebaseapp.com/docs#hashTags/data)

> *return an array of parsed hashtags used in the text*
<code>
nlp('oh, but where is the #anykey').hashTags().data()
//[{normal:'anykey'}]
</code>


###startGrams()

####[data()](https://nlp-expo.firebaseapp.com/docs#startGrams/data)

> *return an array of subsequences beginning at the start of each sentence or match*
<code>
nlp('Who controls the British crown? Who keeps the metric system down?').startGrams().data()
//[{normal:'who', size:1, count:2}...]
</code>


###endGrams()

####[data()](https://nlp-expo.firebaseapp.com/docs#endGrams/data)

> *return an array of subsequences ending at the end of each sentence or match*
<code>
nlp('you think that’s a knife? I’ll show you a knife.').endGrams().data()
//[{normal:'knife', count:2, size:1}...]
</code>


###organizations()

####[data()](https://nlp-expo.firebaseapp.com/docs#organizations/data)

> *return an array of named-organizations in this text*
<code>
nlp('Your dreams may vary from those of Globex Corporation, its subsidiaries and shareholders.').organizations().data()
//[{text:'Globex Corporation'}]
</code>


###phoneNumbers()

####[data()](https://nlp-expo.firebaseapp.com/docs#phoneNumbers/data)

> *return an array of parsed phonenumbers in this text*
<code>
nlp('Moe Sizlak. That’s right. I’m a surgeon. (800) 555-0000.').phoneNumbers().data()
//[{text:'(800) 555-0000'}]
</code>


###places()

####[data()](https://nlp-expo.firebaseapp.com/docs#places/data)

> *return an array of locations mentioned in this text*
<code>
nlp('you could still go to McGill, the Harvard of Canada!').places().data()
//[{normal:'canada'}]
</code>


###questions()

####[data()](https://nlp-expo.firebaseapp.com/docs#questions/data)

> *return an array of question sentences in this text*
<code>
nlp('are you saying boo, or boo-urns?').questions().data().length
//1
</code>


###quotations()

####[data()](https://nlp-expo.firebaseapp.com/docs#quotations/data)

> *return an array of meta-data with the parsed quoations*
<code>
nlp('the he said "crazy like a fox!".').quotations().data().length
//1
</code>


###statements()

####[data()](https://nlp-expo.firebaseapp.com/docs#statements/data)

> *return an array of sentences that are not questions*
<code>
nlp('i was saying boo-urns.').statements().data()
//[{normal:'i was saying boo-urns'}]
</code>


###terms()

####[data()](https://nlp-expo.firebaseapp.com/docs#terms/data)

> *split all words into individual results, and return their metadata*
<code>
nlp('we should all be more like little Ruttiger').terms().data()
//[{text:'we'}, {text:'should'}...]
</code>


###topics()

####[data()](https://nlp-expo.firebaseapp.com/docs#topics/data)

> *return the people, places, and organizations of this text*
<code>
nlp('Hey everybody, I’m lookin’ for Amanda Hugginkiss').topics().data()
//[{text:'Amanda Hugginkiss'}]
</code>


###urls()

####[data()](https://nlp-expo.firebaseapp.com/docs#urls/data)

> *return an array of urls mentioned in this text*
<code>
nlp('👏 http://simpsons.wikia.com').urls().data()
//[{text:'http://simpsons.wikia.com'}]
</code>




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
