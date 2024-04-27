# Testing Document and Specifications

# Test Case 1.1
Title: The user signs up to the website correctly and gets redirected to the signup experience

Feature: Sign up and Log In

Purpose: Ensures that the user can sign up to the site, which facilitates the rest of the user experience, as budgets and transactions are all associated to an account.

Test Data: A proper email and password. Passwords must fulfill the following requirements:

![image](https://github.com/anar-a/Finagotchi/assets/92618774/60d22ce1-68f3-4a0c-a610-bf086550127e)

Test Actions:
* Go to the website
* Click sign up on the navigation bar
* Enter the information
* Create the account

Expected Results:
* The user should be redirected to a page requesting permissions to access their account
* Accepting that will redirect the user to the signup-experience page

# Test Case 1.2
Title: The user provides a weak password

Feature: Sign up and Log in

Purpose: The user should not be allowed to sign up with a weak password, as this would compromise our website's security for users.

Test Data: A weak password that does not fulfill the requirements specified in the image for the previous test case (1.1.1). Such a password might be something like "password" or "1234".

Test Actions:
* Go to the website
* Click sign up on the navigation bar
* Enter the information
* Click continue

Expected Results:
* The user should not be redirected
* They should be informed that the password requirements have not been met

# Test Case 1.3
Title: User completes the signup experience and adds budgets which should show up on the carousel in the dashboard. The user's information should also show up.

Feature: Sign up and Log In

Purpose: Ensure that the user is able to initialize their account budgets. Budgets are one of the main pillars of our application and considered part of our MVP.

Test Data: Valid account information, valid signup-experience information

Test Actions:
* Go to the website
* Click sign up on the navigation bar
* Sign up with an account
* Redirect to the signup-experience page
* Enter a valid name and budget
* Click next
* Enter a valid pet name
* Submit

Expected Results:
* The user should be redirected to /dashboard
* The carousel should appear
* The carousel should load with the user's budgets
* Clicking the profile button will show the user's and pet's data entered in the signup-experience

### This test resulted in incident 1.3.1 in the test report

# Test case 2.1

Feature: Adding transactions

Purpose: Test that adding a valid transaction reflects upon its selected budget

Test Data: A valid budget

Test Actions
* Click the create transaction button, near the carousel, from the dashboard
* Enter a valid transaction name, like "Test Transaction"
* Enter a valid transaction amount, such as 100
* Select a budget from the menu and memorize it for later reference
* Click save

Expected Results
* The selected budget should have added the transaction amount to its current value
* If the value is under 50% the bar should be green
* If it's over 50 but within 100 it should be yellow
* If it's over 100 the progress bar should be red

# Test Case 2.2

Feature: Adding transactions

Purpose: Test that a negative transaction amount will not be allowed

Test Data: A valid budget

Test Actions:
* Click the create transaction button, near the carousel, from the dashboard
* Enter a valid transaction name, like "Test Transaction"
* Enter a negative transaction amount

Expected Results
* The negative transaction amount shouldn't even be allowed as an input into the field. If working as intended, the input is to be rejected.

# Test Case 3.1

Feature: Editing the profile name

Purpose: Ensuring the functionality of editing usernames (low priority but still worthwhile)

Test Data: A valid account already created

Test Actions:
* Go to the dashboard page (/dashboard)
* Click on the profile button
* Allow the modal to load
* Click edit
* Type in a new valid user name
* Click save
* Refresh the page
* Click edit again

Expected Results:
* The new name should now be in the field where the name is displayed. If the old one is there then it is not functioning properly.

# Test Case 3.1

Feature: Editing the pet's name in the user profile

Purpose: User's should be allowed to edit their pet names for the sake of customization. It is another low priority feature without much consequence but is still worthwhile for the sake of appeal.

Test Data: A valid account created

Test Actions:
* Go to the dashboard page (/dashboard)
* Click on the profile button
* Allow the modal to load
* Click edit
* Type in a new valid pet name
* Click save
* Refresh the page
* Click edit again

Expected Results:
* The changed pet's name should be reflected in the profile modal. If it remains unchanged, then the feature isn't functioning as intended.

# Test Case 4.1

Feature: The transaction page

Purpose: The transaction page is a convenient way to view all transactions made against various budgets. This test's purpose is to see that the page works as intended.

Test Data:
* A valid account create
* A budget
* A Transaction made against the budget

Test Actions:
* Go to the dashboard
* Click transactions from the left menu

Expected Results:
* Any transactions against the budget should be listed in this page. If there are any not listed, then it isn't working as intended.

# Test Case 4.2

Feature: Adding a transaction from the transaction page

Purpose: The transaction page is another way to add transactions to budgets.

Test Data:
* A valid account
* At least one budget associated with the account

Test Actions:
* Go to the dashboard
* From the left menu click transactions
* Once the page loads, enter a transaction name
* Enter a valid amount
* Select a budget
* Click "add transaction"

Expected Results:
* The button should become disabled for a moment
* A transaction with the provided information should appear shortly after. If one appears with the correct information, things are working as intended.

# Test Case 5.1

Feature: Logging out

Purpose: Logging out from an account makes it so that the user must sign in again to view their account information.

Test Data: A valid account

Test Actions:
* Go to the dashboard
* From the menu on the left, click "Log Out"

Expected Results:
* The user should be redirected to the home page
* Revisiting the dashboard should show empty data or not allow the user in at all

### This test case resulted in incident 5.1
