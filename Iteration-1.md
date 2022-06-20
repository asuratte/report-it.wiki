## Summary of Completed Items by User Story

| User Story | Summary |
| --- | --- |
| As an admin, I want to create/edit/deactivate accounts for city officials and admins so that they can be granted access the city official portal. | The admin (role = 2 on user profile) has access to "Manage Users" and "Add Users" in the navigation bar of the application. Admins can use these links to add in a user, designate the role of the user and flag the user as active or inactive. The admin is provided with the necessary login credentials, allowing them to create, edit or update any site users and grant the necessary roles and permissions to users, including deactivating accounts. The default role on any account creation is 0 (resident). After the account is created, the admin can click on "Manage Users" in the navigation, click on "Edit User", and update the Role on the account to "Official" to designate it as official and allow that access. |
| As an admin, I want to personalize the site theme with the city's colors, logo, and copyright statement so that the site is in line with the city's branding. | The admin has access to "Manage Themes" in the navigation bar of the application. The admin can select from 1 of 3 themes available to change the color palette and background image of the site. The admin also has access to "Manage Content" in the navigation bar where they can update the logo image, homepage heading text, and footer copyright text. |
| As a city official, I want to mark the status of submitted complaints (in progress, resolved, etc.) so that other users know whether complaints are being addressed. | City officials and admin have access to the "Officials Dashboard" in the navigation bar of the application. This dashboard lists all the reports by Type, Status, Severity and Zip Code, and the official or admin can click on the Report Type link and use the status drop down on the "Edit Report" page to update the status, including mark them resolved. The default status is "New" until the official or admin address the report. |
| As a city official, I want to view a summary of all submitted complaints by status (new, in progress, resolved) so that I can manage current issues. | City officials/admin have access to the "Officials Dashboard" in the navigation bar of the application. This dashboard lists all the reports by Type, Status, Severity and Zip Code, so the officials have a birds eye view of submitted reports and proceed to address them. The report list is ordered by status. |
| As a city official, I want to view details about an individual complaint so I can process and manage it. | City officials/admin have access to all of the reports submitted via the "Officials Dashboard", which allows them to click through each report via the report Type and view the additional details about the report including the address (if any) and the description of the report. |
| As a city official, I want to mark the severity of submitted complaints so that other city officials can prioritize issues to address. | City officials and admin have access to the "Officials Dashboard" in the navigation bar of the application. This dashboard lists all the reports by Type, Status, Severity and Zip Code, and the official or admin can click on the report Type link and use the severity drop down on the "Edit Report" page to update the severity. The default severity is "Not Set" until the official or admin address the report. |
| As a resident, I want to create an account with an email, name and password so that the system can remember me and my data. | All users, including residents, have access to the "Sign Up" in the application navigation, allowing them to create an account with their name, email, password, address and phone number. The email and password store in the database, allowing for authentication and access to the application on subsequent login. |
| As a resident, I want to be able to change my password so that I can keep my account secure. | All logged-in users, including residents, have access to the "Edit My Account" in the application navigation which includes a text field to change their password and confirm the password on account update. Users who forgot their password can have an email sent to them with a link to a form to reset their password. |
| As a resident, I want to securely log in so that I can access my data in the resident portal of the application. | All users, including residents, have access to the "Log In" in the application navigation, allowing them to input their account email address and password for authentication and secure access to the application. |
| As a resident, I want to submit a new complaint by category with a description and optional location to alert the city officials to an issue that might need to be addressed. | On login, residents direct to the "Resident Dashboard" where they can start a new complaint by category and subcategory. Once they have selected the appropriate categories, they direct to the "Create a New Report" page where they can fill in the optional address fields (if there is a tangible address) as well as the required city, state, zip and description and submit the report. The city, state and zip are required, so the officials manage complaints in their jurisdiction and deactivate complaints that fall outside. The description and minimum location details allow the officlals to make an accurate assessment of the severity of the complaint. |
| As a resident, I want to view information about my complaints (date, description, optional location) and their status in the resident portal. | On login, residents direct to the "Resident Dashboard" where they can view their individual reports and their current status. Residents can click on the Report Type to direct to the report details, including editing the report. |
| As a resident, I want to view a list of all complaints, dates submitted, descriptions, and statuses so I can keep informed of issues in my community. | Anyone, including account users, have access to "Reports" in the application navigation bar, allowing them to see all reports submitted by Date, Type, Description, Zip and Status. |
| As a resident, I want to view details about an individual complaint so I can get more information about it and track its progress. | Anyone, including account users, have access to "Reports" in the application navigation bar, allowing them to see all reports submitted by Date, Type, Description, Zip and Status, so they can track the report progress. When they click on the Report Type, they direct to the report page where they can view additional report details. |
| As an admin, I want to create/edit/deactivate accounts for residents so that I can effectively moderate the site and enforce content policies. | The admin (role = 2 on user profile) has access to "Manage Users" and "Add Users" in the navigation bar of the application. Admins can use these links to add in a user, designate the role of the user and flag the user as active or inactive. The admin is provided with the necessary login credentials, allowing them to create, edit or update any site users and grant the necessary roles and permissions to users, including deactivating accounts. The default role on any account creation is 0 (resident), and the default account state is "active". |

