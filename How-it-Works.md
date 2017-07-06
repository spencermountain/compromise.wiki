compromise is a **rule-based** '[brill-inspired](https://en.wikipedia.org/wiki/Brill_tagger)' nlp library, that usually chooses the least-fancy solutions.

There are no neural-nets, complex statistics, linguistic jargon, or obscure lisp-dialects to learn before getting a handle on it.

it was built by [finding common patterns](https://github.com/nlp-compromise/thumb) in random linguistic data we could find on the internet, then listing-out the exceptions, or iterating on bugs.

<div align="center">
  <div>ok i'll admit it,</div>
  <b>
    ... IT'S REGEX ALL THE WAY DOWN ...
  </b>
  <p></p>
</div>


It is written in *es6* javascript, and compiled to *es5* with **Babel**, and squashed into one-file with **browserify**.

k, first- up,
## 1) Internal word data
because file-size is huge a constraint on the web, we ship the lexicon in a very reduced format.
* **First**, we compress all the word-data using [efrt](https://github.com/nlp-compromise/efrt) a trie-based compression library, optimised so that the data can 'pop' very quickly into a usable form.
* **Second**, we ship only the infinitive form of verbs, the singular form of nouns, and the 'normal' form of adjectives - and then conjugate-out [all](./Verbs) [possible](./Nouns) [forms](./Adjectives) of these words, be it conjugations, inflections, and random obscure forms of each term.
Using this strategy, we can get mid-90% of english words into about 35kb. You can see our data in [./src/lexicon](https://github.com/nlp-compromise/compromise/tree/master/src/lexicon), and re-compress it with `npm run pack`.

## 2) [Tokenization](./Tokenization)
when we get our text as input, we split it into sentences, and their terms - even if the input is only one word. 

This is our data-model we use, universally:
```coffee
Text [
  Terms [ # a sentence, or a match
    Term {} # a word, its punctuation, and whitespace
    Term {}
  ]
  Terms [
    Term
    Term
  ]
]
```
The advantage of this is that you can call any generic method, even if you're only looking at a subset of the document - and you can chain your logic endlessly.

Originally we allowed simpler structures, if the user knew what they wanted: `nlp.adjective('cool')`, etc. The problem was, in the real-word, all inputs are messy, and need to be re-interpreted anyways. It became clear that the solution was to *parse and tag everything input* in a generic way:
```js
nlp('cookie').nouns().toPlural()
nlp('the cookie').nouns().toPlural()
nlp('double chocolate cookie').nouns().toPlural()
nlp('mayor of chicago').nouns().toPlural()
```

## 3) Normalization
./Normalization of each term into a computer-likeable, cleaned-up form (non-destructive)

## 4) [Part-of-Speech-Tagging](./Part-of-Speech-Tagging)
then each sentence (or fragment) is tagged with parts-of-speech, or the role it plays in the sentence. This is a rather large process.

the resulting format, named `Text` is then ready to be queried and messed with.
* [Matching](./Match-syntax) - a subset of a Result is just a new Result object.
* [Mutability](./mutability) - after each change, the `Result` class ships a reference to the original object, so that it may make changes to the original, like `.match('#Adjectives').append('really')`. To prevent this behaviour, call `.clone()`

the declared-subsets, like `.people()`, or `.clauses()` are just wrappers around very careful `.match()` expressions.

there we are. off you go!