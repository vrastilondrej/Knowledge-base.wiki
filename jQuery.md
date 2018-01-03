 - [Selektory](#selektory)
 - [Traversing and filtering](#traversing-and-filtering)
 - [Toggle Class](#toggle-class)
 - [.css()](#css)
 - [.html(), .text(), value()](#html-text-value)
 - [.remove()](#remove)
 - [.append(), .prepend(), .insertBefore(), .insertAfter()](#append-prepend-insertbefore-insertafter)
 - [Funkce](#funkce)
### Selektory

````js
$("tag" ); //tag
$( ".myClass" ); //class
$( "#myId" ); //ID
````
***
### Traversing and filtering
<http://api.jquery.com/category/traversing/>
<http://api.jquery.com/category/traversing/filtering/>
***
###  Toggle Class
[link](http://api.jquery.com/toggleclass/)
Přidá nebo vezme konkrétní třídu 
```js
var featuredArticle;

featuredArticle = $( ".featured" ).toggleClass( "featured" );
```
***
###  `.attr()`
Přečte nebo změní atribut elementu (Get the value of an attribute for the first element in the set of matched elements or set one or more attributes for every matched element.)
```js
// Start with this variable!
var navList ;
navList = $("#nav ul li a").first();
navList.attr("href", "#1");


```
***
###  `.css()`
Description: Set one or more CSS properties for the set of matched elements.
```js
articleItems = $( ".article-item" );
articleItems.css("font-size","20px");

```
***
###  `.html(), .text(), value()`
Zobrazí html, text nebo hodnotu elementu, případně ji změní
***

###  `.remove()`
Odstraní vybraný element
```js
var articleItems;

articleItems = $( ".article-list li ul" ).remove();
```
***
###  `.append(), .prepend(), .insertBefore(), .insertAfter()`
`.append()`
Vloží element **na začátek** vybraného elementu 
```js
$( "#family2" ).append( "<div id='bruce'><h2>Bruce</h2></div>" );
```
`.prepend(),`
Vloží element **na konec** vybraného elementu

`.insertBefore()`
Vloží element **před** vybraný element jako jeho sourozence
!! nejdříve co přidávám, pak teprve před co
```js
$("<div id='family2'><h1>Family2</h1></div>").insertAfter("#family1");
```
`.insertAfter()`
Vloží element **za** vybraný element jako jeho sourozence
***
###  Funkce
```js
function someFunction() {
    // Do interesting things
}
$(someFunction)

//or

$(function(){
    // Do interesting things
})

```
***

## Event Listeners
###  `monitorEvents()`
Lze využít pro monitorování eventů na určitém elementu
```js
monitorEvents(document.body);
```
### Event listener
základní funkce

```js

//$( "Jaký element kontroluji " ).on( "poslouchaný event, function() {  Spuštěná funkce});
$( "#dataTable tbody tr" ).on( "click", function() {
  console.log( $( this ).text() );
});

```
### The Event Object
Objekt se může vybírat i pomocí eventu, např. tento kod změní pouze ten article, na který se klikne:
```js
$( 'article' ).on( 'click', function( evt ) {
    $( evt.target ).css( 'background', 'red' );
});
```
Můžu také zabránit defalutnímu chování (např. přechod na link)
```js
$( '#myAnchor' ).on( 'click', function( evt ) {
    evt.preventDefault();
    console.log( 'You clicked a link!' );
});

```
[odkaz](https://api.jquery.com/category/events/event-object/)

### Event Delegation
Dobrá praxe je nenastavovat event listener na konkrétní objekty - v průběhu se mohou přidat další. Lepší je nastavit na rodiče a "poslouchat" děti
```js
$( '.container' ).on( 'click', 'article', function() { … });
// nebo
// lepší než:
$( '#rooms li' ).on( 'click', function() {
    ...
});
//je:
$( '#rooms' ).on( 'click', 'li', function() {
    ...
});
```

- jQuery
    - [Selektory](#selektory)
    - [Traversing and filtering](#traversing-and-filtering)
    - [Toggle Class](#toggle-class)
    - [`.attr()`](#attr)
    - [`.css()`](#css)
    - [`.html(), .text(), value()`](#html-text-value)
    - [`.remove()`](#remove)
    - [`.append(), .prepend(), .insertBefore(), .insertAfter()`](#append-prepend-insertbefore-insertafter)
     - [Funkce](#funkce)
 - [Event Listeners](#event-listeners)
     - [`monitorEvents()`](#monitorevents)