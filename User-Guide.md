# Introduction
Finagotchi is an app aimed at providing an entertaining interface to budgeting for users that may have trouble or disinterest using conventional means. By giving people pets and making it a game, they may feel more connected to their budgets in various ways.

With Finagotchi you can create, edit, delete, and adjust budget values. Transactions can be added to the budgets and then reflect on the budget status. As a budget nears its goal, the pet's health will go down. If many budgets are over expended, the pet's health will go to red and it will become unhappy, playing a crying animation.

# Getting Started
System requirements:
* Access to a modern web browser
* A desktop/laptop (not mobile) device for now. The website may be made more reactive to mobile browsers later

# Quick Start 

Finagotchi is not currently publicly accessible. If in the future it is, it will be as easy to access as opening a web browser and navigating to the Finagotchi domain - perhaps Finagotchi.com

For now, the server may be set up locally by following these steps:
1. Open the github repo
2. Clone the repo to your local machine
3. Run "npm install"
4. Once finished, run "npm run dev". This will run the front and back end.

Some environment variables are necessary to get the server running. These are stored in the .env file, which is not publicly accessible in this repository due to security reasons. These include credentials for auth0 and our database.

# Opening the website 

* Open a web browser such as Google Chrome, Microsoft Edge, or Firefox. Finagotchi is compatible with any of these.
* Navigate to the domain where Finagotchi is hosted

![image](https://github.com/anar-a/Finagotchi/assets/92618774/151e6f92-756c-401e-b2a3-0ec9e525a84d)

# Creating an account
* Once the home page is open, there will be a navigation bar at the top
* Click the sign up button. A new page should open, requesting an email and password

<img src="https://github.com/anar-a/Finagotchi/assets/92618774/eabcf4e0-cced-4978-9a58-69898a39fda7" width=350 />


# Creating initial budgets, setting the account profile name, and pet name
* After an account is created, the user will be redirected to the signup-experience
* Here, the user may enter a few details regarding their profile

![image](https://github.com/anar-a/Finagotchi/assets/92618774/b45f17be-fe85-42a9-859f-bb422ef5e162)
* Type in the name for your user profile
* Then proceed to type in a budget's name, its target goal, and current balance
* More than one budget may be added by clicking the "add budget" button
* A budget may be removed by clicking the remove button
* The next page will provide a field to enter the pet's name

<img src="https://github.com/anar-a/Finagotchi/assets/92618774/5f855587-e8b7-420c-9360-4b181d342918" width=350 />

After clicking submit on this page, the user has completed the signup process

# Adding a transaction from the dashboard
The user's dashboard page should look something like this:

<img src="https://github.com/anar-a/Finagotchi/assets/92618774/08f0e052-8534-4316-b2f6-e8c193975d42)" width=450 />

### The carousel at the top shows the state of the current budgets
To manipulate these budgets, we may add transactions. The following button will make a modal pop up when clicked:
![image](https://github.com/anar-a/Finagotchi/assets/92618774/db0a60a5-e7e7-4d11-be17-c75bf769d283)

The modal provides fields relevant to a transaction. Its name, the amount incurred, and the budget it is aimed at.
![image](https://github.com/anar-a/Finagotchi/assets/92618774/24387e54-57fd-4e59-8ed4-999669f7d318)

A transaction right before it is added might look like the following:
![image](https://github.com/anar-a/Finagotchi/assets/92618774/15d654b1-6d0e-4094-93c5-e0720b25f19c)

Clicking add will finalize the process. The carousel should update to reflect the changed budget.

# Viewing transactions from the transaction page
On the left menu of the dashboard, there is a button that says "transaction":

![image](https://github.com/anar-a/Finagotchi/assets/92618774/55a828c3-9ade-4b46-bcb4-737707d532b7)

 Clicking it will direct the user to the transactions page.

![image](https://github.com/anar-a/Finagotchi/assets/92618774/640fde8f-404c-4db0-b690-190ff97a8fc6)

* This page shows a list of all the transactions made regardless of budget
* Using the fields at the top, it may also be an avenue to add more transactions

# Manipulating budgets after the signup experience
After the signup experience, there is a dedicated place to add new budgets or edit or delete existing ones. From the same left menu on the dashboard, clicking the "budget" button with a money bag icon directs the user to the budget page.

![image](https://github.com/anar-a/Finagotchi/assets/92618774/f7f7b55f-52d6-4e01-b26d-2dc2bfd957cf)

This page displays budgets and their balances.

Clicking the pencil icon on one of the budgets will bring up a menu which is used for manipulation options.

![image](https://github.com/anar-a/Finagotchi/assets/92618774/9ede5b0a-0dae-46d7-a383-e36f9d587aa4)

# Signing out
On the dashboard left-hand side menu, there is a button with text "Log Out". 

![image](https://github.com/anar-a/Finagotchi/assets/92618774/73b5ca00-a0d8-4a41-8cfe-5401210829b0)

Clicking this button will sign the user out and redirect them to the home page.

# Glossary
* User - the entity operating the website at a given moment
* Budget - a user's financial goal and obligation including a name, target, and amount currently spent
* Transaction - a charge made in relation to a budget that reflects on its status


