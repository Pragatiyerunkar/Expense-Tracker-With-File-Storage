A simple Python command-line application to help you manage and track your daily expenses by category.

 Features

- Set monthly budgets for 5 categories: Housing, Food & Groceries, Transportation, Healthcare, and Shopping/Entertainment
- Add daily expenses with date, category, amount, and an optional note
- View all recorded expenses in a clean list format
- Get a summary showing total spending, budget vs actual, and overspending alerts
- Visual bar chart of spending distribution using `matplotlib`
- Predicts your next 7 days of spending based on past data
- All data is automatically saved and loaded using a CSV file

 Technologies Used

- Python 3
- `csv` module – for file-based data storage
- `matplotlib` – for bar chart visualization
- `collections.defaultdict` – for category-wise data grouping
- `datetime` – for date tracking

 Project Structure

```
expense_tracker/
│
├── expenses.csv        # Auto-generated data file
└── expense_tracker.py  # Main program file
```



 Menu Options

```
1. Set Monthly Budgets (Category-wise)
2. Add Expense
3. View ALL Expenses
4. Generate Summary (with Graph)
5. Predict Next Week Expense
6. Exit
```

