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

	The user is already logged in.
	A Game is already been created and you are the owner.

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you are the game owner, at home screen, click in the edit icon| The game popup is trigger.  |
| Click Delete | The user is redirect to the Home Screen.|
| Verify in the game table that the game status changed to canceled | It is verify with success.|