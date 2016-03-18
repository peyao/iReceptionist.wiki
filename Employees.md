This page is where you would go to see the employees of your company. Only users that have the privilege to see employees can see this page (Managers and owners) You can invite, create, edit, update, and delete an employee. 

##   Add and Invite an employee

 Click the Invite Employee button on the top right hand corner of the page. Fill in employee information, and once the form is valid click invite. This prompts two functions: it adds the employee into the employee list and it also emails that employee to prompt that user to login using that account. This account uses the employee email to register, and defaults the password to HelloWorld. The email then sends a link to the login page and the new employee needs to change their password. 

In order to email this user, I had to use the NotificationService's sendEmail method. This function sends the email to the user to notify them that there is a new account. Parameter needed for this was the user token and email.
To add the employee I used the UserService's addEmployee function needing the name, phone, and email. 

##  Edit Employee

Click the dropdown caret on the employee widget, this prompts for an employee to be edited or deleted. Once the edit button is clicked, user can edit employee information once form is valid. These changes include editing name, phone, email, and role (changing a user to manager/employee).

To save employee information, I had to use the UserService's updateEmployee function that needed a name, email, phone, and userId, along with the token. 

### Change User Role

This function is featured in the Edit Employee form featuring a dropdown list of options. I had to use UserService's changeRole function needing an ID, role #, and token.

## Delete Employee

To delete employee, you must click the caret dropdown list. An owner cannot delete himself since that is his company. I used the userService's deleteEmployee function needing the userID. 

## List of Employees

Each individual employee has it's own widget including their name, phone number, avatar, and email. I used the UserService's getEmployeeList function needing the token for authentication. After each edit/delete/invite function, this method is called to update the list of employees. 
