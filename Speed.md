in a modern desktop browser, compromise takes about `160ms` on init, to build-up its lexicon from roots. 

After that, each sentence can be parsed and queried at the 15-20 millisecond-level. This sounds fast, but is still a relevant amount of time. A novel may take 20 seconds at that speed.

In the backend, if performance is an issue, note that it is almost twice-as-fast on node v7, as opposed to node v4.

to try an easy speed-test on your hardware, you may want to run
```bash
$ node scripts/benchmark.js
```

[Here's a plot](https://docs.google.com/spreadsheets/d/1O-U2NqIXH-3XgxZthlpVwndxN4ZkXcm59NUr6vqpQXc/edit#gid=0) of how it handles different sized texts on a macbook. The important note is that it's linear, or O(n) with respect to input.

### Webworkers
To improve performance, or move it off the main thread, you may want to [use a web-worker](https://www.html5rocks.com/en/tutorials/workers/basics/). Because you can't pass-in a function to a web-worker, annoyingly, you must load the library each time.

you can see a demo of this [here](https://github.com/nlp-compromise/compromise/tree/v7/demo/webworker).

### Disabling POS-tagging
you can turn-off the most laborious part of compromise, part-of-speech tagging, if you don't need word-categorization, by calling `nlp.tokenize()` instead:
```js
//implicit tokenize+tag
nlp('my dog\'s name is Levi'); 
//18ms

//just tokenize
let r = nlp.tokenize('my dog\'s name is Levi,');
r.match(['spencer', 'levi']).tag('#Person'); //your own tagging
//2ms
```

### Caching!
There is **a lot** that can be done in terms of caching and performance. Please [[get involved|contributing]]!