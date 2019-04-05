a **Verb** is an action word or phrase that describes an action.

A `#Verb` can also be tagged as:
```coffee
PastTense
PresentTense
FuturePerfect

Infinitive
Gerund
Copula
Modal 

PerfectTense
Pluperfect
Participle

PhrasalVerb
Particle
```
#### Phrasal Verbs
'beef up' is one verb. (ie. It's not a direction of beefing.) But many false-positives are avoided - *sleep in* is treated as a verb, but *sleep out* is not. *Brighten up* is lumped into a verb-phrase, but *brighten down* is not.

## Verb Conjugation
compromise has a rule-based method guess the current form of a verb, and also transform it into *all* other forms of english verb. Yeah.
```javascript
nlp("speak").verbs().conjugate()[0];
// { past: 'spoke',
//   infinitive: 'speak',
//   gerund: 'speaking',
//   actor: 'speaker',
//   present: 'speaks',
//   future: 'will speak',
//   perfect: 'have spoken',
//   pluperfect: 'had spoken',
//   future_perfect: 'will have spoken'
// }

//similarly,
nlp("spoken").verbs().conjugate()[0];
// { past: 'spoke',
//    ...

//and also:
nlp("speaking").verbs().conjugation();
// "gerund"
```

This works by first, [converting it into infinitive form](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/term/verb/conjugate/to_infinitive.js), then [converting from infinitive, to all forms](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/term/verb/conjugate/from_infinitive.js). 

It's able to get [high-80%'s](https://github.com/nlp-compromise/nlp_compromise/tree/master/test/perf_tests/conjugate_test/nodebox) on the [nodeboxLinguistics testset](https://github.com/silentrob/tense/blob/master/lib/verb.txt)

If you find mis-conjugated verb, review [which rule](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/term/verb/conjugate/suffix_rules.js) is misbehaving, or if the verb is a unique, irregular form, add it to the [irregular verb list](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/data/irregular_verbs.js).

#### Fixing Issues:
to fix one-off errors in conjugations, the easiest way is to add to the irregular verbs list. Once the terms are tagged as a `#Verb`, a verbPhrase is pulled-apart into: 
* auxiliaries (like 'will have had'), 
* adverbs (like 'really'), 
* negations (like 'not'), 
* the main verb (like 'walked')

The main verb is first converted into infinitive form - like 'walk'. We then check 'walk' a list of irregulars, and then against a series of rules + patterns to generate its conjugated forms. All conjugation logic is found in [./src/result/subset/verbs](https://github.com/nlp-compromise/compromise/tree/dev/src/result/subset/verbs/methods). It's not too fancy.