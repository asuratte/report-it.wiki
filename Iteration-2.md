# ReportIt Iteration 2 Test Report

# Unit Testing

We continued using Rails’ built-in unit testing framework to automate model and controller tests. We added and updated test fixtures to provide example data for our test cases. Our model tests ensure that all custom methods and Active Record validations work as expected. Our controller tests ensure that users are routed properly depending on their login status and role, users have appropriate CRUD permissions based on their role, and CRUD operations on users, reports, content, themes, categories, subcategories, and comments work as expected and allowed.

## Model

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

## Controller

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