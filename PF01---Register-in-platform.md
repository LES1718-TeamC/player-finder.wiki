## Mockup

![presentation](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Presentation%20Page.png?raw=true)

![register](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Register%20Page.png?raw=true)

## User Story and Acceptance Tests

	As a Visitor, 
	I want to register in the platform, 
	So that I can use the platform.

### Scenario: User is registered on the platform

	- Access application
	- Click the Sign In button
	- Enter Username, Name, Email and password (All required)

### Validations:
		* Password must be at least 6 characters
		* Password and your confirmation will be the same
		* Name and username can not be empty
		* Email must follow a valid format

### Test Data

	- Example of Success:
		* Name: Luís Melo
		* Username: luismelo
		* email: luismelo@mail.com
		* password: mypass
		* password confirmation: mypass

	- Example of Error (error in the password match and in email)
		* Name: Luís Melo
		* Username: luismelo
		* email: luismelo
		* password: mypass
		* password confirmation: notthesame

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| Click on "Register for free" option in presentation page. | The page for registration is shown.  |
| Insert only the Name and click Register. | A red pop up should appear in the text boxes where the error occurs.|
| Insert a Name, Username, Email, Password and Password Confirmation such as password is different from Password Confirmation such as password  and click Register. | A red pop up should appear in the text boxes where the error occurs.|
| Insert a Name, Username, Email, Password and Password Confirmation such as password is the same as Password Confirmation such as password  and click Register. | A green pop up should appear and the user should become automatically authenticated.|