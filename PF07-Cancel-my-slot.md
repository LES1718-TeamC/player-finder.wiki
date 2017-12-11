## Mockup

![cancel_slot](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/Home%20Screen.png?raw=true)

## User Story and Acceptance Tests

	As a player,
	I want to cancel my registration,
	So that I can't participate in this game.

### Scenario: Player want to cancel a slot

	
	
### Test Data

	- Example of Success:
		* Title - Game place
		* Location - Indoor Arca D'Agua
		* Starting Date and Hour - 09-12-2017 18h
		* Finishing Date and Hour - 09-12-2017 19h
		* # of Players - 10
		* Open Slots - 1
		* Status - Pending


### Pre-Conditions 

	The user is already logged in: 
	Account> Sign In > Insert Username (luismelo) and Password (mypass)
[The user have already joined a game.](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true)

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you have already joined a game, at [Home Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true), click in the remove button on the game table at the home page.| A popup is trigger with the information  "You have been removed from the game".  |
| Verify in the game table that you can join the slot again.| It is verify with success.|
| Verify in the game table that the open slot increased.| It is verify with success.|