## Test Report

### Unit Testing

We used Rails’ built-in unit testing framework to automate model and controller tests. We set up test fixtures for reports and users to provide example data for our test cases. Our model tests ensure that all custom methods and Active Record validations work as expected. Our controller tests ensure that users are routed properly depending on their login status and role, users have appropriate CRUD permissions based on their role, and CRUD operations on users and reports work as expected and allowed.

#### Model

| Model | Test Case | Description | Pass/Fail |
| --- | --- | --- | --- |
| User | Should return true for user one active_for_authentication? | Confirms that the active_for_authentication? overridden superclass method returns true for an active user | Pass |
| User | Should return false for user four active_for_authentication? | Confirms that the active_for_authentication? overridden superclass method returns false for an inactive user | Pass |
| User | Should return true for user one is_resident? | Confirms that the is_resident? method returns true for a user with role set to resident  | Pass |
| User | Should return false for user one is_admin? | Confirms that the is_admin? method returns false for a user with role set to resident  | Pass |
| User | Should return false for user one is_official? | Confirms that the is_official? method returns false for a user with role set to resident  | Pass |
| User | Should return true for user two is_official? | Confirms that the is_official? method returns true for a user with role set to official | Pass |
| User | Should return false for user two is_admin? | Confirms that the is_admin? method returns false for a user with role set to official  | Pass |
| User | Should return false for user two is_resident? | Confirms that the is_resident? method returns false for a user with role set to official  | Pass |
| User | Should return true for user three is_admin? | Confirms that the is_admin? method returns true for a user with role set to admin  | Pass |
| User | Should return false for user three is_official? | Confirms that the is_official? method returns false for a user with role set to admin | Pass |
| User | Should return false for user three is_resident? | Confirms that the is_resident? method returns false for a user with role set to admin  | Pass |
| User | Should return false for user four is_active? | Confirms that the is_active? method returns false for an inactive user | Pass |
| User | Should return true for user three is_active? | Confirms that the is_active? method returns true for an active user | Pass |
| User | User attributes cannot be empty | Confirms that a new user cannot be created without required attributes present | Pass |
| User | User should not be created if zip, phone, and username do not pass validation | Confirms that a new user cannot be created if fields with special validation requirements (aside from presence) are invalid | Pass |
| User | User should be created if zip, phone, and username pass validation and all required fields are present | Confirms that a new user is created if all required fields are present and valid | Pass |
| User | User should not be created if email or username are already registered to another user | Confirms that a new user is not created if the username or email matches an existing account | Pass |
| Report | Report attributes cannot be empty | Confirms that a new report cannot be created without required attributes present | Pass |
| Report | Report should not be created if attributes are over maximum characters allowed | Confirms that a new report cannot be created if fields with maximum length validation requirements are invalid | Pass |
| Report | Report should not be created if zip has invalid format | Confirms that a new report cannot be created if zip code field validation requirements are not met | Pass |
| Report | Report should be created if fields pass validation and required fields present | Confirms that a new report is created if all required fields are present and valid | Pass |

