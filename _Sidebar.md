## UC1 StartGame:

The system loads data about the fields of Monopoly, and uses this to build the board. 

The system checks if there is any game data saved from a previous session. If so, the system will give the option to continue the game (>UC3) or start new one (>UC2)

### Rainy day:
There is no game data: > UC2
There is no field data: the system will show a message and terminate

---------------------------------


## UC2 RegisterPlayers
The System displays a message for the user to provide the name of a player or to quit the dialog.  The user types an input, followed by enter. The system check if the input is a Q. If not, system uses the input to create a new Player and adds the Player to the list of players. 
The System continues to ask for player names until the maximum number of players has been added to the list or the user types Q.  The System randomizes the order of the list to determine which player will start.

### Rainy day: 
 - the user quits the dialog before the minimum number of names has been registered: The system will display a message informing the minimum number of names needed, and give the user the option to add another name.

---------------------------------


## UC3 ThrowAndMove:
The system shows the name of the Player whose turn it is, along with an option to either throw the dice or quit the game (> UC6 endGame). If the Player accepts to throw the Dice, the system generates two random numbers each between 1 and 6.  The sum value determines which Field is activated(> UC4 LandAndAct).

### Rainy day: 
 - the user quits the game: UC6 endGame with option 1 is invoked.

---------------------------------

## UC4 LandAndAct:
The System updates the players position to the index number of the Field and displays the option associated with the field.
The user either rejects or accepts the option. The system dynamically processes the user's response and carries out the action associated with the option. 
(ie. Option to buy = action owner registration, money withdrawal)

### Rainy day:
 - There is no option associated with the field (ie. Start field): The system will not show any option. The game contiues with the next player.

---------------------------------

## UC5 endGame  
If the Player quits, the system displays option to 
1) quit and save game - the system saves the game data, and displays the status of the game. The program ends.
2) quit and start new game (> UC2 RegisterPlayers)  


-----------------
-----------------


## UC6 WithdrawMoney
The system checks for sufficient funds on the player's balance, withdraws the amount to the Player's account and displays the new balance.  

### Rainy day:
There is not sufficient funds: a message informs that the Player has lost and is removed from the playerlist. The game continues if there are more than 1 player left on the list. Otherwise the game ends (> endGame option 2)



## UC7 LandOnProperty
The system checks if the Field is owned by another Player. If the Property is not owned and Players account shows sufficient funds an option to buy is displayed.

 - onAccept(option to buy)
If the player accept the option buy, the System withdraws the cost of the field from the Player’s account and adds a deed to the Player's account.
- onReject(option to buy)
The game continues [possibility of auction feauture]

### Rainy day:
 - The Property (Plot) is owned by the Player: the system will check if the player owns the monopoly. If so the System will check if there is sufficient funds on the Player’s account. 
If either of these checks fail, no option will be displayed. If both check succeed, the system will display the option to build.
- onAccept (option to build). The system will withdraw the cost of the building and register it to the deed and update the income value of the field. 
- onReject (option to build). Game continues

The property (Plot and Business) is owned by another Player: The system displays option to pay the rent (field's calculated income value). 
 - onAccept(option to pay)
 The System transfers the value of the field's income from the Player to the owner. (UC6 WithdrawMoney)
 - onReject(option to pay)
 The game ends.

The property is not owned, but there are not sufficient funds to buy: the option to buy will not be displayed. 

---------------------------------


## UC8 LandOnConsequence
If the field invokes a withdrawal (Player must pay) or a deposit (the Player will receive) the system will inform the user and display an option to continue the game. The system will withdraw or deposit the amount. 
Alternatively, if the field invokes a choice, the options are displayed and the Player must choose.

---------------------------------


## UC9 LandOnTax
System asks player to pay a fixed amount. 
- onAccept: (option to pay fixed amount)the system withdraws the amount from the Player's account.
- onReject: the system shows a dialog informing the Player that instead, 10 % of his assets(cash, value of deeds) will be withdrawn from his Account.   (> UC6 WithdrawMoney)



