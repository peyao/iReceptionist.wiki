Step 1:
Fill out all fields appropriately and check the terms box before moving onto the second step. A valid email must be inputted, a full name of at least 2 characters, a phone number of 10 digits or more, and a password of at least 5 characters must be given. 

Step 2:
A business name of at least two characters must be inputed, and a phone number of at least 10 digits must be given. Next, you have to choose the type of business you are before moving on.

Step 3: 
Optional themes may be uploaded at this point. You can choose a theme for background and avatar. You can choose to press the skip button at this point to make the account and go to the dashboard by logging in automatically.

Step 4:
Employees may be added at this point. You must fill out all information if you want to add an employee. If you choose not to, you can skip to the dashboard like the previous step. You may also just click the next button to finalize your registration and submit it. This will also bring you to the dashboard by automatically logging you in. 




**## Functionality:**
Creating an account at the moment is fully functional and requires you to go through the first two pages of registration before you can move on in the next steps. A user will need to fill out their own information: email, full name, phone number, and make a password as well as accept the terms below before he/she can create their business. The business page requires a business email and a phone number and also asks what type of business they are. The theme page is optional and the add employee option is optional unless you start to fill out the form. If you add a name into the last page you have to finish the form to continue, or otherwise delete the name in the first field to create the account. Once these steps are finished, you can skip the next two steps which are uploading custom themes for avatars and backgrounds and adding employees. A progress bar on top guides you and tells the user how many steps are left in the registration process.


## **User Creation Issues:**
* Although some form validation is present, the user can choose to input numbers into their name field which shouldn't be allowed. Even though this is unlikely, it presents an issue as it would allow the user to continue on anyway.
* The email field checks for some format to check if it is an email, but users can put anything after the "@" symbol and it would be accepted. 
* If you wanted to create a second account with the same email, it prevents you from moving on from the last step. An error message should notify the user that the email is a duplicate key and already taken and used for an account, but doesn't pop up underneath the progress bar as a message. Instead, the user doesn't get a notification at all and is just blocked from creating that account unless changing the email.

## **Business Creation Issues:**
* Although an error message does notify the user if they try to make an account with a businessName already taken, when you try to make an account with the same businessName and same email it only notifies you that the "businessName" is taken and not that the account itself already exists. 
* Sometimes, depending on the account user email and the businessName inputed only a 400 bad request will show. You may need to press the submit button twice before the actual Error message shows. This shows that unless a user perfectly fills out the form normally without duplicating account information it will run smoothly. 



