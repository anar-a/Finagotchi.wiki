## The outcome of the system tests are specified below as incidents. The incident ID will relate to the test number of the "Testing Specifications" document.

# Incidents

# Incident 1.3.1
Description: User completes the signup experience and adds budgets which should show up on the carousel in the dashboard

Severity: Low

Date: 4/26/2024

Steps required to reproduce:
* Sign up for an account
* Enter a name into the account name field
* Complete the signup experience
* Get redirect to the dashboard
* Check the profile modal's name field

Cause: Buggy interaction between code

Status: Closed

Resolution: Transferring the code to another file which ended up working better.

# Incident 1.3.2
Description: User completes the signup experience and adds a single budget.

Severity: High

Date: 4/26/2024

Steps required to reproduce:
* Sign up for an account
* Enter a name into the account name field
* Add only ONE budget
* Complete the signup experience
* Get redirect to the dashboard

Cause: Bug that showed up now even though it's been here the whole time

Status: Open

Resolution: Adding more than one budget doesn't cause this. The actual fix:

# Incident 5.1

Description: Clicking sign out does not truly sign a user out

Severity: High

Date: 4/26/2024

Steps required to reproduce:
* Sign into an account
* Go to the dashboard
* Click "log out" from the menu
* Revisit the dashboard without signing into another account

Cause: Somehow the requests are being cached, such that a call to get the budgets will return the results of a previous request, though the user is already signed out.

Status: Open

Resolution: Figure out a way to circumvent the caching

# Summary of Items Tested
The following items are outlined in the test specification. We have tested many more aspects of the website without documenting it, but these are perhaps some of the more significant ones.
* The user signing up to the website with an email and password
* The user attempting to sign up with a weak password
* The user signs up and goes through the signup experience to add their budgets and profile information
* The user adds a transaction to their budget
* The user attempts to add an invalid transaction
* The user edits their profile name
* The user edits their pet's name
* The user visits the transaction page
* The user adds a budget from the transaction page
* The user logs out