## Summary of Completed Items by User Story

| User Story | Summary |
| --- | --- |
| As an admin, I want to deactivate reports that violate content or behavior policies so the site can remain free of spam and abuse (keep as record or log of offenders). | The admin (role = 2 on user profile) has access to "View Flagged Reports" in the navigation bar of the application. Admins can look through the list of flagged reports (flagged by the Officials), select the "Edit" button on the report, and change the "Active Status" of the report, removing the report from view of residents. The "Active Status" has a dropdown option for "Spam" and "Abuse". |
| As an admin, I want to deactivate reports that fall outside of municipal area so that only relevant complaints are assessed/tracked. | The admin has access to to "View Flagged Reports" in the navigation bar of the application. Admins can look through the list of flagged reports (flagged by the Officials), select the "Edit" button on the report, and change the "Active Status" of the report, removing the report from view of residents. The "Active Status" has a dropdown option for "Outside Area". |
| As a city official, I want to reply to a report so that other officials have additional information about a submitted issue. | City officials and admin have access to the "Comment" text area on each report. They can submit a comment about the project that displays in a list at the bottom of the report page. Officials have access to edit or delete comments that they have exclusively submitted, and admins have access to edit or delete any comments submitted. |
| As a city official, I want to flag reports for removal by admin that are outside the municipal area or violate policy. | City officials/admin have access to the "Status" dropdown on each report, so they can select the "Flagged" option. This will tag the report, so the admin can determine the active status of the report.   |
| As a city official, I want to search for reports by location so I can see issues in a specific area. | City officials/admin have access to all of the reports submitted via the "Officials Dashboard", which allows them to click through each report via the report Type and view the additional details about the report including the address (if any) and the description of the report. |
| As a city official, I want to search for reports by category so I can see the types of issues I'm looking for. | City officials and admin have access to the "Officials Dashboard" in the navigation bar of the application. This dashboard contains a search with a dropdown selection containing "Category," so they can perform a quick search and return all reports by category. |
| As a city official, I want to search for reports by incident number so I can view a specific report. | City officials and admin have access to the "Officials Dashboard" in the navigation bar of the application. This dashboard contains a search with a dropdown selection containing "Incident No.," so they can perform a quick search and return the specific report. |
| As a resident, I want to upload a photo with a new report to give city officials a better understanding of the issue and its location. | All logged-in residents have the ability to create a new report, select the "Browse" under the Image label, navigate to the image file location, and upload an image less than 5Mb in size to their report. |
| As a resident, I want to delete/deactivate a report that I have submitted so that the city no longer addresses it. | All logged-in residents have the ability to delete a report they created by clicking on the "Report Type" under "My Reports" and clicking the "Delete" button. This action will remove the report, and it will no longer be addressed. |
| As a resident, I want to search for reports by location so I can see issues in a specific area. | All residents (regardless of log-in status) have access to the "Reports" in the navigation bar. The "Reports" page contains a search box with a dropdown selection containing different location search choices: address, city, state, zip. The resident can make a selection from the dropdown, depending on the search type required, and search the reports. |
| As a resident, I want to search for reports by category so I can see the types of issues I'm interested in. | All residents (regardless of log-in status) have access to the "Reports" in the navigation bar. The "Reports" page contains a search box with a dropdown selection containing "Category," so they can perform a quick search and return the specific reports. |
| As a resident, I want to search for reports by incident number so I can view a specific report. | All residents (regardless of log-in status) have access to the "Reports" in the navigation bar. The "Reports" page contains a search box with a dropdown selection containing "Incident No.," so they can perform a quick search and return the specific report. |
| As a resident, I want to choose to hide my identifying information from city officials when submitting a report so that I can remain anonymous. | All logged-in residents have access to the "Resident Dashboard," where they can create a new report. On this new report page, the resident has access to a toggle to hide identifying information and remain anonymous. When this toggle is activated, the report is still logged, but the identifying user_id is not set, and the report can no longer be tracked by the user on their dashboard. The report will still be addressed by the municipality. |
| As an admin, I want to add/edit/deactivate report categories so that users can report new kinds of issues as the community's needs evolve, and stop seeing issue categories that are no longer relevant. | The admin (role = 2 on user profile) has access to "Manage Categories" in the navigation bar of the application. Admins can use this link to add in a category name, change the wording of the category name, and set the status (Active/Inactive) of the category. The "Active" categories appear on the "Resident Dashboard" to use to classify a report. |
| As an admin, I want to add/edit/deactivate report subcategories so that as new categories of issues come up, the site allows users to accurately label them with the appropriate subcategory. | The admin (role = 2 on user profile) has access to "Manage Subcategories" in the navigation bar of the application. Admins can use this link to add in a subcategory name, change the wording of the subcategory name, set the parent category, add in a description, and set the status (Active/Inactive) of the subcategory. The "Active" subcategories appear on the "Resident Dashboard," under the parent category, to use to classify and start a report. |

