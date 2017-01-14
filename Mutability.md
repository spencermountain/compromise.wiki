One of the sly parts of `compromise` is that some methods create a new `Result` object, and some mutate the original.

As a habit, anything with the prefix `.to__` will be mutable, but it's not quite that easy.
```js
var r = nlp('he is nice')
r.match('#Adjectives').append('really')
r.out('text')
//'he is really nice'
```

After each subset match, the `Result` class ships a reference to the original object, so that it may make changes to the original.

## .clone()
calling `.clone()` removes all references to the parent object, so that no changes will pass-through:
```js
var r = nlp('he is nice')
var myR = r.clone()
myR.match('#Adjectives').append('really')
myR.out('text')
//'he is really nice'
r.out('text')
//'he is nice'
```