##Speed
compromise takes about 200ms on init, to build-up its lexicon from roots. After that, each sentence can be parsed and queried at the few-millisecond-level. This sounds fast, but is still a relevant amount of time. A novel may take 20 seconds at that speed.

it is almost twice-as-fast on node v7, as opposed to node v4.

to try it on your hardware, you may want to run
```bash
$ node scripts/benchmark.js
```

[Here's a plot](https://docs.google.com/spreadsheets/d/1O-U2NqIXH-3XgxZthlpVwndxN4ZkXcm59NUr6vqpQXc/edit#gid=0) of how it handles different sized texts on a macbook. The important note is that it's linear, or O(n) with respect to input.

To improve performance, or move it off the main thread, you may want to [use a web-worker](https://github.com/nlp-compromise/compromise/tree/v7/demo/webworker).

There is **a lot** that can be done in terms of caching and performance. Please [[get involved|contributing]]!