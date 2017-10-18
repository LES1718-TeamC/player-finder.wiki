## Mockup

![editurl](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Edit%20Game%20Page.png?raw=true)

## User Stories and Acceptance Tests

	As a game owner, 
	I want to update an existing game, 
	So that I can change information about the game.


### Scenario: Game owner try to edit an existing game

	- In Home Screen, if you are the game owner add a button to edit the game
	- If you are the game owner, in Home Screen, click in the edit button
	- A popup is triggered
	-  Show the form with the title "+ Game" that will contain all the information completed:    
	    * Title - input
	    * Location - autocomplete box
	    * Date - date field
	    * Duration - spinner
	    * Number of Players - Combobox
	    * Open Slots - Combobox
	    Actions:
	    * Submit - button
	    * Cancel - button
	- Edit the information
	- Click Submit

### Validations:
	* All the information should be insert
	* Date should be greater than actual Date
	* Open slots should be less than # of Players

### Test Data

	- Example of Success:
	    * Title - Company Game
	    * Location - Indoor Arca D'Agua
	    * Date - 19-10-2017
	    * Duration - spinner
	    * # of Players - Combobox
	    * Open Slots - Combobox

	- Example of Error
		* Nothing filled
		* Date less than actual date
		* Open slot greater than number of players
		

### Assumptions: 
	The user is already logged in.
	A Game is already been created and you are the owner.

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you are the game owner, at home screen click in the edit icon| The game popup is trigger.  |
| Change Title and clean all the other fields of input and click Submit | A red message is show to the user saying what is the field he forgot to field.|
| Insert Location, Date, Duration, Number of players and open slots (open slot greater than number of players) and click Submit | A red message is show to the user saying that Open Slot should be less than number of players.|
| Change open slots (open slot less than number of players) and date (Date less than actual date) and click Submit | A red message is shown to the user saying that Date should be greater than actual date.|
| Click Cancel | The user is redirect to the Home Screen.|
| If you are the game owner, at home screen click in the edit icon| The game popup is trigger.|
| Verify that informaion didn't change.| It is verify with success.|
| Change Title and click Submit  | The user is redirect to the Home Screen.|
| Verify at the game table that the game was changed | It is verify with success.|