## ReportIt Iteration 2 Test Report

### Unit Testing

We continued using Rails’ built-in unit testing framework to automate model and controller tests. We added and updated test fixtures to provide example data for our test cases. Our model tests ensure that all custom methods and Active Record validations work as expected. Our controller tests ensure that users are routed properly depending on their login status and role, users have appropriate CRUD permissions based on their role, and CRUD operations on users, reports, content, themes, categories, subcategories, and comments work as expected and allowed.

#### Model

| Model | Test Case | Description | Pass/Fail | New/Updated for Iteration 2? |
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
| Report | Report attributes cannot be empty | Confirms that a new report cannot be created without required attributes present | Pass |  |
| Report | Report should not be created if attributes are over maximum characters allowed | Confirms that a new report cannot be created if fields with maximum length validation requirements are invalid | Pass |  |
| Report | Report should not be created if zip has invalid format | Confirms that a new report cannot be created if zip code field validation requirements are not met | Pass |  |
| Report | Report should be created if fields pass validation and required fields present | Confirms that a new report is created if all required fields are present and valid | Pass |  |
| Report | Should return true for report1 is_active? | Confirms that a report with active_status “active” returns true for is_active? method | Pass | New |
| Report | Should return false for report2 with active_status 'spam' is_active? | Confirms that a report with active_status “spam” returns false for is_active? method | Pass | New |
| Report | Should return false for report3 with active_status 'abuse' is_active? | Confirms that a report with active_status “abuse” returns false for is_active? method | Pass | New |
| Report | Should return false for report4 with active_status 'outside_area' is_active? | Confirms that a report with active_status “outside_area” returns false for is_active? method | Pass | New |
| Report | Report should be created with valid image content type | Confirms that a report is created when an image of the correct file type and size is attached | Pass | New |
| Report | Report should not be created with invalid image content type | Confirms that a report is not created when an image of the incorrect file type and size is attached | Pass | New |
| Report | Search returns a single report | Confirms that a search with one match returns a single result | Pass | New |
| Report | Search returns multiple reports | Confirms that a search with multiple matches returns multiple results | Pass | New |
| Report | Search returns no report | Confirms that a search with no matches returns no results | Pass | New |
| Report | Search returns all reports if no search parameters specified | Confirms that a search with no parameters returns all results | Pass | New |
| Report | Search finds reports by incident number | Confirms that a search by valid incident number finds the correct report | Pass | New |
| Report  | Search finds no reports for invalid incident numbers | Confirms that a search by invalid incident number finds no report | Pass | New |
| Report | Search finds reports by address | Confirms that a search by a full address that there is a report for returns said report | Pass | New |
| Report | Search finds reports by partial address | Confirms that a search by a partial address that there is a report for returns said report | Pass | New |
| Report | Search finds reports by city | Confirms that a search by a city that there is a report (or reports) for returns said report(s) | Pass | New |
| Report | Search finds reports by state | Confirms that a search by state returns the number of reports that are associated with that state | Pass | New |
| Report | Search finds reports by zip | Confirms that a search by zip returns the number of reports that are associated with that zip | Pass | New |
| Report | Search finds reports by description | Confirms that a search by full description returns the number of reports that are associated with that description | Pass | New |
| Report | Search finds reports by partial description | Confirms that a search by partial description returns the number of reports that are associated with that description | Pass | New |
| Report | Search finds reports by category | Confirms that a search by category returns the number of reports that are associated with that category | Pass | New |
| Report | Search finds reports by subcategory | Confirms that a search by subcategory returns the number of reports that are associated with that subcategory | Pass | New |
| Report | Search finds reports by status | Confirms that a search by status returns the number of reports that are associated with that status | Pass | New |
| Report | Search finds reports by severity | Confirms that a search by severity returns the number of reports that are associated with that severity | Pass | New |
| Category | Should get three categories when getting active categories | Confirms that all categories with active: true are returned when get_active_categories is called | Pass | New |
| Category | Should not create category if name is empty | Confirms that a category is not created if the category name is not provided | Pass | New |
| Subcategory | Should get three subcategories when getting all active subcategories | Confirms that all subcategories with active: true are returned when get_active_subcategories is called | Pass | New |
| Subcategory | Should get 'Pothole complaint' and 'Road hazard complaint' but not 'General road complaint' when getting subcategories by category 'Transportation and streets’ | Confirms that all subcategories with a given parent category with active: true are returned when get_active_subcategories_by_category(category) is called | Pass | New |
| Subcategory | Should get empty array when getting subcategories by category that does not have any subcategories | Confirms that no subcategories are returned when get_active_subcategories_by_category(category) is called with a category that has no subcategories | Pass | New |
| Subcategory | Should not create subcategory if description is invalid length | Confirms that a subcategory is not created if the description is not the right length | Pass | New |
| Subcategory | Should not create subcategory if name is empty | Confirms that a subcategory is not created if the name is not present | Pass | New |

