compromise uses its own part-of-speech tagset, in an effort to be approachable as possible, and reduce linguistic [[jargon]]. It is however, very close to the [penn treebank](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) if you wanna map them over:

```js
const mapping = {
  CC: 'Conjunction',
  CD: 'Cardinal',
  DT: 'Determiner',
  EX: 'Noun', //Existential there
  FW: 'Expression',
  IN: 'Preposition',
  JJ: 'Adjective',
  JJR: 'Comparative',
  JJS: 'Superlative',
  MD: 'Modal',
  NN: 'Noun',
  NNS: 'Plural',
  NNP: 'Singular',
  NNPS: ' Plural',
  POS: 'Possessive',
  PRP: 'Pronoun',
  RB: 'Adverb',
  RBR: 'Comparative',
  RBS: 'Superlative',
  RP: 'PhrasalVerb',
  // PDT: 'Predeterminer',
  // SYM: 'Symbol',
  TO: 'Conjunction',
  UH: 'Expression',
  VB: 'Verb',
  VBD: 'PastTense',
  VBG: 'Gerund',
  VBN: 'Verb', // past participle
  VBP: 'PresentTense', // non-3rd person singular present
  VBZ: 'PresentTense', // 3rd person singular present
  'PRP$': 'Pronoun',
  'WP$': 'Possessive',
  WDT: 'Determiner',
  WP: 'Pronoun',
  WRB: 'Adverb',
}
```

Some tags imply others already – these can be found [here](https://github.com/nlp-compromise/compromise/tree/master/src/tagset/tags). For example, when adding terms to a custom lexicon, if you specify a term as `'Singular'`, you don't also have to specify it as `'Noun'`.