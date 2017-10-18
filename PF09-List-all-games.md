## Mockup

![allgames](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Home%20Screen.png?raw=true)


## User Stories and Acceptance Tests

	As a User,
	I want to see all the games,
	so that I can monitor the games.

### Scenario: User can see all the games that are pending, active, canceled and finished

	- Access application
	- Click the Sign In button
	- Enter Username, Name, Email and password (password required)
	- The Home Screen is shown with the game list
	- The game list has:
		* Title 
		* Date
		* Duration
		* Number of players
		* Open Slots
		* Location
		* Owner
		* Status (?)
		Actions:
		* If  the user is the game owner you can edit the game;
		* If  the user is not the game owner and one slots >0 he can join the game.
	

### Assumptions: 
	The user is already logged in.
	

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| Verify that at home screen you can see a game that you created.| It is verify with success. |
| Verify that at home screen you have a game to join a slot.| It is verify with success. |
