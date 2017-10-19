## Mockup

![allgamessearch](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Home%20Screen.png?raw=true)

![mygamessearch](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/My%20Games.png?raw=true)

## User Story and Acceptance Tests

	As a User, 
	I want to search for a game, 
	So that I can monitor it.


### Scenario:  User try to search a game

	- In Home Screen or My Games add search bar
	- Insert a date in the search bar

### Test Data

	- Example of Success:
		* 19-12-2017
		* Indoor Arca D'Agua
			
	- Example of Error:
		* 05-10-2017
		* Matosinhos games

### Pre-Conditions 

	The user is already logged in.
        A game should be insert.
	
### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| Insert a date that you know you have games. | The table will show all the games for that date. |
| Insert a field that you know you have games. | The table will show all the games for that field.|