# Grocery Store AI

## Basic Info
View of the inside of a store simulating what happens in a grocery store in a regular basis with 4 main types of agents; cashier, client, cleaner and dependent. 

## Main Areas
* **Door**: Main entrance of the store.
* **Items**: Around the back of the store to look for the items the client wants.
* **Cash Register**: In front of the exit when buying the items.
* **Cleaning Room**: Room only accessable for the cleaner where the mop and bucket is stored.

## Types of Agents
* **Client**: Enters the grocery store, looks and walks around the store till finding the items he wants, proceeds to the cash register to buy his items and leaves the shop. A client could be a thief who after getting the items would run to leave the shop directly.
* **Cleaner**: Starts his shift by going to the cleaning room to grab the bucket and mop, goes around the store cleaning, when finished he returns to the cleaning room to leave the bucket and mop and leaves the store as his shift has ended.
* **Cashier**: Is already located in the cash register to attend clients, when a client comes to pay it should produce a random amount of money for the cash register.
* **Dependent**: Goes to the store when his shift starts, waits and observes clients if they need help, helps the clients when they do, goes home when shift ends.For dependent movements, when a client needs your help to decide wich product will buy, you have to click the dependent, and then click the client. Afterwards the dependent will talk with the client and help him decide, so he goes home happy.

## Win/Loss Condition

* **Win**: The player will win if he/she successfuly completed 3 days without upseting more than 4 clients by leaving them unattending when they ask for help.
* **Loss**: The player will lose if the store review has 0 stars.

## Game Content

* **Progression System**: Player will earn coins when the client buys his chosen product and can improve the store managing its resources.
* **Accesabillity**: All audio and main UI buttons integrated in the game makes it easy to play for new players without any previous knowledge of the game.
* **Verbosity**: All math like the clock or how many coins are added from the client are shown as UI in the screen for the player to understand.
* **Challenge**: The game is balanced for new and experienced players with the win/loss conditions integrated as the player will be affected by his/her decisions during the game and will lose if the store review has 0 stars.
* **Mesurable**: If the player wins the game, he/she will be able to mesure their perfomance by the amount of total coins collected.
* **Visuals and Audio**: In-game UI and Audio is integrated in the game for the best player experience, such as the main parameters like the time, the days passed or the total coins, as appearing/dissappearing UI when actions happen like when the client buys a product.
* **Game Loop**: When the game ends, the player can restart the game and play again without having to exit the application.
* **Entropy**: The game contains randomized achievements like the amount of coins earned when buying making the game easily replayable as it does not get repetitive, making every game different.
* **Duration**: An average game in the case the player completed it and wins takes around 10 minutes. 

## Behaviour Trees

* **Client**: The client will decide to go to the store if open, go to the object he needs and pick it up or waits and asks for help, when picked the client will go to the queue, buy his items, and go home when bought.

![Client BT](https://github.com/manavld/AIProjectPics/blob/master/Client%20BT2.jpg)

* **Cashier**: The cashier will go to work when the store is open, start working when its his turn, attend the clients when client is buying and go home when his turn ended.

![Cashier BT](https://github.com/manavld/AIProjectPics/blob/master/Cashier%20BT.jpg)

* **Cleaner**: The cleaner will walk to work when its his turn to work, grab the mob and start working until his time is done, leaves the mob back and goes back home.

![Cleaner BT](https://github.com/manavld/AIProjectPics/blob/master/Cleaner%20BT.jpg)

* **Dependent**: The dependent will go to work when his shift starts, will observe the clients in case they need help, when client is in need of help the dependent will go there and help the client and when his shift ends he will leave the shop and go home.

![Dependent BT](https://github.com/manavld/AIProjectPics/blob/master/Dependent%20BT.jpg)