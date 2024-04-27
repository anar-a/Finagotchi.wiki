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