#### Controller

| Controller | Test Case | Description | Pass/Fail |
| --- | --- | --- | --- |
| Users | Should get index if admin | Confirms that an admin user can get the users index page showing all users | Pass |
| Users | Should not get index if resident or official | Confirms that a resident or official user cannot get the users index page showing all users | Pass |
| Users | Should get new if admin | Confirms that an admin user can get the new page for creating a new user | Pass |
| Users | Should not get new if resident or official | Confirms that a resident or official user cannot get the new page for creating a new user | Pass |
| Users | Should create user | Confirms that the user count goes up by 1 after creating a new user, and that the current user is redirected to the newly created user’s show page | Pass |
| Users | Should show user if admin user | Confirms that an admin user can get another user’s show page  | Pass |
| Users | Should not show user if official or resident user | Confirms that a resident or official user cannot get another user’s show page  | Pass |
| Users | Should get edit if admin user | Confirms that an admin user can get another user’s edit page | Pass |
| Users | Should not get edit if official or resident user | Confirms that a resident or official user cannot get another user’s edit page | Pass |
| Users | Should update user | Confirms that a user is updated and the current user is redirected to the updated user’s show page | Pass |
| Resident | Should get index | Confirms that a resident user can get the resident dashboard page | Pass |
| Official | Official should go to official dashboard on login | Confirms that an official user can get the official dashboard page | Pass |
| Official | Admin should go to official dashboard on login | Confirms that an admin user can get the official dashboard page | Pass |
| Reports | Should get index | Confirms that the reports index is accessible | Pass |
| Reports | Should get new with specified categories if signed in | Confirms that a resident user can get the new reports page if a category and subcategory are specified | Pass |
| Reports | Should not get new without categories if signed in | Confirms that a resident user cannot get the new reports page if a category and subcategory are not specified | Pass |
| Reports | Should not get new if signed out | Confirms that a user cannot get the new reports page if not signed in | Pass |
| Reports | Should create report | Confirms that the report count increases after a new report is created and the user is redirected to the resident dashboard | Pass |
| Reports | Should show report | Confirms that an individual report’s show page is accessible | Pass |
| Reports | Should get edit if signed in as resident who created report | Confirms that a resident can get the edit page for a report they created | Pass |
| Reports | Should not get edit if report status not new | Confirms that a resident cannot get the edit page for a report they created which has a status other than “new” | Pass |
| Reports | Should get edit if signed in as official or admin | Confirms that an admin or official user can get the edit page for a report | Pass |
| Reports | Should not get edit if signed in as resident who did not create report | Confirms that a resident cannot get the edit page for a report they did not create | Pass |
| Reports | Should not get edit if not signed in | Confirms that a user who is not signed in cannot get the edit page for a report | Pass |
| Reports | Should update report | Confirms that a report is updated and the user is redirected to the report show page | Pass |
| Reports | Should destroy report | Confirms that the reports count decreases by 1 when a report is destroyed and the user is redirected to the reports index page | Pass |
| Home | Should get index | Confirms that the home index page is accessible | Pass |
| Themes | Should get index if admin | Confirms that an admin user can get the themes index page  | Pass |
| Themes | Should not get index if resident or official | Confirms that a resident or official user cannot get the themes index page  | Pass |
| Themes | Should allow view of new if admin (new is current theme) | Confirms that admin user can view current theme | Pass |
| Themes | Should not allow view of new if resident or official | Confirms that resident or official user cannot view current theme | Pass |
| Themes | Should not create theme | Confirms that a new theme cannot be created by an admin user | Pass |
| Themes | Should show theme if admin | Confirms that an admin user can get the show page of the theme | Pass |
| Themes | Should not show theme if resident or official | Confirms that a resident or official user cannot get the show page of the theme | Pass |
| Themes | Should get edit if admin | Confirms that an admin user can get the theme edit page | Pass |
| Themes | Should not get edit if resident or official | Confirms that a resident or official user cannot get the theme edit page | Pass |
| Themes | Should update theme | Confirms that an admin user can update the theme | Pass |
| Themes | Should not allow anyone to destroy | Confirms that no users can destroy a theme | Pass |
| Contents | Should get index if admin | Confirms that admin users have access to the contents index page | Pass |
| Contents | Should not get index if resident or official | Confirms that resident and official users do not have access to the contents index page | Pass |
| Contents | Should show content if admin | Confirms that admin users have access to the Content show page | Pass |
| Contents | Should not show content if resident or official | Confirms that resident and official users do not have access to the Content show page | Pass |
| Contents | Should get edit | Confirms that admin users can access the edit page for Content | Pass |
| Contents | Should not get edit if resident or official | Confirms that resident and official users do not have access to the edit page for Content | Pass |
| Contents | Should update content | Confirms that content can be updated by an admin user | Pass |

