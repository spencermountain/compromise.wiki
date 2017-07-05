A **Date** is a sequence of terms describing a specific or general time.

A `#Date` can also be tagged as a:
```coffee
  Month
  WeekDay
  RelativeDay
  Year
  Duration
  Time
  Holiday
```
you can fetch them like this:

```js
var nlp = require('compromise')
var doc = nlp('April will get married on friday the third of December, 2019')
var dates = doc.dates()
dates.data()
[ { text: ' friday the third of December, 2019',
    date: { 
       month: 11,
       date: 3,
       weekday: 5,
       year: 2019,
       named: null,
       time: null 
    } 
  } 
]
```
## Limitations
compromise is strong about **recognizing and tagging** complex written dates, but falls-short of a full and complex interpretation of the date. 
This is a very-personal, locale-sensitive, and context-sensitive task, and is should probably to be handled personally. Compromise can parse 'easy', or explicit dates, but not the fancier forms.

This is for a few reasons:

#### Assumed values
like "in june", without assuming a particular year, likewise for hour/second/etc information - returning a date object forces choices about which year/second it is, even when you don't have information about it.

#### Date intervals
like "june 5th to 6th", which i originally supported but stepped-back from.

#### Repeating dates
The third thing is repeating dates, like "every tuesday", which needs some kind of result format that respects the wonky calendar-systems, leap-years etc.


Users may want to check out [Chrono](https://github.com/wanasit/chrono), or [Duckling](https://github.com/facebookincubator/duckling) for fancier date interpretation.