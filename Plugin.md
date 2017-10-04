using [compromise-plugins](https://github.com/nlp-compromise/compromise-plugin), you can augment and change a lot of the behaviours of nlp-compromise to suit your uses and context.
```js
  let plugin = {
    words: {
      'trex': 'Dinosaur',
      'pangaea': 'Noun',
      'tethys sea': 'Noun'
    },
    tags: {
      Dinosaur: {
        isA: 'Animal'
      },
      Animal: {
        isA: 'Noun'
      }
    },
    rules: {
      '$paleo[a-z]{4}':'Noun',
      'uuu': 'Exaggeration'
    },
    postProcess: function(doc){
      doc.match('#Preposition the . era').slice(2,4).tag('#TimePeriod')
      return doc
    }
  };
nlp.plugin(plugin);
let doc = nlp('i saw a HUUUUGE trex');

doc.match('#Exaggeration').out('normal')// 'huuuuge'
doc.match('#Dinosaur').out('normal')// 'trex'
doc.match('#Animal').out('normal')// 'trex'
```

Not only can compromise behaviours be changed, but importantly, the plugin can be compressed using compromise's internal packing/unpacking tools.
```bash
var compromisePlugin = require('compromise-plugin');
var dinoPlugin= require('./dinoPlugin') // all big!
var str= pack(dinoPlugin) //crazy-small!
fs.writeFile('./myPlugin.json', str)
```

compromise plugins are an extension of the [custom lexicon](https://github.com/nlp-compromise/compromise/wiki/Lexicon) scheme since v5. It is a new spec (as of 2017), and subject to some responsible changes.