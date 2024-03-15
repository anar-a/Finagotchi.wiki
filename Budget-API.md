## If you are calling from the front-end, use the functions provided in /actions/budget.ts
For querying from the server, use /db/budget.ts. These are not validated and will return information freely, which can be dangerous. These can't be called directly from the client as they will error

# Front-end Examples
## IMPORTANT! To create a budget, there must exist a USER in the database for the signed in email. This is automatically done when the user is redirected to the signup-experience page. If you want to do it manually, this can be done by calling requestCreateUser() from the front end while signed in. 


This should be added to the signup experience so that it creates a user when the user signs up for the first time, but I'm not sure how to do that yet.

# Creating a budget

```ts      
const budget: BudgetData = {
  description: 'My budget',
  target: 1500,
  spent: 0,
};
const newBudget = await createBudget(budget);
```

## Multiple budgets

```ts
const budgets: BudgetData[] = [
  {
    description: 'Budget One',
    target: 1775,
    spent: 0,
  },
  {
    description: 'Budget Two',
    target: 3000,
    spent: 0, 
  }

]

const newBudgets = await createBudgets(budgets);
```
# Getting budgets
## Getting a specific budget
```ts
const budgetId = 58;
const budget = await getBudget(budgetId);
console.log(budget);
```
## Getting all budgets that a user has
```ts
const budgets = await getBudgets();
console.log(budgets);
```

# Editing a budget
Editing a budget can be done by passing the ID of the budget to edit, along with the entire updated budget object. 

<sub> Note: although the entire object is passed, it will only update certain fields, such as the target, spent, and description. User and created timestamp are not updated. </sub>

```ts
const budgetId = 54;

const budget = await getBudget(budgetId);
if (budget) {
  budget.target = 500;
  const editedBudget = await editBudget(Number(budget.id), budget) // budget.id to get the ID of the budget if it wasnt defined earlier
  console.log(editedBudget) // returns the edited budget if it was successful or undefined
}
```

# Deleting a budget
Pass the ID of the budget to delete. The server will only delete the budget if the user actually has a budget with this ID.

```ts
const budgetId = 54;
const deletedBudget = await deleteBudget(budgetId);
console.log(deletedBudget) // returns the deleted budget info if successfully deleted
```
