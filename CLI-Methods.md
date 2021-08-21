All examples assume **common-fn-js** has been included as: 

```javascript
const COMMON = require("common-fn-js");
```

<a id="vargs"></a>

### VARGS :: [argName:STRING] -> PROMISE({argName:argValue})  
Return promise of variable number of argument from command line.

```javascript
// For "test.js"
COMMON.VARGS(["arg1", "arg2"]).then(vargs=>{
  console.log(`echo: ${vargs.arg1} ${vargs.arg2}`);
}).catch(err=>{
  console.error(err); // Write error to STDERR
})

// $ node test.js hello world
// echo: hello world
```

<a id="log"></a>

### log :: * -> *
Writes value to [STDOUT](https://nodejs.org/api/console.html#console_console_log_data_args) then returns value.

```javascript
Promise.resolve(10)
  .then(COMMON.log)          // Writes "10" to STDOUT
  .then(val => val + 10)
  .then(COMMON.log)          // Writes "20" to STDOUT
  .catch(err => {
    console.error(err);     // Writes error to STDERR
  })
```

<a id="err"></a>

### err :: * -> *
Writes value to [STDERR](https://nodejs.org/api/console.html#console_console_error_data_args) then returns value.
```javascript
Promise.resolve(10)
  .then(COMMON.log)           // Writes "10" to STDOUT
  .then(val => {
    if (val < 100) {
      throw new Error("Value is less than 100");
    }
  })
  .catch(COMMON.err)        // Writes "Value is less than 100" to STDERR
```

<a id="execAsync"></a>

### execAsync :: TODO
Runs shell command, returning promise of result