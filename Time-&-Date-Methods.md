All examples assume **common-fn-js** has been included as: 

```javascript
const COMMON = require("common-fn-js");
```

<a id="timer"></a>

### Timer :: DATE, DATE -> timer
Finds the amount of time that's elapsed between a "start" DATE object and an "end" DATE object

```javascript
let timer = COMMON.Timer()
timer.start(); // Starts timer "now";
setTimeout(function () {
  timer.stop();
  timer.elapse(duration=>{
    console.log(`timer ran for ${duration}ms.`);
  })
}, 1000);

let date1 = new Date("12-1-2010");
let date2 = new Date("12-2-2010");
let diff = Timer(date1, date2).elapse();
console.log(`Time in seconds between dates: ${diff / 1000}`);
```

<a id="timeFormat"></a>

### timeFormat :: {appendZero:NUMBER -> STRING, printDate: DATE -> STRING, printTime:DATE -> STRING}
Collection of "name spaced" methods for standardized time formatting methods.

```javascript
// Appends 0 to a month less than 10:
COMMON.timeFormat.appendZero(8) // "08"

// Returns date formatted as "mm-dd-yy"
COMMON.timeFormat.printDate(new Date("1-1-1999")); // "01-01-99"

// Returns time formatted as "hours:minutes:seconds:milliseconds":
COMMON.timeFormat.printTime(new Date()); // 10:14:25:838
```

<a id="timestamp"></a>

### timestamp :: DATE -> STRING
Prints formatted timestamp as "[mm-dd-yy|hours:minutes:seconds:milliseconds]".

```javascript
COMMON.timestamp();                         // "[08-21-21|10:20:56:657]"
COMMON.timestamp(new Date("1-1-1999"));     // "[01-01-99|00:00:00:0]"
```
