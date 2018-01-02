
## forEach()
Funkce, která změní každý prvek v poli

Příklad:
```javascript
var donuts = ["jelly donut", "chocolate donut", "glazed donut"];

donuts.forEach(function(donut) {
  donut += " hole";
  donut = donut.toUpperCase();
  console.log(donut);
});
```

***

**Je možné použít tři parametry:**
```js
words = ["cat", "in", "hat"];
words.forEach(function(word, num, all) {
  console.log("Word " + num + " in " + all.toString() + " is " + word);
});
```
Prints:
```js
Word 0 in cat,in,hat is cat
Word 1 in cat,in,hat is in
Word 2 in cat,in,hat is hat
```
!!! Pro změnu prvku v poli je potřeba použít metodu _názevpole[index]_
***