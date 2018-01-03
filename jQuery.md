## Selektory

````js
$("tag" ); //tag
$( ".myClass" ); //class
$( "#myId" ); //ID
````

## Traversing and filtering
<http://api.jquery.com/category/traversing/>
<http://api.jquery.com/category/traversing/filtering/>

## Toggle Class
[link](http://api.jquery.com/toggleclass/)
Přidá nebo vezme konkrétní třídu 
```js
var featuredArticle;

featuredArticle = $( ".featured" ).toggleClass( "featured" );
```
## .css()
Description: Set one or more CSS properties for the set of matched elements.
```js
articleItems = $( ".article-item" );
articleItems.css("font-size","20px");

```

## .html(), .text(), value()
Zobrazí html, text nebo hodnotu elementu


## .remove()
Odstraní vybraný element

## .append(), .prepend(), .insertBefore(), .insertAfter()
###.append()
Vloží element **na začátek** vybraného elementu 
```js
$( "#family2" ).append( "<div id='bruce'><h2>Bruce</h2></div>" );

```
###.prepend(),
Vloží element **na konec** vybraného elementu
###.insertBefore()
Vloží element **před** vybraný element jako jeho sourozence
!! nejdříve co přidávám, pak teprve před co
```js
$("<div id='family2'><h1>Family2</h1></div>").insertAfter("#family1");

```
###.insertAfter()
Vloží element **za** vybraný element jako jeho sourozence
