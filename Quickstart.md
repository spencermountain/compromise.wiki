**compromise** is built in javascript, and compiled down to a small file, for easy usage basically anywhere.
If you're running compromise in a cool place, please add it to the list!

## Client-side
```html
<html>
  <script src="https://unpkg.com/compromise@latest/builds/compromise.min.js"></script>
  <script>
    var t = window.nlp('dinosaur').nouns().toPlural()
    alert(t.out('text'))
  </script>
</html>
```

## Server-side
> `npm install compromise`

```javascript
var nlp = require('compromise');
var t=nlp('dinosaur').nouns().toPlural();
console.log(t.out('text'))
// 'dinosaurs'
```

***

#### Web-workers:
Because it's all string-manipulation, compromise is a synchronous (blocking) process.
However, it can process text asynchronously, depending on how the browser handles webworkers.
```js
//loads and runs compromise inside the worker-instance
self.addEventListener('message', function(e) {
  importScripts('https://unpkg.com/compromise@latest/builds/compromise.min.js');
  var r = self.nlp(e.data);
  var s = r.sentences().toUpperCase();
  self.postMessage(s.out('terms'));
}, false);
```
[see demo](https://github.com/nlp-compromise/compromise/tree/master/demo/webworker)
Because there is a ~200ms initialization of the library each time, it may make sense to spawn a handful of them, depending on your uses.

#### React-Native:
compromise exports itself on `self`, under conditions that support use in native-mobile environments.
[see issue](https://github.com/nlp-compromise/compromise/pull/307).
Compromise is also used via [WebViewJavascriptBridge](https://github.com/marcuswestin/WebViewJavascriptBridge) in iOS.

#### ClosureScript:
Native javascript libraries can be pulled into `.cjs` files, see it in action [here](https://github.com/turbopape/milestones)

#### TypeScript/Angular:
compromise offers basic support for [external typings](https://github.com/nlp-compromise/compromise/blob/master/compromise.d.ts) but could use [some help](https://github.com/nlp-compromise/compromise/issues/162).

#### Lambda/Google cloud functions:
deploying a javascript library like this as a google cloud function couldn't be easier:
![google cloud](https://cloud.githubusercontent.com/assets/399657/24621519/ba6c5a68-186f-11e7-84dd-02d73d13c508.png) ![google cloud2](https://cloud.githubusercontent.com/assets/399657/24621597/07713e3c-1870-11e7-92c3-0e131a094189.png)

#### google BigQuery:
![in bigQuery](https://pbs.twimg.com/media/Con001NVYAET6yo.png)

Updated version, with Standard SQL in BigQuery now:
```sql
CREATE TEMP FUNCTION myFunc(text STRING)
  RETURNS ARRAY<STRING>
  LANGUAGE js AS
"""
  try {
    //text = unescape(text.replace(/<(?:.)*?>/gm, ' ').replace('&#x27;', "'").replace('&quot;', '"'));

    var arr = nlp(text).people().data();
    arr = arr.filter(function(w) {return w.firstName && w.lastName})
    if(0==arr.length) {return;}
    return Array.from(new Set(arr.map(function(w) {return w.normal})));
    
  } catch (e) { return e.message }
"""

OPTIONS (
  library="gs://fh-bigquery/compromise.11.2.1.min.js"
);

SELECT COUNT(*) c, name, ANY_VALUE(body)
FROM (

  SELECT myFunc(body) names, body
  FROM `fh-bigquery.reddit_comments.2017_05`  
  WHERE LENGTH(body)>50
  AND subreddit='politics'
  AND score>40
), UNNEST(names) name
GROUP BY name
ORDER BY c DESC
```