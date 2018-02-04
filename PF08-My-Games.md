## Mockup

![mygames](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/My%20Games.png?raw=true)

## User Story and Acceptance Tests

	As a player,
	I want to see the all my games,
	So that I can´t forget any game.

### Scenario: User can see all the games that he created or joined (the games aren't achieved).	
	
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

	The user is already logged in: 
	Account> Sign In > Insert Username (luismelo) and Password (mypass)
[The user logged should have created a game](https://github.com/LES1718-TeamC/player-finder/wiki/PF03--Create-a-Game).
	

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you haven't created or joined a game, at home screen, click "My Games" | You are redirect to [My Games](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/My%20Games.png) with the game tables empty. |
| Click add game and insert a new game. | The game is created with sucess.|
| Verify in the game table that you have the new game inserted.| It is verify with success.|
| Click Home. | You are redirect to the [Home Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true).|
| In  Home Page join a slot in a game.| You have joinned the game.|
| Click "My Games".| You are redirect to [My Games](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/My%20Games.png) page.|
| Verify at my games table that you have the game you created and the game you joinned a slot.| It is verify with success.|