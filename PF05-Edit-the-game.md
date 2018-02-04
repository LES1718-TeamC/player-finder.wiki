## Mockup

![editurl](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/Edit%20Game%20Page.png?raw=true)

## User Story and Acceptance Tests

	As a game owner, 
	I want to update an existing game, 
	So that I can change information about the game.


### Scenario: Game owner try to edit an existing game

### Validations:
	* All the information should be insert
	* Date should be greater than actual Date
	* Open slots should be less than # of Players

### Test Data

	- Example of Success:
	    * Title - Company Game
	    * Location - Indoor Arca D'Agua
	    * Starting Date - 19-10-2017 18h
	    * Finishing Date - 19-10-2017 19h
	    * # of Players - 10
	    * Open Slots - 1

	- Example of Error
		* Nothing filled
		* Date less than actual date
		* Open slot greater than number of players
		

### Pre-Conditions 

	The user is already logged in: 
	Account> Sign In > Insert Username (luismelo) and Password (mypass)
	A Game has already been created and you are the owner.

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you are the game owner, at [Game Page](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/Home%20Screen.png), click in the edit icon.| The game edit page is shown.  |
| Change Title and clean all the other fields of input and click Submit. | A red message is shown to the user saying what are the fields he forgot to fill out.|
| Insert Location,  Starting Date and Hour, Finishing Date and Hour, Number of players and Open Slots (open slot greater than number of players) and click Submit. | It is not possible to save it.|
| Click Cancel. | The user is redirect to the [Home Page](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/Home%20Screen.png).|
| If you are the game owner, at [Home Page](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/Home%20Screen.png), click in the edit icon.| The game edit page is shown.|
| Verify that information didn't change.| It is verify with success.|
| Change Title and click Submit  | The user is redirect to the [Home Page](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/Home%20Screen.png).|
| Verify at the game table that the game was changed. | It is verify with success.|