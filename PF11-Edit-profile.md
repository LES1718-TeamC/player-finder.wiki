## Mockup

![edit_profile](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/balsamiq_mocks/Edit%20Profile%20Page.png?raw=true)

## User Story and Acceptance Tests

	As a User,
	I want to edit my profile,
	So I can update my personal information.

### Scenario:  User try to update is profile

### Validations:
	* Password must be at least 6 characters
	* Password and your confirmation will be the same
	* Name and username can not be empty
	* Email must follow a valid format
	* Photo must be jpg or png

### Test Data:
	- Example of Success:
		Name: Luís Melo Mota
		Username: luismelo
		email: luismelo@mail.com
		New Password: mypassnew
		Confirm New Password: mypassnew

	- Example of Error (error in the password match and in email)
		Name: Luís Melo Mota
		Username: luismelo
		email: luismelo@mail.com
		New Password: mypassnew
		Confirm New Password: mypassnewwrong	

### Pre-Conditions 

	The user is already logged in: 
	Account> Sign In > Insert Username (luismelo) and Password (mypass)
	

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| Click Edit User Profile. | You are redirect to the [Edit Profile Page](https://github.com/LES1718-TeamC/player-finder/raw/dev/docs/images/Edit%20Profile%20Page.png?raw=true). |
| Click Cancel. | You are redirect to [Home Page](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/Home%20Screen.png). |
| Click Edit User Profile. | You are redirect to the [Edit Profile Page](https://github.com/LES1718-TeamC/player-finder/raw/dev/docs/images/Edit%20Profile%20Page.png?raw=true). |
| Insert a new password and a confirm new password but different from each other and click Update.| A red pop up should appear in the text boxes where the error occurs. |
| Insert a new photo and click Update Photo.| The upload is a success. |
| Insert a new password and a confirm new password but use the same and click Update.| You are redirect to [Home Page](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/Home%20Screen.png).|
| Click logout.| You are redirect to [Presentation Page](https://github.com/LES1718-TeamC/player-finder/raw/master/docs/images/Presentation%20Page.png?raw=true).|
| Click sign in.| You are redirect to [Login Page](https://github.com/LES1718-TeamC/player-finder/raw/dev/docs/images/Login%20Page.png?raw=true).|
| Insert the username and the new password| You are redirect to [Home Page](https://raw.githubusercontent.com/LES1718-TeamC/player-finder/staging/docs/balsamiq_mocks/Home%20Screen.png).|