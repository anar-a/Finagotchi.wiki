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

![image](https://github.com/anar-a/Finagotchi/assets/92618774/5f855587-e8b7-420c-9360-4b181d342918)
* After clicking submit on this page, the user has completed the signup process

