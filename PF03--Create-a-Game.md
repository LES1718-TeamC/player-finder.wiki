## Mockup

![create_game](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/New%20Game%20Page.png?raw=true)


## User Story and Acceptance Tests

	As a User,
	I want to create a new game,
	So that others can join.

### Scenario: User try to create a new game

### Validations:
		* All the information should be insert
		* Date should be greater than actual Date
		* Open slots should be less than # of Players

### Test Data

	- Example of Success:
		* Title - Company Game
		* Location - Indoor Arca D'Agua
		* Starting Date -  19-10-2017 18h
		* Finishing Date - 19-10-2017 19h
		* # of Players - 10
		* Open Slots - 2

	- Example of Error
		* Nothing filled
		* Date less than actual date
		* Open slot greater than number of players

### Pre-Conditions 

	The user is already logged in: 
	Account> Sign In > Insert Username (luismelo) and Password (mypass)
	

### Acceptance test


| Input  | Expected Result |
| ------------- | ------------- |
| At [Home Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true), click in the add game icon.| The create game page is shown.  |
| Insert Title and click Submit | A red message is shown to the user saying what field he forgot to insert.|
| Insert Title, Location, Starting Date and Hour, Finishing Date and Hour, Number of players and open slots (open slot greater than number of players) and click Submit. | A red message is shown to the user saying that Open Slot should be less than number of players.|
| Insert Title, Location, Starting Date and Hour, Finishing Date and Hour, Number of players and open slots (Date less than actual date) and click Submit. | A red message is shown to the user saying that Date should be greater than actual date.|
| Click Cancel. | The user is redirect to the [Home Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true).|
| At [Home Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true) click in the add game icon.| The create game page is shown.  |
| Insert Title, Location, Starting Date and Hour, Finishing Date and Hour, Number of players and open slots (open slot less than number of players and date greater than actual date) and click Submit.  | The user is redirect to the [Home Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true).|
| Verify in the game table that the game was created. | It is verify with success.|