## Mockup

![delete_game](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Edit%20Game%20Page.png?raw=true)

## User Story and Acceptance Tests

	As a game owner,
	I want to delete an existing game,
	So that I can cancel it.

### Scenario: Game owner try to delete an existing game

	- In Home Screen, if you are the game owner, add a button to edit the game
	- If you are the game owner, in Home Screen, click in the edit button
	- A popup is triggered
	- Show the form with the title "+ Game" that will contain all the information completed:
		* Title - input
		* Location - autocomplete box
		* Date - date field
		* Duration - spinner
		* Number of Players - Combobox
		* Open Slots - Combobox
		Actions:
		* Submit - button
		* Cancel - button
		* Remove
	- Click Remove

### Validations:
	* The game have a new status at the games table: canceled.

### Test Data

	- Example of Success:
		* Title - Company Game
		* Location - Indoor Arca D'Agua
		* Date - 19-12-2017
		* Duration - 1h
		* # of Players - 10
		* Open Slots - 3
		* Status - Pending		

### Pre-Conditions 

	The user is already logged in: 
	Account> Sign In > Insert Username (luismelo) and Password (mypass)
	A Game is already been created and you are the owner.

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you are the game owner, at [Home Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true), click in the edit icon.| The game edit page is shown.  |
| Click Delete icon. | The user is redirect to the [Home Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true).|
| Verify in the game table that the game status changed to canceled. | It is verify with success.|