## Summary of Completed Items by User Story

| User Story | Summary |
| --- | --- |
| As an admin, I want to generate reports of submitted issues, including the total submitted by week/month and other KPIs so I can provide information to city leadership. | The admin (role = 2 on user profile) has access to "View KPI Dashboard" in the navigation bar of the application. Admins can search and clear reports for all time or by a date range to see graphs and totals for: Total Number of Reports Submitted, Number of Reports By Status, Number of Reports By Severity, Number of Reports By Category, Number of Reports By Zip Code, Number of Deactivated Reports, Number of Resident Account Signups, and Number of Deactivated Resident Accounts |
| As an admin, I want to upload a new site logo file so that I can keep the site logo up to date without needing to host files externally. | The admin has access to "Manage Settings" in the navigation bar of the application. Admins can upload a new logo image to replace the current default logo, and there is a note that images with dimensions of 400px wide by 150px high will work best. If the admin wants to return back to the default logo, there is an option to "Remove Image". This action will restore the logo to the default ReportIt logo. |
| As an admin, I want to view a list of all reports a resident has submitted so I can moderate the site effectively. | The admin has access to "Manage Users" in the navigation bar of the application. On this page, the admin can locate the user and click on "View Reports by User" to see a list of all reports submitted by the user.  |
| As an admin, I want to be able to restrict users from creating reports anonymously to prevent excessive spam. | The admin has access to "Manage Settings" in the navigation bar. Once they click on "Edit", they will see a toggle that allows them to enable or disable anonymous report submission. There is also a note cautioning the admin that, when enabled, reports submitted anonymously cannot be traced back to the user who posted them. |
| As a city official, I want to view a list of all reports a resident has submitted so I can consider past reporting behavior when determining report severity. | City officials have access to "Users" in the navigation bar of the application. On this page, the official can locate the user and click on "View Reports by User" to see a list of all reports submitted by the user. |
| As a resident, I want to add reports submitted by other residents to a list so I can follow them in my resident portal. | All logged-in residents have access to "Reports" in the navigation bar of the application. They can perform a search within the reports listed, and click on the "Report Type" to see the report. On the report details page, there is a "Follow" button, allowing the user to add the report to their "Followed Reports" list. The "Followed Reports" page is also accessible via the navigation bar of the application. If the user wishes to stop following, there is an "Unfollow" button on the report, which will remove the report from their followed list. |
| As a resident, I want to view information about the reports I am following (date, description, optional location) and their status in the resident portal so I can stay informed on issues I care about. | All logged-in residents have access to "Followed Reports" in the navigation bar of the application. They can look through the reports listed and click on the "Report Type" and view the details of the report, including description and location. |
| As a resident, I want to confirm a report submitted by another user so that city officials are aware that multiple residents want an issue addressed. | All logged-in residents can click on a report and see a "Confirm" button, allowing the user to confirm the report is valid. On click, the user will see a message confiming the report was confirmed, and the count on "Number of Report Confirmations" increments by one. |
| As a resident, I want to view the location of a report on a map when an address is provided so I can better visualize the location being referenced. | All users have access to "Reports" in the navigation bar of the application. The reports page allows users to search for reports, click on the "Report Type" and see a Google map of the location, if the address was provided. |
| As a resident, I want to be able to provide site feedback and suggest new features to improve the site. | All logged-in residents have access to "Feedback" in the navigation bar. The feedback form allows users to log a compliment, suggestion, technical issue, or complaint about the site, so inform new users stories, help moderate privacy or abuse concerns, submit complaints about the site, or log technical complaints (some of which may require contacting the user). |
| As a resident, I want to be able to clear all of my report search history to see all reports again. | All users have access to the "Reports" in the navigation bar. The "Reports" page contains a search that includes a "Clear" button, so the user can clear out their recent search history and restore the original reports listings. |
| As a resident, I want to be able to search all reports created by a date range. | All residents (regardless of log-in status) have access to the "Reports" in the navigation bar. The "Reports" page contains a radio button to choose between searching attributes or searching via a date range. If the resident clicks into the start and end dates, a month date picker appears, and they can select the correct start and end date. Both dates must be present for the search to return 0+ results. |
| As an official, I want to be able to search all reports created by a date range on the dashboard. | Officials have access to "Officials Dashboard" in the navigation bar. The "Officials Dashboard" page contains a radio button to choose between searching attributes or searching via a date range. If the official clicks into the start and end dates, a month date picker appears, and they can select the correct start and end date. Both dates must be present for the search to return 0+ results. |
| As an admin, I want to be able to search all flagged and deactivated reports created by a date range. | The admin (role = 2 on user profile) has access to "View Deactivated Reports" and "View Flagged Reports" in the navigation bar of the application. Both pages contains a radio button to choose between searching attributes or searching via a date range. If the admin clicks into the start and end dates, a month date picker appears, and they can select the correct start and end date. Both dates must be present for the search to return 0+ results. |
| As an admin, I want to be able to clear all search history to see all flagged and deactivated reports again. | The admin (role = 2 on user profile) has access to "View Deactivated Reports" and "View Flagged Reports" in the navigation bar of the application. Both pages contain a search that includes a "Clear" button, so the admin can clear out their recent search history and restore the original deactivated or flagged reports listings. |

## ReportIt Iteration 3 Test Report

### Unit Testing

We continued using Rails’ built-in unit testing framework to automate model and controller tests. We added and updated test fixtures to provide example data for our test cases. Our model tests ensure that all custom methods and Active Record validations work as expected. Our controller tests ensure that users are routed properly depending on their login status and role, users have appropriate CRUD permissions based on their role, and CRUD operations on users, reports, settings, themes, categories, subcategories, feedback, and comments work as expected and allowed.

#### Model

