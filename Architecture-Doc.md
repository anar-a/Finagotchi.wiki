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

## Back End
The back end is written in JavaScript. It has the API calls for users to interact with the system. It also interacts with the database which holds all user and system data. The following are some web API calls that our back end gives:
### User
* Get the user
* Request to create a user
* Edit the user's information
### Budget
* Create a budget
* Create multiple budgets at once
* Retrieve a user's budgets
* Retrieve a specific budget by ID
* Edit a budget
* Delete a budget
### Transaction
* Add a transaction
* Retrieve all of a user's transactions
### Pet
* Get a user's pet
* Edit a user's pet

These are the API calls exposed directly to the user. More functions exist to manipulate the data for the above core data categories, but they are meant to be secured and thus not publicly accessible.

## Database
Our database is hosted in the cloud by Supabase. It was free and convenient for us to use as we are accessing it from different computers during development. The database itself is based on and interacted with using PostgreSQL, an open source alternative to MySQL. The database holds entity tables as described in the back end category above; it includes persistent data for the users, transactions, budgets, and pets. This data is integral for our application to function. I am unsure of how the data is exactly stored on the disk by PostgreSQL, however it certainly makes optimizations for data retrieval to be extremely quick even at scale.

# Process View
As far as I am aware, Node, which Next JS runs on, is single threaded by default. This is apparently a decision made with performance in mind, which is meant to provide various optimizations by removing the overhead of context switching and memory allocations. JavaScript is an event-based language. This, along with some various other behaviors, make it seem as if the system is running concurrently. We - the developers - have not had any performance issues thus far regarding threads or hangup. We can all access the website and interact with it simultaneously as one normally would browse a website. As for the database, it has its own optimizations made by the open source community. Databases are meant to be capable of making thousands of queries per second. With modern technologies like Docker and Kubernetes, the approach seems to be leaning towards making more instances of the application in order to scale it.