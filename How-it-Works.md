# Welcome

Here we keep some simple explanations of how the functionality in `nlp_compromise` is implemented, for anyone who is curious about it but don't know the language, or any other reason.

## Part of Speech Tagging

The [brill-based](https://en.wikipedia.org/wiki/Brill_tagger) pos-tagger used in nlp_compromise briefly works as follows:

* **[[Lexicon]] lookup** for known-words and their most-frequent tag, like *'walk'*
* **Suffix/Regex patterns** to identify unknown words, like *'All mimsy were the borogoves'*
* **Sentence-level post-processing** to identify mis-identified terms, like *'walk the walk' (Verb the Noun)*
* **[[Chunking|Tokenization]]** of neighbouring words, where appropriate
* **Eventual fallback to Nouns** of unknown words, like *'lactobacillus'*
it runs a few times, until settled. It's pretty quick.
you can view the high-level source [here](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/sentence/pos/tagger.js#L52).

Some tags in nlp_comp are also classes, with ad-hoc methods to extend `Term`.

For example, when a term `t` becomes recognised as a Verb, it earns the method `t.conjugate()`.

nlp_compromise does not use a standard tagset, and avoids three-letter naming-schemes in its API. It maps pretty-closely to [the Penn Tagset](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html), and you can find an up-to-date version of the tagset [here](https://github.com/nlp-compromise/compromise/blob/master/src/tags/tree.js)