### Manual Testing

We also manually tested the application during the development process, as issues were completed, and after deployment. We generated sample data and created a Rake task to populate the application with users of varying roles as well as different categories of reports submitted by different users. This allowed us to experience the application as a real-world user would, and note any issues with the GUI. Guided by our user stories for iteration 1 we tested each feature, logging in as the correct user role and performing tasks as necessary. 

#### Test Account Credentials

| Role | Username | Password |
| --- | --- | --- |
| Resident | resident@email.com | password |
| Official | official@email.com | password |
| Admin | admin@email.com | password |

#### Functionality

| Feature | Test Process | User Story # | Pass/Fail |
| --- | --- | --- | --- |
| Sign up for a new resident account as an unauthenticated visitor | From homepage, click Sign Up link in nav bar. Fill out some but not all required fields and click Sign Up. Note error messages. Fill out remaining required fields, but with an incorrectly formatted zip code or phone number, then click Sign Up. Note error messages. Correct any validation errors and click Sign Up. Note redirect to resident dashboard and success message. | 7 | Pass |
| Change password for account as a resident | While logged in as a resident, click on My Account > Edit My Account in nav bar. Enter a new password under 6 characters and click Update. Note error message. Enter a new password over 6 characters and click Update. Note redirect to homepage and success message. | 8 | Pass |
| Receive password reset email as an unauthenticated user trying to reset their password from the Log In page | Sign up for a user account using an email address you have access to. Log out. Click on Log In in the nav bar. Click on “Forgot your password?”. Enter your email and click “Send me reset password instructions”. Check email and click through to the password reset page, where you can finish resetting the password. | 8 | Pass |
| Create a new account for a resident as an admin | Log in as admin. In the nav bar, click on Admin > Add User. Fill out some but not all required fields, select role Resident, and click Add User. Note error messages. Fill out remaining required fields, but with an incorrectly formatted zip code or phone number, then click Add User. Note error messages. Correct any validation errors and click Add User. Note redirect to user show page and success message. | 14 | Pass |
| Create a new account for an official as an admin | Log in as admin. In the nav bar, click on Admin > Add User. Fill out required fields and select role Official. Click Add User. Note redirect to user show page and success message. | 1 | Pass |
| Create a new account for an admin as an admin | Log in as admin. In the nav bar, click on Admin > Add User. Fill out required fields and select role Admin. Click Add User. Note redirect to user show page and success message. | 1 | Pass |
| Update an existing resident account as an admin | Log in as admin. In the nav bar, click on Admin > Manage Users. Click Edit User for the resident user you want to edit. Make updates and click Update User. Note redirect to user show page and success message. | 14 | Pass |
| Update an existing official account as an admin | Log in as admin. In the nav bar, click on Admin > Manage Users. Click Edit User for the official user you want to edit. Make updates and click Update User. Note redirect to user show page and success message. | 1 | Pass |
| Update an existing admin account as an admin | Log in as admin. In the nav bar, click on Admin > Manage Users. Click Edit User for the admin user you want to edit. Make updates and click Update User. Note redirect to user show page and success message. | 1 | Pass |
| Deactivate an existing resident account as an admin | Log in as admin. In the nav bar, click on Admin > Manage Users. Click Edit User for the resident user you want to deactivate. Un-check the box for Active and click Update User. Log out and attempt to log in as that user, noting the “Your account has been deactivated.” message.  | 14 | Pass |
| Deactivate an existing official account as an admin | Log in as admin. In the nav bar, click on Admin > Manage Users. Click Edit User for the official user you want to deactivate. Un-check the box for Active and click Update User. Log out and attempt to log in as that user, noting the “Your account has been deactivated.” message.  | 1 | Pass |
| Deactivate an existing admin account as an admin | Log in as admin. In the nav bar, click on Admin > Manage Users. Click Edit User for the admin user you want to deactivate. Un-check the box for Active and click Update User. Log out and attempt to log in as that user, noting the “Your account has been deactivated.” message.  | 1 | Pass |
| View account details for a resident as an admin | Log in as admin. In the nav bar, click on Admin > Manage Users. Click View User next to the resident user you wish to view account details for. | 14 | Pass |
| View account details for an official as an admin | Log in as admin. In the nav bar, click on Admin > Manage Users. Click View User next to the official user you wish to view account details for. | 1 | Pass |
| View account details for an admin as an admin | Log in as admin. In the nav bar, click on Admin > Manage Users. Click View User next to the admin user you wish to view account details for. | 1 | Pass |
| Sign in to an existing resident account | In the nav bar, click Log In. Enter the email and password of the resident account you wish to log into and click “Log in”. Note the “Signed in successfully.” message.  | 9 | Pass |
| Sign in to an existing official account | In the nav bar, click Log In. Enter the email and password of the official account you wish to log into and click “Log in”. Note the “Signed in successfully.” message.  |  | Pass |
| Sign in to an existing admin account | In the nav bar, click Log In. Enter the email and password of the admin account you wish to log into and click “Log in”. Note the “Signed in successfully.” message.  |  | Pass |
| Edit own account as an admin | Log in as admin. In the nav bar, click My Account > Edit My Account. Enter your current password in the Current Password field. Make updates and click Update. Note the “Your account has been updated successfully.” message. |  | Pass |
| Edit own account as an official | Log in as official. In the nav bar, click My Account > Edit My Account. Enter your current password in the Current Password field. Make updates and click Update. Note the “Your account has been updated successfully.” message. |  | Pass |
| Edit own account as a resident | Log in as resident. In the nav bar, click My Account > Edit My Account. Enter your current password in the Current Password field. Make updates and click Update. Note the “Your account has been updated successfully.” message. |  | Pass |
| Personalize the site theme colors as an admin | Log in as admin. In the nav bar, click on Admin > Manage Themes. Click on Edit and select a new theme from the select list. Click Update Theme and note that the site theme has instantly updated. Log out and log in as a different user to see that the theme change persists.  | 2 | Pass |
| Personalize the logo, homepage heading 1, and footer copyright text as an admin | Log in as admin. In the nav bar, click on Admin > Manage Content. Click Edit and add new values for Homepage heading 1, Footer copyright, and Logo image path. Click Update Content and notice that the content has instantly updated. Click edit again, and this time, remove the custom content and leave the fields blank. Click Update Content, and note that the logo, homepage h1, and footer copyright have reverted to the defaults.  | 2 | Pass |
| Mark status of a submitted complaint as an official | Log in as official. From the Officials Dashboard, find a report that you wish to mark the status of and click on its name. Click Edit. Choose a status from the select list and click Submit Report. Note the “Report was successfully updated.” message. | 3 | Pass |
| View status of all submitted complaints as an official | Log in as official. From the Officials Dashboard, view the status column of the reports table to determine an individual report’s status. | 4 | Pass |
| View details of a submitted complaint as an official | Log in as official. From the Officials Dashboard, find a report that you wish to view the details of and click on its name.  | 5 | Pass |
| Mark severity of a submitted complaint as an official | Log in as official. From the Officials Dashboard, find a report that you wish to mark the severity of and click on its name. Click Edit. Choose a severity from the select list and click Submit Report. Note the “Report was successfully updated.” message. | 6 | Pass |
| Submit new complaint as a resident | Log in as resident. From Resident Dashboard, click on a report category under Create New Report and select a subcategory. Enter some but not all required details, submit the form, and note the error message. Add all required fields but with an invalid zip code, submit the form, and note error message. Correct all errors and submit. Note the “Report was successfully created.” message, and note that the newly created report appears under My Reports. | 10 | Pass |
| View information about complaints I submitted as a resident | Log in as resident. From Resident Dashboard, click on a report name under My Reports to view information about it.  | 11 | Pass |
| View a list of all complaints as a resident | Log in as resident. In the nav bar, click on Reports to view a list of all reports. | 12 | Pass |
| View details of an individual complaint as a resident | Log in as resident. In the nav bar, click on Reports. Click on a report name to view its details. | 13 | Pass |

