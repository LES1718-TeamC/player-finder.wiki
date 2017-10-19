## Mockup

![cancel_slot](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Home%20Screen.png?raw=true)

## User Story and Acceptance Tests

	As a player,
	I want to cancel my registration,
	So that I can't participate in this game.

### Scenario: Player want to cancel a slot

	- Find the game you want to cancel
	- If already joined, add the delete button
	- Click in delete button
	- A popup is triggered: "You have been removed from the game"
	
### Test Data

	- Example of Success:
		Joined:
		* Title - Game place
		* Location - Indoor Arca D'Agua
		* Date - 09-12-2017
		* Duration - 1h
		* # of Players - 10
		* Open Slots - 1
		* Status - Pending


### Pre-Conditions 

	The user is already logged in.
	The user have already joined a game.

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you have already joined a game, at home screen click in the remove button from the slot| A popup is trigger with the information  "You have been removed from the game".  |
| Verify in the game table that you can join the slot again| It is verify with success.|
| Verify in the game table that the open slot increased.| It is verify with success.|