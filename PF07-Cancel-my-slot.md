## Mockup

![cancel_slot](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Home%20Screen.png?raw=true)

## User Stories and Acceptance Tests

	As a player,
	I want to cancel my registration,
	so that I can't participate in this game.

### Scenario: Player want to cancel the slot

	- Find the game want to cancel
	- If already joined add the delete button
	- Click in delete button
	- A popup is triggered: "You have been removed from the game"
	

### Assumptions: 
	The user is already logged in.
	The user have already joined a game.

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| If you have already joined a game, at home screen click in the remove button from the slot| A popup is trigger with the information  "You have been removed from the game".  |
| Verify in the game table that you can join the slot again| It is verify with success.|
| Verify in the game table that the open slot increased.| It is verify with success.|