| Model | Test Case | Description | Pass/Fail | New/Updated for Iteration 3? |
| --- | --- | --- | --- | --- |
| User | Should return true for user one active_for_authentication? | Confirms that the active_for_authentication? overridden superclass method returns true for an active user | Pass |  |
| User | Should return false for user four active_for_authentication? | Confirms that the active_for_authentication? overridden superclass method returns false for an inactive user | Pass |  |
| User | Should return true for user one is_resident? | Confirms that the is_resident? method returns true for a user with role set to resident  | Pass |  |
| User | Should return false for user one is_admin? | Confirms that the is_admin? method returns false for a user with role set to resident  | Pass |  |
| User | Should return false for user one is_official? | Confirms that the is_official? method returns false for a user with role set to resident  | Pass |  |
| User | Should return true for user two is_official? | Confirms that the is_official? method returns true for a user with role set to official | Pass |  |
| User | Should return false for user two is_admin? | Confirms that the is_admin? method returns false for a user with role set to official  | Pass |  |
| User | Should return false for user two is_resident? | Confirms that the is_resident? method returns false for a user with role set to official  | Pass |  |
| User | Should return true for user three is_admin? | Confirms that the is_admin? method returns true for a user with role set to admin  | Pass |  |
| User | Should return false for user three is_official? | Confirms that the is_official? method returns false for a user with role set to admin | Pass |  |
| User | Should return false for user three is_resident? | Confirms that the is_resident? method returns false for a user with role set to admin  | Pass |  |
| User | Should return false for user four is_active? | Confirms that the is_active? method returns false for an inactive user | Pass |  |
| User | Should return true for user three is_active? | Confirms that the is_active? method returns true for an active user | Pass |  |
| User | User attributes cannot be empty | Confirms that a new user cannot be created without required attributes present | Pass |  |
| User | User should not be created if zip, phone, and username do not pass validation | Confirms that a new user cannot be created if fields with special validation requirements (aside from presence) are invalid | Pass |  |
| User | User should be created if zip, phone, and username pass validation and all required fields are present | Confirms that a new user is created if all required fields are present and valid | Pass |  |
| User | User should not be created if email or username are already registered to another user | Confirms that a new user is not created if the username or email matches an existing account | Pass |  |
| User | Should verify if a user has followed a report | Confirms that has_followed? method returns false for a report they are not following and true for one that they are following. | Pass | New |
| User | Should follow a report | Confirms that a user’s followed_reports count goes up by one after following a specific report. | Pass | New |
| User | Should unfollow a report | Confirms that a user’s followed_reports count goes down by one after unfollowing a specific report. | Pass | New |
| User | Should verify if a user has confirmed a report | Asserts that has_confirmed? method returns false for a user who has not confirmed a specific report and true for one who has. | Pass | New |
| User | Should confirm a report | Asserts that a user’s confirmation count goes up by one after confirming a report.  | Pass | New |
| User | Should not confirm a report if user has already confirmed that report | Asserts that a user’s confirmation count does not go up after confirming a report that they have already confirmed. | Pass | New |
| User | Should not confirm a report if user created that report | Asserts that a user’s confirmation count does not go up after confirming a report that they submitted. | Pass | New |
| User | Search returns a single user | Asserts that a search by username returns a single user | Pass | New |
| User | Search returns multiple users | Asserts that a search by last name where more than one user with that name exists returns more than one user | Pass | New |
| User | Search returns no user | Asserts that a search by a username that does not exist does not return any users | Pass | New |
| User | Search returns all users if no search parameters specified | Asserts that a search with no parameters returns all users | Pass | New |
| User | Search finds users by username | Asserts that a specific user is returned when searched for by username | Pass | New |
| User | Search finds users by first name | Asserts that a specific user is returned when searched by first name | Pass | New |
| User | Search finds users by last name | Asserts that a specific user is returned when searched by last name | Pass | New |
| User | Search finds users by first and last name | Asserts that a specific user is returned when searched by first and last name | Pass | New |
| Report | Report attributes cannot be empty | Confirms that a new report cannot be created without required attributes present | Pass |  |
| Report | Report should not be created if attributes are over maximum characters allowed | Confirms that a new report cannot be created if fields with maximum length validation requirements are invalid | Pass |  |
| Report | Report should not be created if zip has invalid format | Confirms that a new report cannot be created if zip code field validation requirements are not met | Pass |  |
| Report | Report should be created if fields pass validation and required fields present | Confirms that a new report is created if all required fields are present and valid | Pass |  |
| Report | Should return true for report1 is_active? | Confirms that a report with active_status “active” returns true for is_active? method | Pass |  |
| Report | Should return false for report2 with active_status 'spam' is_active? | Confirms that a report with active_status “spam” returns false for is_active? method | Pass |  |
| Report | Should return false for report3 with active_status 'abuse' is_active? | Confirms that a report with active_status “abuse” returns false for is_active? method | Pass |  |
| Report | Should return false for report4 with active_status 'outside_area' is_active? | Confirms that a report with active_status “outside_area” returns false for is_active? method | Pass |  |
| Report | Report should be created with valid image content type | Confirms that a report is created when an image of the correct file type and size is attached | Pass |  |
| Report | Report should not be created with invalid image content type | Confirms that a report is not created when an image of the incorrect file type and size is attached | Pass |  |
| Report | Search returns a single report | Confirms that a search with one match returns a single result | Pass |  |
| Report | Search returns multiple reports | Confirms that a search with multiple matches returns multiple results | Pass |  |
| Report | Search returns no report | Confirms that a search with no matches returns no results | Pass |  |
| Report | Search returns all reports if no search parameters specified | Confirms that a search with no parameters returns all results | Pass |  |
| Report | Search finds reports by incident number | Confirms that a search by valid incident number finds the correct report | Pass |  |
| Report  | Search finds no reports for invalid incident numbers | Confirms that a search by invalid incident number finds no report | Pass |  |
| Report | Search finds reports by address | Confirms that a search by a full address that there is a report for returns said report | Pass |  |
| Report | Search finds reports by partial address | Confirms that a search by a partial address that there is a report for returns said report | Pass |  |
| Report | Search finds reports by city | Confirms that a search by a city that there is a report (or reports) for returns said report(s) | Pass |  |
| Report | Search finds reports by state | Confirms that a search by state returns the number of reports that are associated with that state | Pass |  |
| Report | Search finds reports by zip | Confirms that a search by zip returns the number of reports that are associated with that zip | Pass |  |
| Report | Search finds reports by description | Confirms that a search by full description returns the number of reports that are associated with that description | Pass |  |
| Report | Search finds reports by partial description | Confirms that a search by partial description returns the number of reports that are associated with that description | Pass |  |
| Report | Search finds reports by category | Confirms that a search by category returns the number of reports that are associated with that category | Pass |  |
| Report | Search finds reports by subcategory | Confirms that a search by subcategory returns the number of reports that are associated with that subcategory | Pass |  |
| Report | Search finds reports by status | Confirms that a search by status returns the number of reports that are associated with that status | Pass |  |
| Report | Search finds reports by severity | Confirms that a search by severity returns the number of reports that are associated with that severity | Pass |  |
| Report | Should generate latitude and longitude using location after validation | Confirms that a longitude and latitude are generated for a report after validation. | Pass | New |
| Report | Should not generate latitude and longitude if report is invalid | Confirms that a longitude and latitude are not generated for a report after failing validation. | Pass | New |
| Category | Should get three categories when getting active categories | Confirms that all categories with active: true are returned when get_active_categories is called | Pass |  |
| Category | Should not create category if name is empty | Confirms that a category is not created if the category name is not provided | Pass |  |
| Subcategory | Should get three subcategories when getting all active subcategories | Confirms that all subcategories with active: true are returned when get_active_subcategories is called | Pass |  |
| Subcategory | Should get 'Pothole complaint' and 'Road hazard complaint' but not 'General road complaint' when getting subcategories by category 'Transportation and streets’ | Confirms that all subcategories with a given parent category with active: true are returned when get_active_subcategories_by_category(category) is called | Pass |  |
| Subcategory | Should get empty array when getting subcategories by category that does not have any subcategories | Confirms that no subcategories are returned when get_active_subcategories_by_category(category) is called with a category that has no subcategories | Pass |  |
| Subcategory | Should not create subcategory if description is invalid length | Confirms that a subcategory is not created if the description is not the right length | Pass |  |
| Subcategory | Should not create subcategory if name is empty | Confirms that a subcategory is not created if the name is not present | Pass |  |
| Setting | Setting should be created with valid image content type | Confirms that a setting is created with a valid image type. | Pass | New |
| Setting | Setting should not be created with invalid image content type | Confirms that a setting is not created with an invalid image type. | Pass | New |
| Comment | Comment attributes cannot be empty | Confirms that a comment can’t be created iff required attributes are empty | Pass | New |
| Comment | Comment should not create if over 200 | Confirms that a comment cannot be created if it is too long | Pass | New |
| Feedback | Feedback attributes cannot be empty | Confirms that feedback cannot be created if required attributes are empty | Pass | New |
| Feedback | Feedback should not create if feedback comment over 200 | Confirms that feedback cannot be created if the comment is too long | Pass | New |
| Feedback | Feedback should be created if required fields present | Confirms that feedback can be created if required fields are present | Pass | New |
| Feedback | Should return true if feedback_1 is_active? | Confirms that is_active? method returns true for an active feedback | Pass | New |
| Feedback | Should return false for feedback_5 with active_status 'spam' is_active? | Confirms that is_active? method returns false for an inactive (spam) feedback | Pass | New |
| Feedback | Should return false for feedback_6 with active_status 'abuse' is_active? | Confirms that is_active? method returns false for an inactive (abuse) feedback | Pass | New |
| Feedback | Search returns a single feedback | Confirms that a search with one match returns a single feedback | Pass | New |
| Feedback | Search returns multiple feedbacks | Confirms that a search with two matches returns 2 feedback items | Pass | New |
| Feedback | Search returns no feedback | Confirms that a search with no matches returns no results | Pass | New |
| Feedback | Search returns all feedbacks if no search parameters specified | Confirms that the full list of feedback is returned if no search parameters are provided | Pass | New |
| Feedback | Search finds feedbacks by number | Confirms that a search by feedback ID number returns a single matching feedback | Pass | New |
| Feedback | Search finds no feedbacks for invalid numbers | Confirms that a search by feedback ID number with an invalid number returns no results | Pass | New |
| Feedback | Search finds feedbacks by username | Confirms that search by username returns feedback by that user | Pass | New |
| Feedback | Search finds feedbacks by category | Confirms that search by category returns feedback in that category | Pass | New |
| Feedback | Search finds feedbacks by comment | Confirms that search by comment text returns feedback in that category | Pass | New |
| Feedback | Search finds feedbacks by status | Confirms that search by status returns feedback with that status | Pass | New |

