# Introduction
This plan specifies the general items tested for Finagotchi, the app/site we've made our project. The application is meant to be a system that encourages better financial decisions and awareness by means of a game. It is proposed to be an alternative to people unmotivated by plain budgeting apps.

This test plan was made with the end user in mind with this being an application. The general process for interacting with our website was considered and tested for. Defects and incidents are written in the test report. The cases are specified in the test specification.

# Terms
* System - the website's back end and front end as a whole. It is a collective term for the infrastructure that keeps Finagotchi functional
* Site - the part of Finagotchi that users interact with - the front end
* User - anyone who might interact with the website - UMKC students, the developers, professors, or our class sponsor. If the website is released in the future, then this term would encapsulate the public.
* User name - not the email that someone signs up with, but rather the name associate with their account profile
* User pet name - the name associated with a user's pet

# Items Tested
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

# Approach
While most of the tests outlined in the specification were done manually, we have also established unit testing with a framework known as Playwright. These unit tests are not numerous but they are a good baseline for us. The manual testing done is meant to cover the most significant website features.

# Pass/fail criteria
The passing criteria for a feature is that it functions as intended. "As intended" is vague, and so some of the test cases in the "Test Specification" document outline what is considered intended, or what criteria signifies a passing test. A failing test is one where the feature does not function properly, or "as intended".

