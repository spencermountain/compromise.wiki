compromise can be run where javascript can run.
it will work easily on server and client sides:
### Client-side
```html
<html>
  
<script src="https://unpkg.com/compromise@latest/builds/compromise.min.js"></script>
  <script>
    var t = window.nlp('dinosaur').nouns().toPlural()
    alert(t.out('text'))
  </script>
</html>
```

### Server-side
> `npm install compromise`

```javascript
var nlp = require('compromise');
var t=nlp('dinosaur').nouns().toPlural();
console.log(t.out('text'))
// 'dinosaurs'
```

## Elsewhere!

### google big-query
![in bigQuery](https://pbs.twimg.com/media/Con001NVYAET6yo.png)

### Web-workers
[see demo](https://github.com/nlp-compromise/compromise/tree/v7/demo/webworker)

### React-Native
[see issue](https://github.com/nlp-compromise/compromise/pull/307)

### ClosureScript
see it in action [here](https://github.com/turbopape/milestones)

### Google cloud functions
deploying a javascript library like this as a google cloud function couldn't be easier:
![google cloud](https://cloud.githubusercontent.com/assets/399657/24621519/ba6c5a68-186f-11e7-84dd-02d73d13c508.png) ![google cloud2](https://cloud.githubusercontent.com/assets/399657/24621597/07713e3c-1870-11e7-92c3-0e131a094189.png)