#### Controller

| Controller | Test Case | Description | Pass/Fail | New/Updated for Iteration 3? |
| --- | --- | --- | --- | --- |
| Users | Should get index if admin or official | Confirms that an admin or official user can get the users index page showing all users | Pass | Updated |
| Users | Should not get index if resident | Confirms that a resident user cannot get the users index page showing all users | Pass | Updated |
| Users | Should get new if admin | Confirms that an admin user can get the new page for creating a new user | Pass |  |
| Users | Should not get new if resident or official | Confirms that a resident or official user cannot get the new page for creating a new user | Pass |  |
| Users | Should create user | Confirms that the user count goes up by 1 after creating a new user, and that the current user is redirected to the newly created user’s show page | Pass |  |
| Users | Should show user if admin or official user | Confirms that an admin or official user can get another user’s show page  | Pass | Updated |
| Users | Should not show user if resident user | Confirms that a resident or official user cannot get another user’s show page  | Pass | Updated |
| Users | Should not show user if invalid ID passed | Confirms that a user is rerouted if they attempt to access an invalid user page | Pass | New |
| Users | Should get edit if admin user | Confirms that an admin user can get another user’s edit page | Pass |  |
| Users | Should not get edit if admin user and invalid user id passed | Confirms that an admin user cannot get an invalid user’s edit page | Pass | New |
| Users | Should not get edit if official or resident user | Confirms that a resident or official user cannot get another user’s edit page | Pass |  |
| Users | Should update user | Confirms that a user is updated and the current user is redirected to the updated user’s show page | Pass |  |
| Users | Should populate deactivated_at date when user is deactivated | Confirms that a deactivated_at date is set when a user is updated with an active_status other than “active” | Pass | New |
| Users | Should show nil for deactivated_at when user is active | Confirms that deactivated_at is set to nil when a user is updated with an active_status of “active” | Pass | New |
| Users | Should return record on username search | Confirms that a search for username returns a record if there is a match | Pass | New |
| Users | Should return record on name search | Confirms that a search for name returns a record if there is a match | Pass | New |
| Users | Should return no records on search where none exist | Confirms that a search with no matches does not return any records | Pass | New |
| Users | Should show all users on 'clear' button click | Confirms that the Clear button clears the previous search and shows all records | Pass | New |
| Resident | Should get index | Confirms that a resident user can get the resident dashboard page | Pass |  |
| Official | Official should see status on edit of report | Confirms that an official can see status when editing a report | Pass |  |
| Official | Official should see severity on edit of report | Confirms that an official can see severity when editing a report | Pass |  |
| Official | Admin should see status on edit of report | Confirms that an admin can see status when editing a report | Pass |  |
| Official | Admin should see severity on edit of report | Confirms that an admin can see severity when editing a report | Pass |  |
| Official | Resident and unauthenticated users should see incident number on report show | Confirms that a resident and authenticated user can see incident number on report Show page | Pass | Updated |
| Official | Official should see incident number on report show | Confirms that an official does see incident number on report Show page | Pass |  |
| Official | Admin should see incident number on report show | Confirms that an admin does see incident number on report Show page | Pass |  |
| Official | Resident should see incident number on report edit | Confirms that a resident can see incident number on report Edit page | Pass | Updated |
| Official | Official should see incident number on report edit | Confirms that an official does see incident number on report Edit page | Pass |  |
| Official | Admin should see incident number on report edit | Confirms that an admin does see incident number on report Edit page | Pass |  |
| Official | Should return record on incident search | Confirms that a report is returned when searching by incident number  | Pass |  |
| Official | Should return record on status search | Confirms that a report is returned when searching by status  | Pass |  |
| Official | Should return record on severity search | Confirms that a report is returned when searching by severity  | Pass |  |
| Official | Should return record on address search | Confirms that a report is returned when searching by address  | Pass |  |
| Official | Should return record on city search | Confirms that a report is returned when searching by city  | Pass |  |
| Official | Should return record on state search | Confirms that a report is returned when searching by state  | Pass |  |
| Official | Should return record on zip search | Confirms that a report is returned when searching by zip  | Pass |  |
| Official | Should return record on description search | Confirms that a report is returned when searching by description  | Pass |  |
| Official | Should return no records on search where none exist | Confirms that no reports are returned when a search with no matches is performed | Pass |  |
| Official | Should return record on start end date search | Confirms that a report is returned when searching by date | Pass | New |
| Official | Should not return record on future start end date search | Confirms that no reports are returned when searching by future dates | Pass | New |
| Official | Should clear attribute search and show all reports | Confirms that the attribute search is cleared and all reports show upon clicking the Clear button. | Pass | New |
| Reports | Should get index | Confirms that the reports index is accessible | Pass |  |
| Reports | Should get new with specified categories if signed in | Confirms that a resident user can get the new reports page if a category and subcategory are specified | Pass |  |
| Reports | Should not get new with fake categories if signed in | Confirms that a resident user cannot get the new reports page if an invalid category and subcategory are specified | Pass |  |
| Reports | Should not get new without categories if signed in | Confirms that a resident user cannot get the new reports page if a category and subcategory are not specified | Pass |  |
| Reports | Should not get new if signed out | Confirms that a user cannot get the new reports page if not signed in | Pass |  |
| Reports | Should create report with resident information | Confirms that the report count increases after a new report is created with resident information associated and the user is redirected to the resident dashboard | Pass |  |
| Reports | Should create report without resident information | Confirms that the report count increases after a new report is created without resident information associated and the user is redirected to the resident dashboard | Pass |  |
| Reports | Should show active report for all user roles | Confirms that the report Show page for an active report is accessible for all user roles | Pass |  |
| Reports | Should show inactive report for admin user | Confirms that the report Show page for an inactive report is accessible for admin users | Pass |  |
| Reports | Should not show inactive report for official or resident user | Confirms that the report Show page for an inactive report is not accessible for official or resident users | Pass |  |
| Reports | Should get edit if signed in as resident who created report | Confirms that a resident can get the edit page for a report they created | Pass |  |
| Reports | Should not get edit if report status not new | Confirms that a resident cannot get the edit page for a report they created which has a status other than “new” | Pass |  |
| Reports | Should get edit if signed in as official or admin | Confirms that an admin or official user can get the edit page for a report | Pass |  |
| Reports | Should not get edit if signed in as resident who did not create report | Confirms that a resident cannot get the edit page for a report they did not create | Pass |  |
| Reports | Should not get edit if not signed in | Confirms that a user who is not signed in cannot get the edit page for a report | Pass |  |
| Reports | Should update report | Confirms that a report is updated and the user is redirected to the report show page | Pass |  |
| Reports | Should update report active_status as admin | Confirms that an admin can update the report’s active status | Pass |  |
| Reports | Should populate deactivated_at date when report is updated to any active_status other than 'active' | Confirms that a report’s deactivated_at date is set when a report is updated to any active_status other than ‘active’ | Pass | New |
| Reports | Should show nil for deactivated_at date when report is updated to active_status 'active' | Confirms that a report’s deactivated_at  is set to nil when a report is updated to active_status  ‘active’ | Pass | New |
| Reports | Should destroy report | Confirms that the reports count decreases by 1 when a report is destroyed and the user is redirected to the reports index page | Pass |  |
| Reports | Should delete image from report | Confirms that an image can be deleted from a report | Pass |  |
| Reports | Should return record on incident search | Confirms that a record is returned on search by incident number | Pass | New |
| Reports | Should return record on category search | Confirms that a record is returned on search by category | Pass | New |
| Reports | Should return record on address search | Confirms that a record is returned on search by address | Pass | New |
| Reports | Should return record on city search | Confirms that a record is returned on search by city | Pass | New |
| Reports | Should return record on state search | Confirms that a record is returned on search by state | Pass | New |
| Reports | Should return record on zip search | Confirms that a record is returned on search by zip | Pass | New |
| Reports | Should return record on description search | Confirms that a record is returned on search by description | Pass | New |
| Reports | Should return record on start end date search | Confirms that a record is returned on search by date | Pass | New |
| Reports | Should not return record on future start end date search | Confirms that no records are returned on search by future date | Pass | New |
| Reports | Should clear attribute search and show all reports | Confirms that attribute search is cleared and all reports are shown upon clicking Clear button. | Pass | New |
| Reports | Should not show report for any user if invalid report id passed | Confirms that no user can access a report show page if an invalid report ID is passed in. | Pass | New |
| Reports | Should not get edit for any logged in user if invalid report id passed | Confirms that no logged in user can access report edit page if an invalid report ID is passed in | Pass | New |
| Home | Admin should go to homepage on login | Confirms that an admin user is directed to the homepage on login | Pass |  |
| Home | Official should go to homepage on login | Confirms that an official user is directed to the homepage on login | Pass | New |
| Home | Resident should go to homepage on login | Confirms that a resident user is directed to the homepage on login | Pass | New |
| Home | Should get index | Confirms that the home index page is accessible | Pass |  |
| Themes | Should get index if admin | Confirms that an admin user can get the themes index page  | Pass |  |
| Themes | Should not get index if resident or official | Confirms that a resident or official user cannot get the themes index page  | Pass |  |
| Themes | Should allow view of new if admin (new is current theme) | Confirms that admin user can view current theme | Pass |  |
| Themes | Should not allow view of new if resident or official | Confirms that resident or official user cannot view current theme | Pass |  |
| Themes | Should not create theme | Confirms that a new theme cannot be created by an admin user | Pass |  |
| Themes | Should show theme if admin | Confirms that an admin user can get the show page of the theme | Pass |  |
| Themes | Should not show theme if resident or official | Confirms that a resident or official user cannot get the show page of the theme | Pass |  |
| Themes | Should get edit if admin | Confirms that an admin user can get the theme edit page | Pass |  |
| Themes | Should not get edit if resident or official | Confirms that a resident or official user cannot get the theme edit page | Pass |  |
| Themes | Should update theme | Confirms that an admin user can update the theme | Pass |  |
| Themes | Should not allow anyone to destroy | Confirms that no users can destroy a theme | Pass |  |
| Settings | Should get index if admin | Confirms that admin users have access to the settings index page | Pass | Updated |
| Settings | Should not get index if resident or official | Confirms that resident and official users do not have access to the settings index page | Pass | Updated |
| Settings | Should show setting if admin | Confirms that admin users have access to the Setting show page | Pass | Updated |
| Settings | Should not show setting if resident or official | Confirms that resident and official users do not have access to the Setting show page | Pass | Updated |
| Settings | Should get edit | Confirms that admin users can access the edit page for Setting | Pass | Updated |
| Settings | Should not get edit if resident or official | Confirms that resident and official users do not have access to the edit page for Setting | Pass | Updated |
| Settings | Should update setting | Confirms that setting can be updated by an admin user | Pass | Updated |
| Settings | Should attach image to setting | Confirms that an image can be attached to a setting | Pass | New |
| Settings | Should delete image from setting | Confirms that an image can be deleted from a setting | Pass | New |
| Settings | Should not show 'Allow Anonymous Report Submission' option to Resident after setting allow_anonymous_reports to false | Confirms that setting allow_anonymous_reports to false in Settings hides the option for residents to submit anonymously | Pass | New |
| Settings | Should show 'Allow Anonymous Report Submission' option to Resident after setting allow_anonymous_reports to true | Confirms that setting allow_anonymous_reports to true in Settings shows the option for residents to submit anonymously | Pass | New |
| Categories | Should get index if admin | Confirms that the categories index is accessible by admin | Pass |  |
| Categories | Should not get index if official, resident, or unauthenticated | Confirms that the categories index is not accessible by resident, official, or unauthenticated user | Pass |  |
| Categories | Should get new if admin | Confirms that the categories new page is accessible by admin | Pass |  |
| Categories | Should not get new if official, resident, or unauthenticated | Confirms that the categories new page is not accessible by any role except admin | Pass |  |
| Categories | Should create category | Confirms that a category can be created | Pass |  |
| Categories | Should show category if admin | Confirms that an admin user can see the category show page | Pass |  |
| Categories | Should not show category if official, resident, or unauthenticated | Confirms that the categories show page is not accessible by resident, official, or unauthenticated user | Pass |  |
| Categories | Should get edit if admin | Confirms that an admin user can see the category edit page | Pass |  |
| Categories | Should not get edit if official, resident, or unauthenticated | Confirms that the categories edit page is not accessible by resident, official, or unauthenticated user | Pass |  |
| Categories | Should update category | Confirms that a category can be updated | Pass |  |
| Categories | Should not show category if admin user and invalid subcategory id passed | Confirms that category show page is not accessible by admin if invalid subcategory ID is passed in | Pass | New |
| Categories | Should not get edit if admin user and invalid category id passed | Confirms that category edit page is not accessible by admin if invalid subcategory ID is passed in | Pass | New |
| Subcategories | Should get index if admin | Confirms that the subcategories index is accessible by admin | Pass |  |
| Subcategories | Should not get index if official, resident, or unauthenticated | Confirms that the categories index is not accessible by resident, official, or unauthenticated user | Pass |  |
| Subcategories | Should get new if admin | Confirms that the subcategories new page is accessible by admin | Pass |  |
| Subcategories | Should not get new if official, resident, or unauthenticated | Confirms that the subcategories new page is not accessible by resident, official, or unauthenticated user | Pass |  |
| Subcategories | Should create subcategory | Confirms that a subcategory can be created | Pass |  |
| Subcategories | Should show subcategory if admin | Confirms that an admin user can see the subcategory show page | Pass |  |
| Subcategories | Should not show subcategory if official, resident, or unauthenticated | Confirms that the subcategories show page is not accessible by resident, official, or unauthenticated user | Pass |  |
| Subcategories | Should get edit if admin | Confirms that an admin user can see the subcategory edit page | Pass |  |
| Subcategories | Should not get edit if official, resident, or unauthenticated | Confirms that the subcategories edit page is not accessible by resident, official, or unauthenticated user | Pass |  |
| Subcategories | Should update subcategory | Confirms that a subcategory can be updated | Pass |  |
| Subcategories | Should not show subcategory if admin user and invalid subcategory id passed | Confirms that subcategory show page is not accessible by admin if invalid subcategory ID is passed in | Pass | New |
| Subcategories | Should not get edit if admin user and invalid subcategory id passed | Confirms that subcategory edit page is not accessible by admin if invalid subcategory ID is passed in | Pass | New |
| Comments | Should not get index for any role | Confirms that the comments index is not accessible for any user | Pass |  |
| Comments | Should not get new comment for resident | Confirms that a resident cannot get the new page for comments | Pass |  |
| Comments | Should create new comment for official or admin | Confirms that an admin or official can create a new comment | Pass |  |
| Comments | Should not show comment for resident | Confirms that a resident cannot see a comment | Pass |  |
| Comments | Should show comment for admin or official | Confirms that an admin or official can see a comment | Pass |  |
| Comments | Should not get edit comment for resident | Confirms that a resident cannot get edit page for comments | Pass |  |
| Comments | Should get submit, edit and show updated comment for official | Confirms that an official can see comments on a report, add comment to report, update comment on report | Pass |  |
| Comments | Should get submit, edit and show updated comment for admin | Confirms that an admin can see comments on a report, add comment to report, update comment on report | Pass |  |
| Comments | Should not get delete comment for resident | Confirms that resident cannot delete comment | Pass |  |
| Comments | Should destroy comment for admin | Confirms that admin can destroy comment | Pass |  |
| Comments | Should destroy comment for official | Confirms that official can destroy comment | Pass |  |
| Deactivated Reports | Admin user should get deactivated-reports | Confirms that admin user can access deactivated reports page | Pass |  |
| Deactivated Reports | Official, resident, and unauthenticated users should not get deactivated-reports | Confirms that official, resident, and unauthenticated users cannot access deactivated reports page | Pass |  |
| Deactivated Reports | Official and resident users should not get deactivated-reports | Confirms that resident and official user cannot access deactivated reports page | Pass |  |
| Deactivated Reports | Should return record on incident search | Confirms that search by incident number returns matching report | Pass |  |
| Deactivated Reports | Should return record on address search | Confirms that search by address returns matching report(s) | Pass |  |
| Deactivated Reports | Should return record on city search | Confirms that search by city returns matching report(s) | Pass |  |
| Deactivated Reports | Should return record on state search | Confirms that search by state returns matching report(s) | Pass |  |
| Deactivated Reports | Should return record on zip search | Confirms that search by zip returns matching report(s) | Pass |  |
| Deactivated Reports | Should return record on description search | Confirms that search by description returns matching report(s) | Pass |  |
| Deactivated Reports | Should return no records on search where none exist | Confirms that search with no matches returns no reports | Pass |  |
| Deactivated Reports | Should return record on start end date search | Confirms that record is returned when searching by date | Pass | New |
| Deactivated Reports | Should return error for invalid search dates | Confirms that error is shown for invalid search dates | Pass | New |
| Deactivated Reports | Should clear attribute search and show all reports | Confirms that attribute search is cleared and all reports show upon Clear button click. | Pass | New |
| Flagged Reports | Admin user should get flagged-reports | Confirms that admin user can access flagged reports page | Pass |  |
| Flagged Reports | Official, resident, and unauthenticated users should not get flagged-reports | Confirms that resident and official user cannot access flagged reports page | Pass |  |
| Flagged Reports | Should return record on incident search | Confirms that search by incident number returns matching report | Pass |  |
| Flagged Reports | Should return record on address search | Confirms that search by address returns matching report(s) | Pass |  |
| Flagged Reports | Should return record on city search | Confirms that search by city returns matching report(s) | Pass |  |
| Flagged Reports | Should return record on state search | Confirms that search by state returns matching report(s) | Pass |  |
| Flagged Reports | Should return record on zip search | Confirms that search by zip returns matching report(s) | Pass |  |
| Flagged Reports | Should return record on description search | Confirms that search by description returns matching report(s) | Pass |  |
| Flagged Reports | Should return no records on search where none exist | Confirms that search with no matches returns no reports | Pass |  |
| Flagged Reports | Should return record on start end date search | Confirms that record is returned when searching by date | Pass | New |
| Flagged Reports | Should return error for invalid search dates | Confirms that error is shown for invalid search dates | Pass | New |
| Flagged Reports | Should clear attribute search and show all reports | Confirms that attribute search is cleared and all reports show upon Clear button click. | Pass | New |
| Followed Reports | Resident user should get followed reports | Confirms that a resident user can access the followed reports index page | Pass | New |
| Followed Reports | Official, admin, and unauthenticated users should not get followed reports | Confirms that Official, Admin, and Unauthenticated users cannot get the followed reports index page. | Pass | New |
| KPI Dashboard | Admin user should get kpi-dashboard | Confirms that an admin user can get the KPI Dashboard page | Pass | New |
| KPI Dashboard | Official, resident, and unauthenticated users should not get kpi-dashboard | Confirms that Official, Resident, and Unauthenticated users cannot reach the KPI Dashboard page | Pass | New |
| KPI Dashboard | Should show charts on 'choose dates' button click when start and end date are provided and reports exist for range | Confirms that charts are displayed when dates are chosen and reports exist for date range. | Pass | New |
| KPI Dashboard | Should show charts on 'choose dates' button click when start and end date are equal and reports exist for range | Confirms that charts are displayed when equal dates are chosen and reports exist for date range. | Pass | New |
| KPI Dashboard | Should show charts on 'view all time' button click when start and end date are provided and reports exist | Confirms that charts are displayed when All Time is chosen  | Pass | New |
| KPI Dashboard | Should not show charts upon visiting KPI dashboard without submitting dates | Confirms that charts are not shown upon visiting KPI dashboard without submitting dates or choosing All Time | Pass | New |
| KPI Dashboard | Should not show charts on 'choose dates' button click when both start and end date are not provided | Confirms that charts are not shown if start or end date are missing when clicking Choose Dates | Pass | New |
| KPI Dashboard | Should not show charts on 'choose dates' button click when start and end date do not have any associated reports | Confirms that charts are not shown if there are no matching reports for the date range submitted  | Pass | New |
| KPI Dashboard | Should not show charts on 'choose dates' button click when start date is after end date | Confirms that charts are not shown if an invalid date range is submitted. | Pass | New |
| KPI Dashboard | Should hide charts on 'clear selection' button click | Confirms that charts do not show upon Clear Selection button click | Pass | New |
| KPI Dashboard | Should return 5 reports for new_reports instance variable when viewing 'all time' KPI data | Confirms that the expected amount of reports show for new_reports when viewing “All Time” data | Pass | New |
| KPI Dashboard | Should return 5 reports for new_reports instance variable when viewing current date KPI data | Confirms that the expected amount of reports show for new_reports when viewing data for current date | Pass | New |
| KPI Dashboard | Should return 3 reports for deactivated_reports instance variable when viewing 'all time' KPI data | Confirms that the expected amount of reports show for deactivated_reports when viewing “All Time” data | Pass | New |
| KPI Dashboard | Should return 3 reports for deactivated_reports instance variable when viewing current date KPI data | Confirms that the expected amount of reports show for deactivated_reports when viewing data for current date | Pass | New |
| KPI Dashboard | Should return 2 resident users for new_users instance variable when viewing 'all time' KPI data | Confirms that the expected amount of users show for new_users when viewing “All Time” data | Pass | New |
| KPI Dashboard | Should return 3 resident users for new_users instance variable when viewing current date KPI data | Confirms that the expected amount of users show for new_users when viewing data for current date | Pass | New |
| KPI Dashboard | Should return 1 resident user for deactivated_users instance variable when viewing 'all time' KPI data | Confirms that the expected amount of users show for deactivated_users when viewing “All Time” data | Pass | New |
| KPI Dashboard | Should return 1 resident user for deactivated_users instance variable when viewing current date KPI data | Confirms that the expected amount of users show for deactivated_users when viewing data for current date | Pass | New |
| Feedbacks | Should not show feedback if not logged in | Confirms that specific feedback page is not accessible when not logged in | Pass | New |
| Feedbacks | Should not show feedback index if not logged in | Confirms that the /feedbacks index page is not accessible when not logged in | Pass | New |
| Feedbacks | Should not show feedback new if not logged in | Confirms that the New Feedback page is not accessible if not logged in | Pass | New |
| Feedbacks | Should not show feedback edit if not logged in | Confirms that the Edit Feedback page is not accessible if not logged in | Pass | New |
| Feedbacks | Should get feedback index for admin and official | Confirms that admins and officials can access the feedback dashboard | Pass | New |
| Feedbacks | Should not get feedback index for resident | Confirms that residents cannot access the feedback dashboard | Pass | New |
| Feedbacks | Should get feedback new for resident | Confirms that the New Feedback page is accessible by residents | Pass | New |
| Feedbacks | Should not get feedback new for admin and official | Confirms that the New Feedback page is not accessible by admins and officials | Pass | New |
| Feedbacks | Should create feedback for resident | Confirms that a resident user can create feedback | Pass | New |
| Feedbacks | Should show feedback for official and admin | Confirms that admins and officials can see individual feedback show page | Pass | New |
| Feedbacks | Should show feedback for resident who logged feedback | Confirms that residents can see individual feedback show page for feedback they submitted | Pass | New |
| Feedbacks | Should show thank you for resident who logged feedback | Confirms that a resident user sees a thank you message after submitting feedback | Pass | New |
| Feedbacks | Should show feedback not thank you for official and admin | Confirms that admins and officials see Feedback Number on feedback show page | Pass | New |
| Feedbacks | Should not show feedback for resident who did not log feedback | Confirms that a resident cannot view feedback show page for feedback that others have submitted | Pass | New |
| Feedbacks | Should get edit for official and admin | Confirms that admin and official users can access edit feedback page | Pass | New |
| Feedbacks | Should not get edit for resident | Confirms that resident users cannot access edit feedback page | Pass | New |
| Feedbacks | Should update feedback for official | Confirms that officials can update feedback | Pass | New |
| Feedbacks | Should update feedback for admin | Confirms that admins can update feedback | Pass | New |
| Feedbacks | Should return feedback on number search | Confirms that feedback is searchable by id number | Pass | New |
| Feedbacks | Should return feedback on username search | Confirms that feedback is searchable by username | Pass | New |
| Feedbacks | Should return feedback on category search | Confirms that feedback is searchable by category | Pass | New |
| Feedbacks | Should return feedback on comment search | Confirms that feedback is searchable by comment text | Pass | New |
| Feedbacks | Should return no feedback on search where none exist | Confirms that no feedbacks are returned if none match the search term | Pass | New |
| Feedbacks | Should return feedback on start end date search | Confirms that feedback is searchable by date | Pass | New |
| Feedbacks | Should return error for invalid search dates | Confirms that error message is shown if invalid dates are searched | Pass | New |
| Feedbacks | Should clear attribute search and show all feedbacks | Confirms that clearing the search shows all feedback | Pass | New |
| Feedbacks | Should not show feedback for any logged in user if invalid feedback id passed | Confirms that individual feedback show page is not accessible to any logged in user if invalid feedback ID is passed in | Pass | New |
| Feedbacks | Should not get edit if logged in user and invalid feedback id passed | Confirms that individual feedback edit page is not accessible to any logged in user if invalid feedback ID is passed in | Pass | New |
| Deactivated Feedbacks | Admin user should get deactivated-feedbacks | Confirms that admin user can access deactivated feedback index | Pass | New |
| Deactivated Feedbacks | Official, resident, and unauthenticated users should not get deactivated-feedbacks | Confirms that official, resident, and unauthenticated users cannot access deactivated feedback index | Pass | New |
| Deactivated Feedbacks | Should return feedback on number search | Confirms that deactivated feedback is searchable by ID number | Pass | New |
| Deactivated Feedbacks | Should return feedback on username search | Confirms that deactivated feedback is searchable by username | Pass | New |
| Deactivated Feedbacks | Should return feedback on category search | Confirms that deactivated feedback is searchable by category | Pass | New |
| Deactivated Feedbacks | Should return feedback on comment search | Confirms that deactivated feedback is searchable by comment text | Pass | New |
| Deactivated Feedbacks | Should return no feedback on search where none exist | Confirms that no deactivated feedbacks are returned if none match the search term | Pass | New |
| Deactivated Feedbacks | Should return feedback on start end date search | Confirms that deactivated feedback is searchable by date | Pass | New |
| Deactivated Feedbacks | Should return error for invalid search dates | Confirms that error message is shown if invalid dates are searched | Pass | New |
| Deactivated Feedbacks | Should clear attribute search and show all feedbacks | Confirms that clearing the search shows all deactivated feedback | Pass | New |
| Flagged Feedbacks | Admin user should get flagged-feedbacks | Confirms that admin user can access flagged feedback index | Pass | New |
| Flagged Feedbacks | Official, resident, and unauthenticated users should not get flagged-feedbacks | Confirms that official, resident, and unauthenticated users cannot access flagged feedback index | Pass | New |
| Flagged Feedbacks | Should return feedback on number search | Confirms that flagged feedback is searchable by ID number | Pass | New |
| Flagged Feedbacks | Should return feedback on username search | Confirms that flagged feedback is searchable by username | Pass | New |
| Flagged Feedbacks | Should return feedback on category search | Confirms that flagged feedback is searchable by category | Pass | New |
| Flagged Feedbacks | Should return feedback on comment search | Confirms that flagged feedback is searchable by comment text | Pass | New |
| Flagged Feedbacks | Should return no feedback on search where none exist | Confirms that no flagged feedbacks are returned if none match the search term | Pass | New |
| Flagged Feedbacks | Should return feedback on start end date search | Confirms that flagged feedback is searchable by date | Pass | New |
| Flagged Feedbacks | Should return error for invalid search dates | Confirms that error message is shown if invalid dates are searched | Pass | New |
| Flagged Feedbacks | Should clear attribute search and show all feedbacks | Confirms that clearing the search shows all flagged feedback | Pass | New |
| Reports By User | Admin and official users should get reports-by-user | Confirms that Reports By User index is accessible by admins and officials | Pass | New |
| Reports By User | Admin and official user should not get reports-by-user if invalid user ID passed | Confirms that user is redirected if attempting to access Reports By User with invalid user ID passed | Pass | New |
| Reports By User | Resident and unauthenticated users should not get reports-by-user | Confirms that Reports By User index is not accessible by residents and unauthenticated users | Pass | New |

