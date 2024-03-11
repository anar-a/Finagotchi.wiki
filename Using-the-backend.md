## If you are calling from the front-end, use the functions provided in /actions/budget.ts
For querying from the server, use /db/budget.ts. These are not validated and will return information freely, which can be dangerous. These can't be called directly from the client as they will error

# Front-end Examples
## Creating a budget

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

# Editing a budget
Editing a budget can be done by passing the ID of the budget to edit, along with the entire updated budget object. 

<sub> Note: although the entire object is passed, it will only update certain fields, such as the target, spent, and description. User and created timestamp are not updated. </sub>

```ts

const budget = await getBudget(53);
if (budget) {
  budget.target = 500;
  const editedBudget = await editBudget(53, budget)
  console.log(editedBudget) // returns the edited budget if it was successful or undefined
}
```
