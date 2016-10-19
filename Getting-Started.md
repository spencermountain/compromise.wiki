nlp_compromise can run easily on server and client sides.

###Client-side
```html
<html>
  <script src="https://unpkg.com/nlp_compromise@latest/builds/nlp_compromise.min.js"></script>
  <script>
    var nlp = window.nlp
    var t = nlp('dinosaur').toPlural()
    alert(t.text())
  </script>
</html>
```

###Server-side
> `npm install nlp_compromise`

```javascript
var nlp = require('nlp_compromise');
var t=nlp('dinosaur').toPlural();
console.log(t.text())
// 'dinosaurs'
```

###Elsewhere!

in google big-query
![in bigQuery](https://pbs.twimg.com/media/Con001NVYAET6yo.png)