#### Controller

| Controller | Test Case | Description | Pass/Fail | New/Updated for Iteration 2? |
| --- | --- | --- | --- | --- |
| Users | Should get index if admin | Confirms that an admin user can get the users index page showing all users | Pass |  |
| Users | Should not get index if resident or official | Confirms that a resident or official user cannot get the users index page showing all users | Pass |  |
| Users | Should get new if admin | Confirms that an admin user can get the new page for creating a new user | Pass |  |
| Users | Should not get new if resident or official | Confirms that a resident or official user cannot get the new page for creating a new user | Pass |  |
| Users | Should create user | Confirms that the user count goes up by 1 after creating a new user, and that the current user is redirected to the newly created user’s show page | Pass |  |
| Users | Should show user if admin user | Confirms that an admin user can get another user’s show page  | Pass |  |
| Users | Should not show user if official or resident user | Confirms that a resident or official user cannot get another user’s show page  | Pass |  |
| Users | Should get edit if admin user | Confirms that an admin user can get another user’s edit page | Pass |  |
| Users | Should not get edit if official or resident user | Confirms that a resident or official user cannot get another user’s edit page | Pass |  |
| Users | Should update user | Confirms that a user is updated and the current user is redirected to the updated user’s show page | Pass |  |
| Resident | Should get index | Confirms that a resident user can get the resident dashboard page | Pass |  |
| Official | Official should go to official dashboard on login | Confirms that an official user can get the official dashboard page | Pass |  |
| Official | Official should see status on edit of report | Confirms that an official can see status when editing a report | Pass | New |
| Official | Official should see severity on edit of report | Confirms that an official can see severity when editing a report | Pass | New |
| Official | Admin should see status on edit of report | Confirms that an admin can see status when editing a report | Pass | New |
| Official | Admin should see severity on edit of report | Confirms that an admin can see severity when editing a report | Pass | New |
| Official | Resident should not see incident number on report show | Confirms that a resident does not see incident number on report Show page | Pass | New |
| Official | Official should see incident number on report show | Confirms that an official does see incident number on report Show page | Pass | New |
| Official | Admin should see incident number on report show | Confirms that an admin does see incident number on report Show page | Pass | New |
| Official | Resident should not see incident number on report edit | Confirms that a resident does not see incident number on report Edit page | Pass | New |
| Official | Official should see incident number on report edit | Confirms that an official does see incident number on report Edit page | Pass | New |
| Official | Admin should see incident number on report edit | Confirms that an admin does see incident number on report Edit page | Pass | New |
| Official | Should return record on incident search | Confirms that a report is returned when searching by incident number  | Pass | New |
| Official | Should return record on status search | Confirms that a report is returned when searching by status  | Pass | New |
| Official | Should return record on severity search | Confirms that a report is returned when searching by severity  | Pass | New |
| Official | Should return record on address search | Confirms that a report is returned when searching by address  | Pass | New |
| Official | Should return record on city search | Confirms that a report is returned when searching by city  | Pass | New |
| Official | Should return record on state search | Confirms that a report is returned when searching by state  | Pass | New |
| Official | Should return record on zip search | Confirms that a report is returned when searching by zip  | Pass | New |
| Official | Should return record on description search | Confirms that a report is returned when searching by description  | Pass | New |
| Official | Should return no records on search where none exist | Confirms that no reports are returned when a search with no matches is performed | Pass | New |
| Reports | Should get index | Confirms that the reports index is accessible | Pass |  |
| Reports | Should get new with specified categories if signed in | Confirms that a resident user can get the new reports page if a category and subcategory are specified | Pass |  |
| Reports | Should not get new with fake categories if signed in | Confirms that a resident user cannot get the new reports page if an invalid category and subcategory are specified | Pass | New |
| Reports | Should not get new without categories if signed in | Confirms that a resident user cannot get the new reports page if a category and subcategory are not specified | Pass |  |
| Reports | Should not get new if signed out | Confirms that a user cannot get the new reports page if not signed in | Pass |  |
| Reports | Should create report with resident information | Confirms that the report count increases after a new report is created with resident information associated and the user is redirected to the resident dashboard | Pass | Updated |
| Reports | Should create report without resident information | Confirms that the report count increases after a new report is created without resident information associated and the user is redirected to the resident dashboard | Pass | New |
| Reports | Should show active report for all user roles | Confirms that the report Show page for an active report is accessible for all user roles | Pass | New |
| Reports | Should show inactive report for admin user | Confirms that the report Show page for an inactive report is accessible for admin users | Pass | New |
| Reports | Should not show inactive report for official or resident user | Confirms that the report Show page for an inactive report is not accessible for official or resident users | Pass | New |
| Reports | Should get edit if signed in as resident who created report | Confirms that a resident can get the edit page for a report they created | Pass |  |
| Reports | Should not get edit if report status not new | Confirms that a resident cannot get the edit page for a report they created which has a status other than “new” | Pass |  |
| Reports | Should get edit if signed in as official or admin | Confirms that an admin or official user can get the edit page for a report | Pass |  |
| Reports | Should not get edit if signed in as resident who did not create report | Confirms that a resident cannot get the edit page for a report they did not create | Pass |  |
| Reports | Should not get edit if not signed in | Confirms that a user who is not signed in cannot get the edit page for a report | Pass |  |
| Reports | Should update report | Confirms that a report is updated and the user is redirected to the report show page | Pass |  |
| Reports | Should update report active_status as admin | Confirms that an admin can update the report’s active status | Pass | New |
| Reports | Should destroy report | Confirms that the reports count decreases by 1 when a report is destroyed and the user is redirected to the reports index page | Pass |  |
| Reports | Should delete image from report | Confirms that an image can be deleted from a report | Pass | New |
| Home | Admin should go to homepage on login | Confirms that an admin user is directed to the homepage on login | Pass | Updated |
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
| Contents | Should get index if admin | Confirms that admin users have access to the contents index page | Pass |  |
| Contents | Should not get index if resident or official | Confirms that resident and official users do not have access to the contents index page | Pass |  |
| Contents | Should show content if admin | Confirms that admin users have access to the Content show page | Pass |  |
| Contents | Should not show content if resident or official | Confirms that resident and official users do not have access to the Content show page | Pass |  |
| Contents | Should get edit | Confirms that admin users can access the edit page for Content | Pass |  |
| Contents | Should not get edit if resident or official | Confirms that resident and official users do not have access to the edit page for Content | Pass |  |
| Contents | Should update content | Confirms that content can be updated by an admin user | Pass |  |
| Categories | Should get index if admin | Confirms that the categories index is accessible by admin | Pass | New |
| Categories | Should not get index if official, resident, or unauthenticated | Confirms that the categories index is not accessible by resident, official, or unauthenticated user | Pass | New |
| Categories | Should get new if admin | Confirms that the categories new page is accessible by admin | Pass | New |
| Categories | Should create category | Confirms that a category can be created | Pass | New |
| Categories | Should show category if admin | Confirms that an admin user can see the category show page | Pass | New |
| Categories | Should not show category if official, resident, or unauthenticated | Confirms that the categories show page is not accessible by resident, official, or unauthenticated user | Pass | New |
| Categories | Should get edit if admin | Confirms that an admin user can see the category edit page | Pass | New |
| Categories | Should not get edit if official, resident, or unauthenticated | Confirms that the categories edit page is not accessible by resident, official, or unauthenticated user | Pass | New |
| Categories | Should update category | Confirms that a category can be updated | Pass | New |
| Subcategories | Should get index if admin | Confirms that the subcategories index is accessible by admin | Pass | New |
| Subcategories | Should not get index if official, resident, or unauthenticated | Confirms that the categories index is not accessible by resident, official, or unauthenticated user | Pass | New |
| Subcategories | Should get new if admin | Confirms that the subcategories new page is accessible by admin | Pass | New |
| Subcategories | Should not get new if official, resident, or unauthenticated | Confirms that the subcategories new page is not accessible by resident, official, or unauthenticated user | Pass | New |
| Subcategories | Should create subcategory | Confirms that a subcategory can be created | Pass | New |
| Subcategories | Should show subcategory if admin | Confirms that an admin user can see the subcategory show page | Pass | New |
| Subcategories | Should not show subcategory if official, resident, or unauthenticated | Confirms that the subcategories show page is not accessible by resident, official, or unauthenticated user | Pass | New |
| Subcategories | Should get edit if admin | Confirms that an admin user can see the subcategory edit page | Pass | New |
| Subcategories | Should not get edit if official, resident, or unauthenticated | Confirms that the subcategories edit page is not accessible by resident, official, or unauthenticated user | Pass | New |
| Subcategories | Should update subcategory | Confirms that a subcategory can be updated | Pass | New |
| Comments | Should not get index for any role | Confirms that the comments index is not accessible for any user | Pass | New |
| Comments | Should not get new comment for resident | Confirms that a resident cannot get the new page for comments | Pass | New |
| Comments | Should create new comment for official or admin | Confirms that an admin or official can create a new comment | Pass | New |
| Comments | Should not show comment for resident | Confirms that a resident cannot see a comment | Pass | New |
| Comments | Should show comment for admin or official | Confirms that an admin or official can see a comment | Pass | New |
| Comments | Should not get edit comment for resident | Confirms that a resident cannot get edit page for comments | Pass | New |
| Comments | Should get submit, edit and show updated comment for official | Confirms that an official can see comments on a report, add comment to report, update comment on report | Pass | New |
| Comments | Should get submit, edit and show updated comment for admin | Confirms that an admin can see comments on a report, add comment to report, update comment on report | Pass | New |
| Comments | Should not get delete comment for resident | Confirms that resident cannot delete comment | Pass | New |
| Comments | Should destroy comment for admin | Confirms that admin can destroy comment | Pass | New |
| Comments | Should destroy comment for official | Confirms that official can destroy comment | Pass | New |
| Deactivated Reports | Admin user should get deactivated-reports | Confirms that admin user can access deactivated reports page | Pass | New |
| Deactivated Reports | Official, resident, and unauthenticated users should not get deactivated-reports | Confirms that official, resident, and unauthenticated users cannot access deactivated reports page | Pass | New |
| Deactivated Reports | Official and resident users should not get deactivated-reports | Confirms that resident and official user cannot access deactivated reports page | Pass | New |
| Deactivated Reports | Should return record on incident search | Confirms that search by incident number returns matching report | Pass | New |
| Deactivated Reports | Should return record on address search | Confirms that search by address returns matching report(s) | Pass | New |
| Deactivated Reports | Should return record on city search | Confirms that search by city returns matching report(s) | Pass | New |
| Deactivated Reports | Should return record on state search | Confirms that search by state returns matching report(s) | Pass | New |
| Deactivated Reports | Should return record on zip search | Confirms that search by zip returns matching report(s) | Pass | New |
| Deactivated Reports | Should return record on description search | Confirms that search by description returns matching report(s) | Pass | New |
| Deactivated Reports | Should return no records on search where none exist | Confirms that search with no matches returns no reports | Pass | New |
| Flagged Reports | Admin user should get flagged-reports | Confirms that admin user can access flagged reports page | Pass | New |
| Flagged Reports | Official, resident, and unauthenticated users should not get flagged-reports | Confirms that resident and official user cannot access flagged reports page | Pass | New |
| Flagged Reports | Should return record on incident search | Confirms that search by incident number returns matching report | Pass | New |
| Flagged Reports | Should return record on address search | Confirms that search by address returns matching report(s) | Pass | New |
| Flagged Reports | Should return record on city search | Confirms that search by city returns matching report(s) | Pass | New |
| Flagged Reports | Should return record on state search | Confirms that search by state returns matching report(s) | Pass | New |
| Flagged Reports | Should return record on zip search | Confirms that search by zip returns matching report(s) | Pass | New |
| Flagged Reports | Should return record on description search | Confirms that search by description returns matching report(s) | Pass | New |
| Flagged Reports | Should return no records on search where none exist | Confirms that search with no matches returns no reports | Pass | New |

