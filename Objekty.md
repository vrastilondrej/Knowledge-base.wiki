Objekty se v JS definují pomocí složených závorek:
```js
var umbrella = { 
  color: "pink",
  isOpen: false,
  open: function() { //funkce
    if (umbrella.isOpen === true) {
      return "The umbrella is already opened!";
    } else {
      umbrella.isOpen = true;
      return "Julia opens the umbrella!";
    }
   }
};
```
***

## Object-literal notation
The syntax you see above is called object-literal notation. There are some important things you need to remember when you're structuring an object literal:

The `"key"` (representing a property or method name) and its "value" are separated from each other by a colon

The `key: value` pairs are separated from each other by commas

The entire object is wrapped inside curly braces { }

**Přístup k hodnotám:**
````js
// two equivalent ways to use the key to return its value
sister["parents"] // returns [ "alice", "andy" ]
sister.parents // also returns ["alice", "andy"]
````
Using `sister["parents"]` is called _bracket notation_ (because of the brackets!) and using `sister.parents` is called _dot notation_ (because of the dot!).
***


## Metody
````js
var sister = {
  paintPicture: function() { return "Sarah paints!"; }
};

sister.paintPicture();

//Returns: "Sarah paints!"
````
***
## Naming Conventions
* CamelCase
* NE čísla na začátku
* NE mezery nebo pomlčky v názvech



