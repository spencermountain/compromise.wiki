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
    patterns: {
      "the $TitleCase (era|epoch)": "TimePeriod",
      "#Noun rex": "Dinosaur",
    },
    rules: {
      '$paleo[a-z]{4}':'Noun',
      '.oraptor$':'Dinosaur'
      'uuu': 'Exaggeration'
    },
    plurals:{
      brontosaurus: 'brontosauri',
      stegosaurus: 'stegosauruses'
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
var nlpPlugin = require('compromise-plugin');
var dinoPlugin= require('./dinoPlugin') // all big!

var str= nlpPlugin.pack(dinoPlugin) //crazy-small now!
fs.writeFile('./myPlugin.json', str)
```

compromise plugins are an extension of the [custom lexicon](https://github.com/nlp-compromise/compromise/wiki/Lexicon) scheme since v5. It is a new spec (as of 2017), and subject to some responsible changes.

for more details, see [the compromise-plugin library](https://github.com/nlp-compromise/compromise-plugin)