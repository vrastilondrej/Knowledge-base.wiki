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
## Quiz: Facebook Friends (7-5)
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



