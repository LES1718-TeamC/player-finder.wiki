## Mockup
![join_a_game](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Home%20Screen.png?raw=true)


## User Story and Acceptance Tests

	As a User, 
	I want to be able to join an existing game,
	So that I can have fun.

### Scenario: User is registered in the platform

	- Player want to join a game
	- Find the game want to join
	- If open slots > 0 add the add button
	- Click on add button
	- A popup is triggered: "You have been added to the game"

### Test Data

	- Example of Success:
		* Title - Game place
		* Location - Indoor Arca D'Agua
		* Date - 09-12-2017
		* Duration - 1h
		* # of Players - 10
		* Open Slots - 1
		* Status - Pending

### Pre-Conditions  
	The user is already logged in.
	A game that I am not the owner exists. 
	The game exist and open slots > 0.

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| Find a game that have open slots > 0 and you are not the ownwer and click in add button "Get a Slot" | A popup is trigged with the information "You have been added to the game". |
| Verify that if your the game owner you cannot join the game | The verification is verify with success|