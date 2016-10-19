nlp_compromise was built to sacrifice a couple percentage-points on accuracy, in order to accomplish goals in filesize, ease-of-use, and maintain the playful pragmatism of the javascript demoscene.

While accuracy is not the most important metric, the [performance tests](https://github.com/nlp-compromise/nlp_compromise/tree/master/test/perf) can be run per-build, and a **mid-80's** precision is to be expected in most tasks.

because nlp_compromise makes independent decisions about term & sentence lumping/splitting, evaluating the accuracy of POS-tagging accuracy is [non-trivial](https://github.com/nlp-compromise/nlp_compromise/issues/110) but expects results between **84%-86%** on Penn.

```javascript
//11 seasons of friends
var corpus = require('nlp-corpus').text.friends() 
nlp(corpus).match('#Person').topk() 
// [ { count: 2523, text: 'ross' },
//   { count: 1922, text: 'joey' },
//   { count: 1411, text: 'rachel' },
//   ....
```