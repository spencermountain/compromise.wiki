at any time, and with any data, you can run the `.out()` method, which delivers meta-data about your current information, in all sorts of different forms. 

A few different formats have been created, to be helpful:
```js
var doc = nlp("Wayne's World, party-time, excellent!");

doc.out('text'); //pixel-perfect reproduction of original
//"Wayne's World, party-time, excellent!"

doc.out('normal'); //reduced, but human-readable format
//"wayne's world party time excellent!"

doc.out('root'); //machine-directed format
//"wayne world party time excellent"

doc.out('html');
/*
<span>
  <span>
    <span class="nl-MaleName nl-FirstName nl-Person nl-Singular nl-Noun nl-Possessive">Wayne&#39;s</span>
    &nbsp;<span class="nl-Noun nl-Comma nl-ClauseEnd nl-Person nl-Singular nl-LastName">World,</span>
   ...
  </span>
</span>
*/

doc.splitAfter('#Comma').out('array');
//[ 'wayne\'s world', 'party time', 'excellent' ]

doc.match('#Possessive world').out('match'); //avoids trailing/leading whitespace
// "Wayne's World"

doc.out('csv');
//'wayne's,world,party,time,excellent'

doc.out('terms');
/*[
  {
    "text": "Wayne's",
    "normal": "wayne's",
    "tags": [
      "TitleCase",
      "MaleName",
      "FirstName",
      "Possessive",
      ...
    ]
  },
  ...
]*/

doc.out('color'); // - all words, colored by tag

doc.clauses().out('grid');
/*
Wayne's    World,
party      time,
excellent!
*/

doc.out('debug');
// --
// 'Wayne's'                    - TitleCase, MaleName, FirstName, Person, Singular, Noun, Possessive
// 'World,'                     - TitleCase, Uncountable, Noun, Comma, ClauseEnd, Person, Singular, LastName
// 'party'                      - Hyphenated
// 'time,'                      - Hyphenated, Uncountable, Noun, Comma, ClauseEnd
// 'excellent!'                 - Adjective
```

if your prefered output isn't there, you can loop around and grab/shape the data anyway you want, like this:
```js
myArr = doc.list.map(ts => {
  return ts.terms.map(t =>{
    return t.text
  }
})
```