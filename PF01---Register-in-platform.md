## Mockup

![presentation](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/Presentation%20Page.png?raw=true)

![register](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/Register%20Page.png?raw=true)

## User Story and Acceptance Tests

	As a Visitor, 
	I want to register in the platform, 
	So that I can use the platform.

### Scenario: User is registered on the platform

### Validations:
		* Password must be at least 6 characters
		* Password and your confirmation will be the same
		* Name and username can not be empty
		* Email must follow a valid format

### Test Data

	- Example of Success:
		* Username: luismelo
		* email: luismelo@mail.com
		* password: mypass
		* password confirmation: mypass

	- Example of Error (error in the password match and in email)
		* Username: luismelo
		* email: luismelo@mail.com
		* password: mypass
		* password confirmation: notthesame

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| Click on "Register a new account!" option in presentation page. | The page for registration is shown.  |
| Verify that all the required fields have a red mark. | It is verify with success.|
| Verify that until the email has the correct format "@xxx" it is not possible to login. | It is verify with success.|
| Insert a Username, Email, Password and Password Confirmation such as password is different from Password Confirmation such as password  and click Register. | It is shown in red: "The password and its confirmation do not match".|
| Insert a Name, Username, Email, Password and Password Confirmation such as password is the same as Password Confirmation and click Register. | A green pop up should appear:"Registration saved! Please check your email for confirmation.".|