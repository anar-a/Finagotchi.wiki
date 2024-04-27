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

Feature

Purpose

Test Data

Test Actions

Expected Results



# Test Case 2.1.1

Feature

Purpose

Test Data

Test Actions

Expected Results

