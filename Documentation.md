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
**Arguments**: `i`
```js
"example".get(3); // returns "m"
"example".get(-3); // returns "p"
```

### Remove
>Remove the character at the index `i` or remove the string `i`. Allows negative index values.  
**Arguments**: `i`
```js
"example".remove(-3); // returns "examle"
"example".remove("e"); // returns "xampl"
```

### ReplaceAll
>Replace the string or regex `s` with the string `r`. Replaces all occurencies.  
**Arguments**: `s`, `r`
```js
"example".replaceAll("e", "a"); // returns "axampla"
```