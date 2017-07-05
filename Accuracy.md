nlp_compromise was built to sacrifice a couple percentage-points on accuracy, in order to accomplish goals in filesize, ease-of-use, and maintain the playful pragmatism of the javascript demoscene.

While accuracy is not the most important metric, the [performance tests](https://github.com/nlp-compromise/nlp_compromise/tree/master/test/stress) can be run per-build, and a **mid-80's** precision is to be expected in most tasks.

because nlp_compromise makes independent decisions about term & sentence lumping/splitting, evaluating the accuracy of POS-tagging accuracy against a corpus is [non-trivial](https://github.com/nlp-compromise/nlp_compromise/issues/110) but expects results between **84%-86%** on Penn.