### Manual Testing

We also continued to manually test the application during the development process, as issues were completed, and after deployment. We generated sample data and updated our Rake task to populate the application with sample data for all object types. This allowed us to experience the application as a real-world user would, and note any issues with the GUI. Guided by our user stories for iteration 3 we tested each feature, logging in as the correct user role and performing tasks as necessary.

#### Test Account Credentials

| Role | Username | Password |
| --- | --- | --- |
| Resident | resident@email.com | password |
| Official | official@email.com | password |
| Admin | admin@email.com | password |

#### Functionality

| Feature | Test Process | User Story # | Pass/Fail |
| --- | --- | --- | --- |
| View KPI data about site usage and performance for all time as admin | Log in as Admin and navigate to Admin > View KPI Dashboard or click on the KPI Dashboard tile on the homepage. Click the “View All Time” button. See the charts that are generated for various KPIs. | 30 | Pass |
| View KPI data about site usage and performance for specific time period as admin | Log in as Admin and navigate to Admin > View KPI Dashboard or click on the KPI Dashboard tile on the homepage. Enter a valid start date and an end date within the current month. Click the “Choose Dates” button. See the charts that are generated for various KPIs between chosen dates.<br><br>Click the “Clear Selection” button. Note that the reports disappear leaving a clean KPI Dashboard for further exploration.<br><br>Go back up to the Start and End Date selector and choose a start date that is after the end date. Click “Choose Dates”. Note that an error message is displayed.<br><br>Click the “Choose Dates” button again. Note that the same error message appears. | 30 | Pass |
| Upload new site logo as admin | Log in as Admin and navigate to Admin > Manage Settings. Click on the Edit button. Under Logo Image, click “Browse…” and select a logo of the correct image file type and size to upload. Click “Update Settings”. Note that the site logo has changed, and so has the logo shown in the settings page. | 31 | Pass |
| Remove custom site logo and go back to the default logo as admin | Log in as Admin and navigate to Admin > Manage Settings. Click on the Edit button. Under Logo Image, click “Remove Image”. Click “Update Settings” button. Note that the logo has reverted to the default.  | 31 | Pass |
| View list of all reports a resident has submitted as admin | Log in as Admin and navigate to Admin > Manage Users. Click “View Reports by User” for the first user in the list. See a list of reports they’ve submitted.<br><br>Navigate to the Officials Dashboard. Click on the name of a report. Scroll down to Reported By and click the username. On the user’s page, click View Reports by username. See a list of reports they’ve submitted. | 32 | Pass |
| Disable the anonymous reporting feature sitewide as admin | Log in as Admin and navigate to Admin > Manage Settings. Click Edit and toggle the “Allow Anonymous Report Submission” switch off. “Click Update Settings”. Log out and log back in as a Resident. Navigate to the Resident Dashboard. Choose a category and subcategory. Note on the “Create a New Report” page that the option to “Hide my identifying information” is gone. | 33 | Pass |
| Enable the anonymous reporting feature sitewide as admin | Log in as Admin and navigate to Admin > Manage Settings. Click Edit and toggle the “Allow Anonymous Report Submission” switch on (provided it is already off). “Click Update Settings”. Log out and log back in as a Resident. Navigate to the Resident Dashboard. Choose a category and subcategory. Note on the “Create a New Report” page that the option to “Hide my identifying information” is present. | 33 | Pass |
| View list of all reports a resident has submitted as official | Log in as Admin and navigate to Users in the top navigation bar. Click “View Reports by User” for the first user in the list. See a list of reports they’ve submitted.<br><br>Navigate to the Officials Dashboard. Click on the name of a report. Scroll down to Reported By and click the username. On the user’s page, click View Reports by username. See a list of reports they’ve submitted. | 34 | Pass |
| Add reports submitted by others to a list of followed reports as resident | Log in as Resident and navigate to Reports in the top navigation bar. Click on the name of a report that has not been resolved yet. Click the “Follow” button. Note that the complaint now shows on the Followed Reports dashboard. | 35 | Pass |
| View information about reports I am following as a resident | While still on the Followed Reports dashboard from the last test, note that the reported date, description, and zip code appear in the list. Click on the name of a followed report and note that the full report information is viewable. Note the option to Unfollow at the bottom of the report page. | 36 | Pass |
| View information about reports I am following as a resident | While still on a Report page for a followed report from the last test, click on the Unfollow button. Note that the report no longer shows in the list of Followed Reports. | 36 | Pass |
| Confirm a report submitted by another user as a resident | Log in as a resident and navigate to Reports in the top navigation bar. Click on the name of a report that has not been resolved yet. Note the number of confirmations the report has. Click the “Confirm” button to indicate to city officials that you have also noticed this issue. Note the message “Report was successfully confirmed.” Note that the number of confirmations has increased by 1. | 37 | Pass |
| View location of a report on a map as a resident | Log in as Resident and navigate to Reports in the top navigation bar. Click on the first report. If it has a full address (including street), note that an image of a map appears. If it does not have a full address, click “Back” and repeat the process until you see a map image. | 38 | Pass |
| Submit site feedback as a resident | Log in as Resident and navigate to Feedback in the top navigation bar. Select the category “Compliment” and enter a comment. Click “Submit”. Note the message “Feedback was successfully created.” and the thank you message below that. | 39 | Pass |
| View site feedback as an admin or official | Log in as an Admin and navigate to Feedback Dashboard in the top navigation bar. See list of submitted feedback. Log out and repeat process as Official. | 39 | Pass |
| Edit site feedback as an admin or official | Log in as an Admin and navigate to Feedback Dashboard in the top navigation bar. Click on the name of the feedback you would like to edit. Click “Edit”. Make desired updates and click Submit. Note the message “Feedback was successfully updated.” and see the changes reflected. Log out and repeat process as Official. | 39 | Pass |
| Flag site feedback as an admin or official | Log in as an Admin and navigate to Feedback Dashboard in the top navigation bar. Click on the name of the feedback you would like to edit. Click “Edit”. Change Status to Flagged and click “Submit”. Note that the status now shows as Flagged. Log out and repeat process as Official. | 39 | Pass |
| View a list of flagged feedback as an admin | Log in as Admin and navigate to Admin > View Flagged Feedback. Note the list of flagged feedback. | 39 | Pass |
| Deactivate site feedback as an admin | Log in as Admin and navigate to Admin > View Flagged Feedback. Click on the name of the feedback you’d like to deactivate and click “Edit”. Change the active status to Spam and click “Submit”. Navigate to Admin > View Flagged Feedback and note that the deactivated report is no longer there.  | 39 | Pass |
| View a list of deactivated feedback as an admin | Continuing where you left off with the last test, navigate to Admin > View Deactivated Feedback. Note that the report you just deactivated is present. Navigate to the Feedback Dashboard and note that the deactivated feedback does not show there. | 39 | Pass |
| Clear report search history to view all reports as a resident | Log in as Resident and navigate to Reports in the top navigation bar. Enter “16” in the search bar and click “Search Attribute” to search by incident number. Note the filtered list returned. Click “Clear”. Note that the previous search result is cleared and the full list shows again. | 40 | Pass |
| Search reports created by date range as a resident | Log in as Resident and navigate to Reports in the top navigation bar. Change the “Search by” option from Attribute to Dates. Select a valid start and end date for the current month and click “Search Dates”. Note that the results returned are in range.<br><br>Select invalid dates and click Search Dates. Note the error message. | 41 | Pass |
| Search reports created by date range on the Officials dashboard as an official | Log in as Official and navigate to the Officials Dashboard in the top navigation menu. Change the “Search by” option from Attribute to Dates. Select a valid start and end date for the current month and click “Search Dates”. Note that the results returned are in range.<br><br>Select invalid dates and click Search Dates. Note the error message. |  42 | Pass |
| Search all deactivated reports created by date range as an admin | Log in as Admin and navigate to Admin > View Deactivated Reports.  Change the “Search by” option from Attribute to Dates. Select a valid start and end date for the current month and click “Search Dates”. Note that the results returned are in range.<br><br>Select invalid dates and click Search Dates. Note the error message. | 43 | Pass |
| Search all flagged reports created by date range as an admin | Log in as Admin and navigate to Admin > View Flagged Reports.  Change the “Search by” option from Attribute to Dates. Select a valid start and end date for the current month and click “Search Dates”. Note that the results returned are in range.<br><br>Select invalid dates and click Search Dates. Note the error message. | 43 | Pass |
| Clear report search history to view all deactivated reports as an admin | Log in as Admin and navigate to Admin > View Deactivated Reports. Enter the Incident Number of one of the deactivated reports in the search bar and click Search Attribute. Note the filtered list that results. Click Clear. Note that the filtered list is cleared and the full list appears again. | 44 | Pass |
| Clear report search history to view all flagged reports as an admin | Log in as Admin and navigate to Admin > View Flagged Reports. Enter the Incident Number of one of the flagged reports in the search bar and click Search Attribute. Note the filtered list that results. Click Clear. Note that the filtered list is cleared and the full list appears again. | 44 | Pass |
| Search users by username as admin or official | Log in as admin and navigate to Admin > Manage Users. Type an existing username in the search field and click Search. Note that one user is returned. Type in a fake username and click Search. Note the “No users found” message. Repeat for Official users, except navigate to Users in the top navigation bar. | N/A | Pass |
| Search users by name as admin or official | Log in as admin and navigate to Admin > Manage Users. Type an existing user’s first name in the search field and click Search. Note that only users whose name contains that string are returned. Type an existing user’s last name in the search field and click Search. Note that only users whose name contains that string are returned. Type an existing user’s first and last name in the search field and click Search. Note that only users with that first and last name are returned. Type in a fake first and last name and click Search. Note the “No users found” message. Repeat for Official users, except navigate to Users in the top navigation bar. | N/A | Pass |
| Clear user search results | While still on the Users page from the last test, click the Clear button. Note that the full list of users appears again. | N/A | Pass |

