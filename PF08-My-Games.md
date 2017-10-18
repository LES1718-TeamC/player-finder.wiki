## Mockup

![mygames](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/My%20Games.png?raw=true)

## User Stories and Acceptance Tests

	As a player,
	I want to see the all my games,
	so that I can´t forget any game.

### Scenario: User can see all the games that he created or joined and the games aren't achieved.

	- Insert a button Home Screen: "My Games"
	- Click in My Games button
	- The My Games Screen is shown with my game list
	- The game list has:
		* Title 
		* Date
		* Duration
		* Number of players
		* Open Slots
		* Location
		* Owner
		* Status 
		Actions:
		* If  the user is the game owner you can edit the game;
		* If  the user is not the game owner and joined it he can cancel.
	

### Assumptions: 
	The user is already logged in.
	

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you haven't created or joined a game, at home screen click "My Games" | You are redirect to My Games page with the game tables empty. |
| Click add game and insert a new game. | The game is created with sucess.|
| Verify in the game table that you have an insert in the table with the new game.| It is verify with success.|
| Click Home. | You are redirect to the Home Screen.|
| In  Home Screen join a slot in a game.| You have joinned the game.|
| Click "My Games".| You are redirect to My Games page.|
| Verify in the my games table that you have the game you created and the game you joinned a slot.| It is verify with success.|
