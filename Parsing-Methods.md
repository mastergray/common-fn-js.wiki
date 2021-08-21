All examples assume **common-fn-js** has been included as: 

```javascript
const COMMON = require("common-fn-js");
```

<a id="parseArray"></a>

### parseArray :: [a], (b, a, NUMBER, [a] -> b), b -> b
Recursively applies function to every element of an array, returning a result.

```javascript
// Writes element to STDOUT then adds one to the element:
let fn = (result, elem) => result.concat([COMMON.log(elem)+1]);

// Apples function to array:
let result = COMMON.parseArray([1,2,[[3,4],5,[6,7,[8,9,10]],11],12], fn, []).join();

// Writes "2,3,4,5,6,7,8,9,10,11,12,13" to STDOUT:
console.log(result);
```

<a id="parseObj"></a>

### parseObj :: {x:y}, (b, y, x, {x:y}) -> b, b -> b
Recursively applies function to every property of an object, returning a result.

```javascript
// Concatenates key of object and value of key with result:
let fn = (result, val, key) => ({
  "a":result.a += key,
  "b":result.b += val
});

// Apples function to array:
let result = COMMON.parseObj({"x":1, "y":{"p":2, "q":3}, "z":4}, fn, {"a":"", "b":0})

// Writes "{a:xpqz, b:10}" to STDOUT:
console.log(result);
```