#### Responsiveness and Browser/Device Support

| Page Type | Device | Pass/Fail |
| --- | --- | --- |
| Home | Firefox Mac | Pass |
|  | Edge Windows | Pass |
|  | Chrome Windows | Pass |
|  | iPhone 13 Safari | Pass |
|  | Google Pixel 6 Chrome | Pass |
| Reports Table with Search | Firefox Mac | Pass |
|  | Edge Windows | Pass |
|  | Chrome Windows | Pass |
|  | iPhone 13 Safari | Pass |
|  | Google Pixel 6 Chrome | Pass |
| Form | Firefox Mac | Pass |
|  | Edge Windows | Pass |
|  | Chrome Windows | Pass |
|  | iPhone 13 Safari | Pass |
|  | Google Pixel 6 Chrome | Pass |
| Search Results | Firefox Mac | Pass |
|  | Edge Windows | Pass |
|  | Chrome Windows | Pass |
|  | iPhone 13 Safari | Pass |
|  | Google Pixel 6 Chrome | Pass |
| Single Report with Photo | Firefox Mac | Pass |
|  | Edge Windows | Pass |
|  | Chrome Windows | Pass |
|  | iPhone 13 Safari | Pass |
|  | Google Pixel 6 Chrome | Pass |
| KPI Dashboard | Firefox Mac | Pass |
|  | Edge Windows | Pass |
|  | Chrome Windows | Pass |
|  | iPhone 13 Safari | Pass |
|  | Google Pixel 6 Chrome | Pass |

## Production URL
[http://www.reportit.tech/](http://www.reportit.tech/)

## Known Bugs for Existing Functionality
There are no known bugs at this time.

## Future User Stories
View our next three features here: [[Product Backlog|Product Backlog]]
