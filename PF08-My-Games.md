## Mockup

![mygames](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/My%20Games.png?raw=true)

## User Story and Acceptance Tests

	As a player,
	I want to see the all my games,
	so that I can´t forget any game.

### Scenario: User can see all the games that he created or joined (the games aren't achieved).

	- Insert a button Home Screen: "My Games"
	- Click in My Games button
	- The My Games Screen is shown with my game list
	- The game list has a table:
		* Title 
		* Date
		* Duration
		* Number of players
		* Open Slots
		* Location
		* Owner
		* Status 
		Actions:
		* If the user is the game owner you can edit the game;
		* If the user is not the game owner and joined it he can cancel.
	
### Test Data

	- Example of Success:
		Created:
		* Title - Company Game
		* Location - Indoor Arca D'Agua
		* Date - 19-12-2017
		* Duration - 1h
		* # of Players - 10
		* Open Slots - 3
		* Status - Pending
		Joined:
		* Title - Game place
		* Location - Indoor Arca D'Agua
		* Date - 09-12-2017
		* Duration - 1h
		* # of Players - 10
		* Open Slots - 1
		* Status - Pending



### Pre-Conditions 

	The user is already logged in.
	A game should be insert.
	

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you haven't created or joined a game, at home screen, click "My Games" | You are redirect to My Games page with the game tables empty. |
| Click add game and insert a new game. | The game is created with sucess.|
| Verify in the game table that you have an insert in the table with the new game.| It is verify with success.|
| Click Home. | You are redirect to the Home Screen.|
| In  Home Screen join a slot in a game.| You have joinned the game.|
| Click "My Games".| You are redirect to My Games page.|
| Verify in the my games table that you have the game you created and the game you joinned a slot.| It is verify with success.|