## Responsiveness and Browser/Device Support

| Page Type | Device | Pass/Fail |
| --- | --- | --- |
| Home | Firefox Mac | Pass |
|  | Edge Windows | Pass |
|  | Chrome Windows | Pass |
|  | iPhone 13 Safari | Pass |
|  | Google Pixel 6 Chrome | Pass |
| Reports Table | Firefox Mac | Pass |
|  | Edge Windows | Pass |
|  | Chrome Windows | Pass |
|  | iPhone 13 Safari | Pass |
|  | Google Pixel 6 Chrome | Pass |
| Form | Firefox Mac | Pass |
|  | Edge Windows | Pass |
|  | Chrome Windows | Pass |
|  | iPhone 13 Safari | Pass |
|  | Google Pixel 6 Chrome | Pass |

## Production URL
[http://www.reportit.tech/](http://www.reportit.tech/)

## Iteration 2 Goal & User Stories

Our goal for iteration 2 is to implement user stories 15-29. At the end of the iteration, the app's base functionality will be extended to include new features for admins, officials, and residents. Admins will be able to deactivate reports, as well as add, edit, and deactivate report categories and subcategories. Officials will be able to add information to reports for official use, flag reports for removal, and search for specific reports. Residents will be able to upload a photo to their report, deactivate a report they've submitted, search for reports, and choose to show or hide their identifying information to city officials. 

| ID | User Story |
| --- | --- |
| 15 | As an admin, I want to deactivate reports that violate content or behavior policies so the site can remain free of spam and abuse (keep as record or log of offenders).|
| 16 | As an admin, I want to deactivate reports that fall outside of municipal area so that only relevant complaints are assessed/tracked.|
| 17 | As a city official, I want to reply to a reports so that other officials have additional information about a submitted issue.|
| 18 | As a city official, I want to flag reports for removal by admin that are outside the municipal area or violate policy.|
| 19 | As a city official, I want to search for reports by location so I can see issues in a specific area.|
| 20 | As a city official, I want to search for reports by category so I can see the types of issues I'm looking for.|
| 21 | As a city official, I want to search for reports by incident number so I can view a specific report.|
| 22 | As a resident, I want to upload a photo with a new report to give city officials a better understanding of the issue and its location.|
| 23 | As a resident, I want to delete/deactivate a report that I have submitted so that the city no longer addresses it.|
| 24 | As a resident, I want to search for reports by location so I can see issues in a specific area.|
| 25 | As a resident, I want to search for reports by category so I can see the types of issues I'm interested in.|
| 26 | As a resident, I want to search for reports by incident number so I can view a specific report.|
| 27 | As a resident, I want to choose to hide my identifying information from city officials when submitting a report so that I can remain anonymous.|
| 28 | As an admin, I want to add/edit/deactivate report categories so that users can report new kinds of issues as the community's needs evolve, and stop seeing issue categories that are no longer relevant.|
| 29 | As an admin, I want to add/edit/deactivate report subcategories so that as new categories of issues come up, the site allows users to accurately label them with the appropriate subcategory.|