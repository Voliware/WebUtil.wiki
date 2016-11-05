# Generic Functions
`Util` is both a class and a set of global functions that provide some simple utility.

### Util.each
`Util.each` is a static function that emulates `jQuery`'s `$.each` function, and follows the same pattern. It will not loop through `jQuery` objects exactly the same as the native `jQuery` `$.each` function, however.

#### Example
```js
var obj = {
   name : 'Bob',
   age : 40
}
Util.each(obj, function(i, e){
    console.log(i); // name
    console.log(e); // 'Bob'
});
```

### Helpers
The following self-explanatory helper functions are attached to the `window` if they are not already defined.

* `isDefined`
* `isNull`
* `isFunction`
* `isString`
* `isNumber`
* `isObject`
* `getType`

### Array 
A few array functions are also attached to the global `Array` object

* `Array.diff` - takes two arrays and returns a new array containing elements that are uncommon for both arrays
* `Array.min` - returns the minimum number found in an array
* `Array.max` - returns the maximum number found in an array

### Object.assign
A shim for ES6 Object.assign, which `Babel` does not seem to transpile down.