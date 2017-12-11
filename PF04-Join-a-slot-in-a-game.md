## Mockup
![join_a_game](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/Home%20Screen.png?raw=true)


## User Story and Acceptance Tests

	As a User, 
	I want to be able to join an existing game,
	So that I can have fun.

### Scenario: User want to join a slot

### Test Data

	- Example of Success:
		* Title - Game place
		* Location - Indoor Arca D'Agua
		* Starting Date - 09-12-2017 18h
		* Finishing Date -  09-12-2017 19h
		* # of Players - 10
		* Open Slots - 1
		* Status - Pending

### Pre-Conditions  

	The user is already logged in: 
	Account> Sign In > Insert Username (luismelo) and Password (mypass)
	It should exist a game that I am not the owner. 
	The game exist and open slots > 0.

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| Find a game that have open slots > 0 and you are not the ownwer and click in add button "Get a Slot". | A popup is trigged with the information "You have been added to the game". |
| Verify that if your the game owner you cannot join the game because the add button "Get a Slot" doesn´t exist. | The verification is verify with success.|