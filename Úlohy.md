# Objekty
## Bank Accounts 1 (7-3)
````js
/*
 * Programming Quiz: Bank Accounts 1 (7-3)
 */

var savingsAccount = {
    balance: 1000,
    interestRatePercent: 1,
    deposit: function addMoney(amount) {
        if (amount > 0) {
            savingsAccount.balance += amount;
        }
    },
    withdraw: function removeMoney(amount) {
        var verifyBalance = savingsAccount.balance - amount;
        if (amount > 0 && verifyBalance >= 0) {
            savingsAccount.balance -= amount;
        }
    },
   printAccountSummary: function() {
        return `Welcome!\nYour balance is currently $${savingsAccount.balance} and your interest rate is ${savingsAccount.interestRatePercent}%.`;
    }
};

console.log(savingsAccount.printAccountSummary());


````
## Facebook Friends (7-5)
````js
var facebookProfile = {
    name: "Ondřej Vraštil",
    friends: 1,
    messages: ["Ahoj", "Čau"],
    postMessage: function(message) {
        facebookProfile.messages.push(message);
    },
    deleteMessage: function(index) {
        facebookProfile.messages.splice(index, 1);
    },

    addFriend: function() {
        facebookProfile.friends++;

    },
    removeFriend: function() {
        facebookProfile.friends--;
    },

};
````
## Donuts Revisited (7-6)
```js
var donuts = [
    { type: "Jelly", cost: 1.22 },
    { type: "Chocolate", cost: 2.45 },
    { type: "Cider", cost: 1.59 },
    { type: "Boston Cream", cost: 5.99 }
];
donuts.forEach(function(word, num, all) {
    console.log(`${donuts[num].type} donuts cost $${donuts[num].cost} each`);
});

```
# jQuery
## you.toggleClass()
```js
var featuredArticle;

featuredArticle = $( ".featured" ).toggleClass( "featured" );
```

## Toggling Classes
```js
var article2, article3;
article2 = $( ".featured" );
article3 = article2.next();
article2.toggleClass( "featured" );
article3.toggleClass( "featured" );

```
## Changing Attributes
```js
// Start with this variable!
var navList ;
navList = $("#nav ul li a").first();
navList.attr("href", "#1");


```

## Modifying CSS
```js
var articleItems;

articleItems = $( ".article-item" );
articleItems.css("font-size","20px");

```
## Collecting Values

```js
$('#input').on('change', function() {
    var val = $( "input" );
    var chng = val.next();
    chng.text(val.val());
});
```

##Removing DOM Elements
```js
var articleItems;

articleItems = $( ".article-list li ul" ).remove();
```

## Build a DOM (Family) Tree!
```js
$("<div id='family2'><h1>Family2</h1></div>").insertAfter("#family1");
$( "#family2" ).append( "<div id='bruce'><h2>Bruce</h2></div>" );
$( "#bruce" ).append( "<div id='madison'><h3>Madison</h3></div>" );
$( "#bruce" ).append( "<div id='hunter'><h3>Hunter</h3></div>" );

//alternativní řešení
family1 = $("#family1");
family2 = $("<div id='family2'><h1>Family 2</h1></div>");
bruce = $("<div id='bruce'><h2>Bruce</h2></div>");
madison = $("<div id='madison'><h3>Madison</h3></div>");
hunter = $("<div id='hunter'><h3>Hunter</h3></div>")

family2.insertAfter(family1);
family2.append(bruce);
bruce.append(madison);
bruce.append(hunter);
```

## Iterating with Each
```js
$( "p" ).each(function( index ) {
  $(this).append(($(this).text().length));
});


//alternativní řešení
function numberAdder(){
    var text, number;
    text = $(this).text();
    number = text.length;
    $(this).text(text + " " + number );
}
$('p').each(numberAdder);
```
## $(function)
```js
$(function() {
    articleItems = $(".article-item img");
    articleItems.attr("src", "150.jpg");
})
```

# Events
## jQuery Event Listener
```js
$( "#my-button" ).on( "click", function() {
  $( "#my-button" ).remove();
  $( "body" ).toggleClass("success");
});
```