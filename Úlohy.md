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