### Manual Testing

We also continued to manually test the application during the development process, as issues were completed, and after deployment. We generated sample data and created a Rake task to populate the application with users of varying roles as well as different categories of reports submitted by different users, comments by admins and officials, and categories and subcategories. This allowed us to experience the application as a real-world user would, and note any issues with the GUI. Guided by our user stories for iteration 2 we tested each feature, logging in as the correct user role and performing tasks as necessary.

#### Test Account Credentials

| Role | Username | Password |
| --- | --- | --- |
| Resident | resident@email.com | password |
| Official | official@email.com | password |
| Admin | admin@email.com | password |

#### Functionality

| Feature | Test Process | User Story # | Pass/Fail |
| --- | --- | --- | --- |
| Deactivate report for spam/abuse as admin | Log in as admin. Navigate to the report that should be deactivated. Note the incident ID for later. From the report show page, click the Edit button. Change the Active Status to Spam or Abuse and click the Update Report button. Note the “Report was successfully updated.” message. Go to the Officials Dashboard and search for the incident ID. Note that no reports are found. Navigate to Admin > View Deactivated Reports and search by incident ID. Note that the report is now in the deactivated list. | 15 | Pass |
| Deactivate report that is outside area for admin | Log in as admin. Navigate to the report that should be deactivated. Note the incident ID for later. From the report show page, click the Edit button. Change the Active Status to Outside Area and click the Update Report button. Note the “Report was successfully updated.” message. Go to the Officials Dashboard and search for the incident ID. Note that no reports are found. Navigate to Admin > View Deactivated Reports and search by incident ID. Note that the report is now in the deactivated list. | 16 | Pass |
| Comment on report as official | Log in as official. Navigate to the report you’d like to comment on. Enter a comment in the “comment” field and click Submit Comment button. Note the message “Your comment was logged” and note that the comment appears below the comment form on the page.  | 17 | Pass |
| Comment on report as admin | Log in as admin. Navigate to the report you’d like to comment on. Enter a comment in the “comment” field and click Submit Comment button. Note the message “Your comment was logged” and note that the comment appears below the comment form on the page.  |  | Pass |
| View report comment(s) as admin | Log in as admin. Navigate to a report that has a comment associated with it. Note that comment(s) show under the comment form on the page. |  | Pass |
| View report comment(s) as official | Log in as official. Navigate to a report that has a comment associated with it. Note that comment(s) show under the comment form on the page. |  | Pass |
| Flag report for removal as official | Log in as official. Navigate to the report you wish to flag and click the Edit button. Change Status to Flagged and click Update Report button. Note that the report still shows in report lists as it has not been processed by admin yet.  | 18 | Pass |
| View and manage flagged reports as admin | Log in as admin. Navigate to Admin > View Flagged Reports. Select the report you’d like to deactivate and click Edit. Change the active status to the appropriate value and click Update Report. Note that the report is no longer in flagged reports list, and has moved to the deactivated reports list.  |  | Pass |
| View and manage deactivated reports as admin | Log in as admin. Navigate to Admin > View Deactivated Reports. View/edit reports as needed. |  | Pass |
| Search reports by location as official | Log in as official. Change the search drop down to Address and type in “1586 Steensland Center”. Note that one result shows. Change the search type to City and type in “Atlanta”. Note that several pages of results show. Change the search type to State and type in “GA”. Note that several pages of results show. Change the search type to Zip and type in “30610”. Note that several results show. | 19 | Pass |
| Search reports by category as official | Log in as official. Change the search drop down to Category and type in “Transportation and Streets”. Note that several pages of results show.  | 20 | Pass |
| Search reports by incident number as official | Log in as official. Change the search drop down to Incident No. and type in 21. Note that one result (with incident #21) shows.  | 21 | Pass |
| Search all reports as official | Log in as official. Click the Search button on the search form. Note that several pages of results show. |  | Pass |
| Upload a photo to report as resident | Log in as resident. Create a new report of any category/subcategory type. Add required report information and click Browse… to upload an image. Click Submit Report button and note that the report has been created with image attached. | 22 | Pass |
| Delete a report that I have submitted as resident | Log in as resident. Under My Reports, click the name of the report you wish to delete. Click on the Delete button. Note the message “Report was successfully destroyed.” Go back to your dashboard and note that the report no longer shows. | 23 | Pass |
| Search for report by location as resident | Log in as resident and navigate to the Reports page. Change the search drop down to Address and type in “1586 Steensland Center”. Note that one result shows. Change the search type to City and type in “Atlanta”. Note that several pages of results show. Change the search type to State and type in “GA”. Note that several pages of results show. Change the search type to Zip and type in “30610”. Note that several results show. | 24 | Pass |
| Search for report by category as resident | Log in as resident and navigate to the Reports page. Change the search drop down to Category and type in “Transportation and Streets”. Note that several pages of results show.  | 25 | Pass |
| Search for report by incident number as resident | Log in as resident and navigate to the Reports page. Change the search drop down to Incident No. and type in 21. Note that one result (with incident #21) shows.  | 26 | Pass |
| Hide my identifying information so I can post anonymously as resident | Log in as resident. Create a new report of any category/subcategory type. Fill out required report details and toggle the “Hide my identifying information” option. Submit report. Note that the report does not show under your “My Reports” section in the resident dashboard since it is not associated with your user account. | 27 | Pass |
| Add new report category as admin | Log in as admin. Navigate to Admin > Manage Categories. Click Add New Category. Add a name, check the box next to Active, and click Create Category. Note the “Category was successfully created.” message. | 28 | Pass |
| Edit existing report category as admin | Log in as admin. Navigate to Admin > Manage Categories. Click Edit next to the category you added in the previous test. Change the name and click Update Category. Note the “Category was successfully updated.” message. | 28 | Pass |
| Deactivate existing report category as admin | Log in as admin. Navigate to Admin > Manage Categories. Click Edit next to the category you added in the previous test. Uncheck the Active box and click Update Category. Note the “Category was successfully updated.” message. | 28 | Pass |
| Add new report subcategory as admin | Log in as admin. Navigate to Admin > Manage Subcategories. Click Add New Subcategory. Add a name, select a parent category, optionally add a description, check the box next to Active, and click Create Subcategory. Note the “Subcategory was successfully updated.” message. | 29 | Pass |
| Edit existing report subcategory as admin | Log in as admin. Navigate to Admin > Manage Subcategories. Click Edit next to the subcategory you added in the previous test. Change the name and click Update Subcategory. Note the “Subcategory was successfully updated.” message. | 29 | Pass |
| Deactivate existing report subcategory as admin | Log in as admin. Navigate to Admin > Manage Subcategories. Click Edit next to the subcategory you added in the previous test. Uncheck the Active box and click Update Subcategory. Note the “Subcategory was successfully updated.” message. | 29 | Pass |
| View subcategory descriptions as resident | Log in as resident. Click on a category. Hover over the tooltip icon on any subcategory that has one. See the long description for that category. | 30 | Pass |

#### Responsiveness and Browser/Device Support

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

## Production URL
[http://www.reportit.tech/](http://www.reportit.tech/)

## Iteration 3 Goal & User Stories

Our goal for iteration 3 is to implement user stories 30-39. At the end of the iteration, the app's base functionality will be extended to include new features for admins, officials, and residents. Admins will be able to generate reports with information about submitted issues, upload a site logo, and disable the submission of anonymous reports. Officials will be able to view reports submitted by an individual resident. Residents will be able to follow and confirm reports submitted by other residents, view a map with the location of the report, and provide site feedback. 

| ID | User Story |
| --- | --- |
| 30 | As an admin, I want to generate reports of submitted issues, including the total submitted by week/month and other KPIs so I can provide information to city leadership.|
| 31 | As an admin, I want to upload a new site logo file so that I can keep the site logo up to date without needing to host files externally.|
| 32 | As an admin, I want to view a list of all reports a resident has submitted so I can moderate the site effectively.|
| 33 | As an admin, I want to be able to restrict users from creating reports anonymously to prevent excessive spam.|
| 34 | As a city official, I want to view a list of all reports a resident has submitted so I can consider past reporting behavior when determining report severity.|
| 35 | As a resident, I want to add reports submitted by other residents to a list so I can follow them in my resident portal.|
| 36 | As a resident, I want to view information about the reports I am following (date, description, optional location) and their status in the resident portal so I can stay informed on issues I care about.|
| 37 | As a resident, I want to confirm a report submitted by another user so that city officials are aware that multiple residents want an issue addressed.|
| 38 | As a resident, I want to view the location of a report on a map when an address is provided so I can better visualize the location being referenced.|
| 39 | As a resident, I want to be able to provide site feedback and suggest new features to improve the site.|
| 40 | As a resident, I want to be able to clear all of my report search history to see all reports again. |
| 41 | As a resident, I want to be able to search all reports created by a date range. |
| 42 | As an official, I want to be able to search all reports created by a date range on the dashboard. |
| 43 | As an admin, I want to be able to search all flagged and deactivated reports created by a date range. |
| 44 | As an admin, I want to be able to clear all search history to see all flagged and deactivated reports again. |