## Luke Ragan, Julio Gracida, Anar Agayev, Brandon Zubia

# 1 Introduction
## 1.1 Overview
This document outlines the requirements of the Finagotchi Budgeting App our group is making for the class sponsor, Commerce Bank. It will be a general overview of the requirements, without delving into too many of the finer details.

## 1.2 Goals and Objectives
1. Provide a website for user to budget their finances
2. Make our website an entertaining way to budget
3. Encourage better financial decisions
4. Encourage more conscientious spending

## 1.3 Scope
Finagotchi will be making a budgeting application with imaginary users in mind. While our "customer" is Commerce Bank, as we are making the application for them, we are not expecting it to see public use. However, the imaginary user provides a baseline expectation for who might use our app. It will be a relatively simple budgeting solution that covers the minimum viable product and perhaps reaches some stretch goals.

## 1.6 Assumptions
* The product won't be used commercially
* The final product and feature requirements are relatively relaxed, as long as we fulfill the general requirements provided by Commerce Bank.
* We won't be provided any budget for the project
* Our project will be presented to the customer at the end of the semester. At this point, the minimum viable product is expected to be delivered.

# 2 General Design Constraints
## 2.1 Product Environment
Our website is a completely standalone solution that does not require or depend on any provided environments. It is meant to be its own solution. Perhaps if it was meant to be put into a commercial environment would it need to interact with other systems, such as an active directory for employees or users.

## 2.2 User Characteristics
The specific end user in mind is not exactly known, as something like budgeting can be used by people of all ages. While we believe those familiar with Tamagotchis would find our application familiar, it could be entertaining to anybody. The goal is to enlighten users with a new budgeting experience. Those who may have trouble committing to normal budgeting apps might find the rewarding game more persuasive.

## 2.3 Mandated Constraints
The application must have:
* Login and Register page
* Home page / dashboard
* At least 2 additional pages
* User profile and settings
* 2 stretch goals met

## 2.4 Potential System Evolution
Our phonebook may potentially evolve such that we may release it to the public. This is still something we are considering and don't know for sure, but it could be a fun opportunity to witness our own product as it is received. It would also give us experience in perhaps getting feedback from the public rather than a familiar individual.

# 3 Nonfunctional Requirements
## 3.1 Usability Requirements
For our product to be usable, a new user must be able to operate its main/core functions without additional instructions or guides. In that sense, our application should be relatively self-explanatory. We are hoping to achieve this through UI decisions as well as application structure and flow.

## 3.2 Operational Requirements
To operate, our application requires a server to host it. As of right now, this is simply our local machine, meaning that it is not accessible to an outside source. Our goal is to host it on the cloud. Users will be able to then access it with their phones, laptops, and other computers with an internet connection. The user should be in an environment where they can use the website, such as a room or such.

## 3.3 Performance Requirements
Website usability is tied in with the speed that pages load. As our application is a website, it is important that it responds quickly, otherwise users may become frustrated, find our website unusable, and abandon it. As every user has different levels of patience, it is not simple to establish a baseline for how fast the pages should load. In general, even two seconds becomes a noticeably slow loading time in modern times. As such we would want most of our actions to take 2 seconds maximum to load. Any longer than that is generally unacceptable, and we would hope that most actions would complete within 1 second or less.

## 3.4 Security Requirements
There is no admin dashboard for our application. Since each budget and their transactions are associated with a given user, these pages require users to be signed in. No user should be able to manipulate another user's budget, and so permissions and authorization are required for such a thing.

## 3.5 Safety Requirements
This probably doesn't apply as much to our application because it's simply a website. However, there are a few things users should be careful of. Addiction and games come hand in hand, and we wouldn't want our users to be cripplingly addicted.. TO GETTING #RICH. Which is entirely possible with our budgeting game. This would be a good thing, probably, be we also don't want users to dedicate their lives to their pets. Please exercise caution.

## 3.6 Legal Requirements 
DISCLAIMER: We are not financial advisors.

## 3.9 External Interface
The website is accessed from one place. Perhaps each user's device would be considered an external interface.

# 4 System Features
### Manipulate Budget
Description: The user should be able to add, edit, and delete budgets. The budget should have a name, goal, and the target amount spent. This will be one of the application's main functions.

* Cost: medium
* Risk: low
* Value: high

### Manipulate transactions
This feature relies on the budget feature to be implemented. Once a user can add a budget, they should also be able to add transactions which further reflect on budgets. A transaction should belong to a certain budget, and when added, will deplete how much remains for the target in the aforementioned budget.

* Cost: medium
* Risk: low
* Value: high

### Sign up and Log In
The user should be able to register an account with their email. Their budgets and transactions will be associated with this account. The cost factor for this may get considerably high, as we used a third party provider to host our authentication. Once our monthly active users exceeds 7500, we will start being charged per monthly active user. However, as we do not expect to release this quite yet, there is no associated cost.

* Cost: low, potentially high
* Risk: low
* Value: high

### Edit Profile and Account
The user should be able to edit their account details for personalization purposes.

* Cost: low
* Risk: low
* Value: average
