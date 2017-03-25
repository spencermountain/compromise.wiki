nlp_compromise has three levels of text normalisation:
### Text
Ensures sane whitespace:
* `nlp.person('Dr. John H. Smith').text()` -> 'Dr. John H. Smith'
* `nlp.text('He ate the eggs.').text()` -> 'He ate the eggs.'

### Normal
Removes punctuation, capitalisation, hyphens. Still valid & readable:
* `nlp.person('Dr. John H. Smith').normal()` -> 'dr john h smith'
* `nlp.text('He ate the eggs.').normal()` -> 'he ate the eggs'

### Root
Like lemmatisation, it inflects/conjugates/truncates and gorks the sentence into being more robot-understandable:
* `nlp.person('Dr. John H. Smith').root()` -> 'john smith'
* `nlp.text('He ate the eggs.').root()` -> 'he eat the egg'

#### Phrasal Verbs
'beef up' is one verb, and not two terms. (ie. It's not a direction of beefing.) But many false-positives are avoided - *sleep in* is combined, but *sleep out* is not. *Brighten up* is combined, but *brighten down* is not.

