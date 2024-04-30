# Introduction
This document will illustrates the general architecture for the Finagotchi application. It is meant to give an idea for how the application's various systems are structured and how they interact with each other. 

# High Level Hierarchy

## High Level Diagram
<img src="https://github.com/anar-a/Finagotchi/assets/92618774/51bf817c-0b58-43e1-aa0e-8286813e9116" width=600 />

## Description
Finagotchi uses a 3-tier system architecture, with the unusual aspect of having the front and back-end built using the same framework and delivered from the same server. This framework is Next JS, and it allows us to specify which components and code will be ran on the server or supplied for the client to run itself. Therefore it can securely access the database using server credentials as long as the access is done in a server component. The 3 tier architecture style felt the most natural for us to use for this project. It provides a separation between the front-end, the back-end, and a further separation between the back-end and database. These are our main system components that interact as illustrated.

# Classification

## Front End
As in the description, we have a peculiarity with our system, that being the front and back end are developed in a single code base and are deployed in the same process, which responds to requests for both subsystems. The front end is made using HTML, CSS, and JavaScript. We used Tailwind as our CSS framework. We have found it satisfying to use and convenient. The front end displays everything that the user visually interacts with in the website. This includes our sign up experience, dashboard, transaction page, budget page, and profile modal; they are the core features of our application.
* Sign up experience - an introductory step to setting up a user account. The user supplies a name, their starting budgets and balances, and their pet's name
* Dashboard - the main view for a user to see their pet's and budgets' health. This is where the convenient "Add Transaction" modal resides; it is one of two ways to add transactions.
* Transaction page - A consolidated page to view transactions made against all budgets.
* Budget page - A page to manipulate budgets - old or new. New budgets can be added here or old ones can be edited and deleted.
* Profile modal - A popup view of the user's profile which provides settings to be edited.