# BudgetTrack

[Watch the demo](https://youtu.be/F5100HUN504) · [Expense screen](frontend/src/views/HomeView.vue) · [Dashboard](frontend/src/views/DashboardView.vue)

BudgetTrack helps users see where their money goes. Record a purchase, filter expenses by month and category, and compare spending across categories in the dashboard.

## My contributions

For this ISE304 team project, I worked on [creating, editing, deleting and filtering expenses](https://github.com/civandemr/ISE304-BudgetTrack/commit/ecbf07eecbef46cb825a10779bb40324c05883de) and [fixed the edit dialog and improved chart colors](https://github.com/civandemr/ISE304-BudgetTrack/commit/c39bf8402c56d6c2898a2fc249704be00f309be8).

## How it works

The Vue 3 client uses Axios to call an Express REST API and Chart.js to visualize spending. The [service layer](backend/src/services/expenseService.js) checks that each expense has a title and a positive amount. The [repository](backend/src/repositories/expenseRepository.js) uses Mongoose to store expenses and a MongoDB aggregation to calculate totals by category.

## Run locally

Start MongoDB locally and install Node.js 22 with npm. From the project root, start the API in one terminal.

```sh
cd backend
npm install
cp -n .env.example .env
npm start
```

Check [the API](http://localhost:3000/), then run the client in a second terminal from the project root.

```sh
cd frontend
npm install
npm run dev
```

Open [BudgetTrack](http://localhost:5173). The client expects the API on port 3000. This local demo has no user authentication. Use sample expenses.

## API Endpoints

Base URL: `http://localhost:3000/api`

- `GET /expenses` list all expenses
- `POST /expenses` create expense
- `PUT /expenses/:id` update expense
- `DELETE /expenses/:id` delete expense
- `GET /summary` dashboard summary data

### Expense Payload

```json
{
  "title": "Starbucks Coffee",
  "amount": 85,
  "category": "Food",
  "date": "2026-01-14"
}
```
