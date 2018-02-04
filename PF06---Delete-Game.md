## Mockup

![delete_game](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/Edit%20Game%20Page.png?raw=true)

## User Story and Acceptance Tests

	As a game owner,
	I want to delete an existing game,
	So that I can cancel it.

### Scenario: Game owner try to delete an existing game

### Validations:
	* The game have a new status at the games table: canceled.

### Test Data

	- Example of Success:
		* Title - Company Game
		* Location - Indoor Arca D'Agua
		* Starting Date - 19-12-2017 18h
		* Finishing Date - 19-12-2017 19h
		* # of Players - 10
		* Open Slots - 3
		* Status - Canceled		

### Pre-Conditions 

	The user is already logged in: 
	Account> Sign In > Insert Username (luismelo) and Password (mypass)
	A Game is already been created and you are the owner.

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you are the game owner, at [Home Page](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/Home%20Screen.png), click in the edit icon.| The game edit page is shown.  |
| Click Delete icon. | The user is redirect to the [Home Page](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/Home%20Screen.png).|
| Verify in the game table that the game status changed to canceled. | It is verify with success.|