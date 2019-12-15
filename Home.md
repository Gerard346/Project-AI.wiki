# Grocery Store AI

## Basic Info
View of the inside of a store simulating what happens in a grocery store in a regular basis with 3 main types of agents; cashier, client and cleaner. 

## Main Areas
* **Door**: Main entrance of the store.
* **Items**: Around the back of the store to look for the items the client wants.
* **Cash Register**: In front of the exit when buying the items.
* **Cleaning Room**: Room only accessable for the cleaner where the mop and bucket is stored.

## Types of Agents
* **Client**: Enters the grocery store, looks and walks around the store till finding the items he wants, proceeds to the cash register to buy his items and leaves the shop. A client could be a thief who after getting the items would run to leave the shop directly.
* **Cleaner**: Starts his shift by going to the cleaning room to grab the bucket and mop, goes around the store cleaning, when finished he returns to the cleaning room to leave the bucket and mop and leaves the store as his shift has ended.
* **Cashier**: Is already located in the cash register to attend clients, when a client comes to pay it should produce a random amount of money for the cash register.
* **Dependent**: Goes to the store when his shift starts, waits and observes clients if they need help, helps the clients when they do, goes home when shift ends.

## Behaviour Trees

* **Client**: The client will decide to go to the store if open, go to the object he needs and pick it up or waits and asks for help, when picked the client will go to the queue, buy his items, and go home when bought.

![Client BT](https://github.com/manavld/AIProjectPics/blob/master/Client%20BT2.jpg)

* **Cashier**: The cashier will go to work when the store is open, start working when its his turn, attend the clients when client is buying and go home when his turn ended.

![Cashier BT](https://github.com/manavld/AIProjectPics/blob/master/Cashier%20BT.jpg)

* **Cleaner**: The cleaner will walk to work when its his turn to work, grab the mob and start working until his time is done, leaves the mob back and goes back home.

![Cleaner BT](https://github.com/manavld/AIProjectPics/blob/master/Cleaner%20BT.jpg)

* **Dependent**: The dependent will go to work when his shift starts, will observe the clients in case they need help, when client is in need of help the dependent will go there and help the client and when his shift ends he will leave the shop and go home.

![Dependent BT](https://github.com/manavld/AIProjectPics/blob/master/Dependent%20BT.jpg)