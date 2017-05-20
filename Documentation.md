# Strings
### Capitalize
>Make the first character of a string uppercase.  
**Arguments:** `none`
```js
"example sentence".capitalize(); // returns "Example sentence"
```

### CapitalizeAll *(Not implemented)*
>Capitalize all words in a string.  
**Arguments**: `none`
```js
"example sentence".capitalizeAll(); // returns "Example Sentence"
```

### Classify
>Make a sting lowercase and replace all spaces.  
**Arguments**: `none`
```js
"Example class".classify(); // returns "example-class"
```

### Get
>Get the character at the index `i`. Allows negative index values.  
**Arguments**: `i: integer`
```js
"example".get(3); // returns "m"
"example".get(-3); // returns "p"
```

### Remove
>Remove the character at the index `i` or remove the string `i`. Allows negative index values.  
**Arguments**: `i: integer/string`
```js
"example".remove(-3); // returns "examle"
"example".remove("e"); // returns "xampl"
```

### ReplaceAll
>Replace the string or regex `s` with the string `r`. Replaces all occurencies.  
**Arguments**: `s: string/regex`, `r: string`
```js
"example".replaceAll("e", "a"); // returns "axampla"
```
---

# Arrays
### Contains
>Check if the array contains the value `s`. Returns `true` or `false`.  
**Arguments:** `s`  
```js
var a = ["test", "array"];
a.contains("test"); // returns true
a.contains("nothing"); // returns false
```

### Each
>Iterate over each value in an array. Sets `this` to the current value and passes `index` and `value` to the function `f`.  
**Arguments:** `f: function`
```js
var a = ["test", "array"];
a.each(function (i, v) {
    console.log(this); // logs the value
    console.log(i); // logs the index
    console.log(v); // logs the value
});
```

### Last
>Returns the last entry or entry with the index `i` counting from the last entry from an array.  
**Arguments:** `i: integer`
```js
var a = ["test", "array", "last"];
a.last(); // returns "last"
a.last(1); // returns "array"
```