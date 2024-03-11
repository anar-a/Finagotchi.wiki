### Table of Contents
[Overview](https://github.com/anar-a/Finagotchi/wiki/Database-Management-(Supabase-and-Prisma)#overview)  
[Supabase Database Structure](https://github.com/anar-a/Finagotchi/wiki/Database-Management-(Supabase-and-Prisma)#supabase-database-structure)  
[Migrating Supabase Changes to Prisma](https://github.com/anar-a/Finagotchi/wiki/Database-Management-(Supabase-and-Prisma)#migrating-supabase-changes-to-prisma)  
[Writing CRUD Features](https://github.com/anar-a/Finagotchi/wiki/Database-Management-(Supabase-and-Prisma)#writing-crud-features)  

### Overview
We're using Supabase to store our data. Supabase is a service that hosts full Postgres Databases. A deeper look into our database set up is in the Supabase Database Structure. To interact with that data we are going to be using Prisma in our NextJS application. Prisma, allows us to connect to our database in Prisma and allows us to write CRUD operations through out our web application.

### Supabase Database Structure
Our database is comprised of two tables: "budget" and "transaction".  


The budget table is comprised of budget entries that users will set up for themselves. Every budget has a:
- id (ex: 1, this is the primary key to ensure it is unique)
- name (ex: "groceries", will help display which budget this is to the user)
- createdAt (ex: 2024-03-06 18:31:08.748833+00, metadata)
- target (ex: 100, monetary amount of how little they want to spend)
- user (ex: "user123", to identify whose budget this belongs to)

The transaction table is comprised of the transactions that the user has done.
* id (ex: 1, to ensure every transaction is unique)
* createdAt (ex: 2024-03-06 18:31:08.748833+00, metadata)
* description (ex: "purchased weekly food", to provide additional context for the transaction made)
* amount (ex: 10.50, the amount that was spent in that transaction)
* budget (ex: 1, foreign key that associates this transaction with the budget that it affects)

### Migrating Supabase Changes to Prisma  
In order to bring database changes that were made in prisma over to the project you will run the following command in the terminal:  

npx prisma db pull  

### Writing CRUD features  
Writing CRUD Features was based off of the following documentation  
[CRUD Documentation from Prisma](https://www.prisma.io/docs/orm/prisma-client/queries/crud)