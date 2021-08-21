All examples assume **common-fn-js** has been included as: 

```javascript
const COMMON = require("common-fn-js");
```

<a id="composeAll"></a>

### composeAll :: [a->a] -> a->a
Transforms a list of unary functions into a single unary function.

```javascript
let mathOps = COMMON.composeAll([
  x => x + 1,
  x => x + 2,
  x => x + 3,
  x => x + 4
])

mathOps(5); // Returns 15;
```

<a id="flatten"></a>

### flatten :: [ [ a ] ] -> [a]
Returns a single array of elements from an array that may contain other arrays.

```javascript
let arr = COMMON.flatten([1,[2,[3,[4, 5],6],7],8]).join();
console.log(arr); // Writes "1,2,3,4,5,6,7,8" to STDOUT
```
<a id="assoc"></a>

### assoc :: propertyName:STRING, propertyValue:* -> OBJECT -> OBJECT
Binds the given property with the given value to the given object.

```javascript
let bindX = COMMON.assoc("X", 1);
bindX({"Y":2}); // Returns {"Y":2, "X":1}
bindX({"Z":3}); // Returns {"Z":3, "X":1}
```

<a id="rassoc"></a>

### rassoc :: OBJECT -> propertyName:STRING, propertyValue:* -> OBJECT
"Reverse" assoc operation; takes the object before binding identifier  to value of given object.

```javascript
let bindTo = COMMON.rassoc({});
bindTo("X",1); // Returns {"X":1}
bindTo("Y",2); // Returns {"X":1, "Y":2}
```

<a id="foldObj"></a>

### foldObj :: OBJECT, (acculmator:\*, key:STRING, value:\*, OBJECT -> acculmator:\*) , acculmator:* -> acculmator:\*
Reduces the given object to the given accumulator using the given function.

```javascript
let result = COMMON.foldObj({"x":1, "y":2, "z":3}, (acc, key, val) => acc+=val, 0);
console.log(result); // Writes 6 to STDOUT
```
