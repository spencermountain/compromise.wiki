compromise uses it's own part-of-speech tagset, in an effort to be approachable as possible, and reduce linguistic [[jargon]]. It is however, very close to the [penn treebank](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) if you wanna map them over:

```js
const mapping = {
  CC: 'Conjunction',
  CD: 'Cardinal',
  DT: 'Determiner',
  // EX: 'Existential there',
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
  // PDT: 'Predeterminer',
  POS: 'Possessive',
  PRP: 'Pronoun',
  'PRP$': 'Pronoun',
  RB: 'Adverb',
  RBR: 'Comparative',
  RBS: 'Superlative',
  // RP: 'Particle',
  // SYM: 'Symbol',
  // TO: 'to',
  UH: 'Expression',
  VB: 'Verb',
  VBD: 'PastTense',
  VBG: 'Gerund',
  VBN: 'Verb', // past participle
  VBP: 'PresentTense', // non-3rd person singular present
  VBZ: 'PresentTense', // 3rd person singular present
  WDT: 'Determiner',
  WP: 'Pronoun',
  'WP$': 'Possessive',
  WRB: 'Adverb',
}
```