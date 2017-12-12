## Mockup

![login](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/Login%20Page.png?raw=true)


## User Story and Acceptance Tests

	As a User,
	I want to login in the platform,
	So that I can create/join a game.

### Scenario: User try to login in the platform


### Validations:
	* Username and password should not be empty
	* User must be registered in the database (existing username and password)


### Test Data

	- Example of Success:
		* Username: luismelo
		* password: mypass

	- Example of Error (error in username and email)
		* Username: luismelo
		* password: mypasswrong

		* Username:  ----------------
		* password: mypasswrong

		* Username: luismelo
		* password: ----------------

		* Username: notexistinginDB
		* password: notexistinginDB



### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| Click Sign In into Account. | Visitor is redirect to the [Login Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Login%20Page.png?raw=true). |
| Click Sign In. |  A red message is shown to the user: "Failed to sign in! Please check your credentials and try again.".|
| Insert only the Username and click Sign In. |  A red message is show to the user: "Failed to sign in! Please check your credentials and try again.".|
| Insert Username and Password that isn't register and click Sign In. | A red message is shown to the user: "Failed to sign in! Please check your credentials and try again.".|
| Insert Username and Password that is register and click Sign In. | The user is redirect to the [Home Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Home%20Screen.png?raw=true).|