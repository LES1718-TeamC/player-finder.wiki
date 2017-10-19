## Mockup

![edit_profile](https://github.com/LES1718-TeamC/player-finder/blob/master/docs/images/Edit%20Profile%20Page.png?raw=true)

## User Story and Acceptance Tests

	As a User,
	I want to edit my profile,
	So that I can update my personal information.

### Scenario:  User try to update is profile

	- In Home Screen add a button to edit profile
	- Click the edit profile button
	- Redirect to Edit Profile Page
	- Create a form that will contain:
			* The user photo
			* Name - input
			* Username - input
			* Email - input
			* New Password - input
			* Confirm New Password - input
			Actions:
				* Update - button
				* Cancel - button
				* Update Photo - button 
	- Insert the information
	- Click Update photo
 	- Click Update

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

	The user is already logged in.
	

### Acceptance test

| Input  | Expected Result |
| ------------- | ------------- |
| Click Edit User Profile. | You are redirect to the edit profile page. |
| Click Edit User Profile. | You are redirect to the edit profile page. |
| Click Cancel. | You are redirect to home screen. |
| Insert a new password and a confirm new password but different from each other and click Update| A red pop up should appear in the text boxes where the error occurs. |
| Insert a new photo and click Update Photo.| The upload is a success. |
| Insert a new password and a confirm new password but use the same and click Update| You are redirect to home screen.|
| Click logout.| You are redirect to presentation page.|
| Click sign in.| You are redirect to login page.|
| Insert the username and the new password| You are redirect to Home Screen.|