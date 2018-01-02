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