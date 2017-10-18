## Mockup

![create_game](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/New%20Game%20Page.png?raw=true)


## User Stories and Acceptance Tests

As a User,
I want to create a new game,
So that others can join.

### Scenario: User USER try to create a new game

      - In Home Screen add a button to create a new game
      - Click the create button
      - A popup is triggered
      - Create a form with the title "+ Game" that will contain:    
           * Title - input
           * Location - autocomplete box
           * Date - date field
           * Duration - spinner
           * Number of Players - Combobox
           * Open Slots - Combobox

         Actions:
           * Submit - button
           * Cancel - button
      - Insert the information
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

	- Example of Error (error in username and email)
		* Nothing filled
                * Date less than actual date
                * Open slot greater than number of players

      - Assumptions: The User is already loged in!

### Acceptance test


| Input  | Expected Result |
| ------------- | ------------- |
| At home screen click in the add game icon| The game popup is trigger.  |
| Insert Title and click Submit | a red message is show to the user saying what is the field he forgot to field.|
| Insert Title, Location, Date, Duration, Number of players and open slots (open slot greater than number of players) and click Submit | A red message is show to the user saying that Open Slot should be less than number of players.|
| Insert Title, Location, Date, Duration, Number of players and open slots (Date less than actual date) and click Submit | red message is show to the user saying that Date should be greater than actual date.|
| Click Cancel | The user is redirect to the Home Screen.|
| Insert Title, Location, Date, Duration, Number of players and open slots (open slot greater than number of players) and click Submit  | The user is redirect to the Home Screen.|
| Insert Title, Location, Date, Duration, Number of players and open slots (open slot less than number of players and date greater than actual date) and click Submit  | The user is redirect to the Home Screen.|
| Verify in the table that the game was created | It is verify with success.|