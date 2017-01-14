**Tokenization**, or **Lumping** is the way multiple-word terms can be treated as one thing.

Broadly, **[[Sentences|Sentence-parsing]]** are composed of a list of `Term` objects.

Some subjective judgement has been put into decisions about where and when to lump/split terms.
It is also a careful matter in which order things are lumped, while POS-judgements are being made.

To view the source, these judgements are performed [here](https://github.com/nlp-compromise/compromise/blob/v7/src/terms/tagger/lumper/data/do_two.js)
Treatment of phrasal verbs, like 'beef up', can be viewed [here](https://github.com/nlp-compromise/compromise/blob/5596d9286e5228278dfcd956d5b98cf9adc0912c/src/data/phrasal_verbs.js).

Any multiple-word term added to the lexicon will not be lumped into one term, but tagged similarly.

In brief, these combinations of terms should all resolve to one Term object.
* "President of Mexico"
* "lock up"
* "Aircraft designer"
* "New York"

There is also a [list of common multi-word idioms](https://github.com/nlp-compromise/compromise/blob/master/src/data/multiples.js)