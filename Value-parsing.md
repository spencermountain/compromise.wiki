**compromise** can convert numbers like `seven hundred and twelve` to `712` and back.
It can also convert cardinals like `seven` and ordinals like `seventh`, and back.

compromise first checks to see if consecutive values are valid, like 'seven hundred eleven' and not `seven eleven`. It then attempts to interpret the value, using a custom parsing strategy.
all number-parsing logic is found in [./src/text/subset/values](https://github.com/nlp-compromise/compromise/tree/dev/src/text/subset/values). Terms tagged as a `#Value` will be passed into there to be picked-at and understood.

```js
var nlp = require('compromise')
doc = nlp('seven hundred and fifty two')
doc.values().toNumber().toOrdinal().out('text')
// '752nd'

doc = nlp('she came in 8th place')
doc.values().toText().toCardinal().out('text')
// 'eight'
```