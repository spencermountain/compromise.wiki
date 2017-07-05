`compromise` is a rule-based 'brill-inspired' nlp-kit, that usually chooses the non-fancy solutions.
There is no neural-nets or complex statistics.

ok i'll admit it,
<div align="center">
  <b>
    IT'S REGEX ALL THE WAY DOWN
  </b>
</div>

first- up,
* [Lexicon](./Lexicon) because file-size is huge a constraint, we ship the lexicon in a very reduced format, then build it up into all of the conjugations, inflections, and random forms of each term.

then when we get a piece of text, as input:
* [Tokenization](./Tokenization) into sentences, and their terms. It's always an array-of-arrays now.
then,
* [Normalization](./Normalization) of each term into a computer-likeable, cleaned-up form (non-destructive)
* [Part-of-Speech-Tagging](./Part-of-Speech-Tagging) then each sentence (or fragment) is tagged with parts-of-speech, or the role it plays in the sentence. This is a rather large process.

the resulting format, named `Result` is then ready to be queried and messed with.
* [Matching](./Match-syntax) - a subset of a Result is just a new Result object.
* [Mutability](./mutability) - after each change, the `Result` class ships a reference to the original object, so that it may make changes to the original, like `.match('#Adjectives').append('really')`. To prevent this behaviour, call `.clone()`

the declared-subsets, like `.people()`, or `.clauses()` are just wrappers around very careful `.match()` expressions.

there we are. off you go!