```python
import csv
import json
from collections import defaultdict

def parse_input(data_source):
    transactions = []
    try:
        if data_source.endswith('.csv'):
            with open(data_source, 'r') as file:
                reader = csv.reader(file)
                for row in reader:
                    if row and len(row) == 3:
                        date, category, amount = row
                        transactions.append((date, category, int(amount)))
                    else:
                        raise ValueError("Invalid CSV format")
        else:
            lines = data_source.strip().splitlines()
            for line in lines:
                if line:
                    parts = line.split(',')
                    if len(parts) == 3:
                        date, category, amount = parts
                        transactions.append((date, category, int(amount)))
                    else:
                        raise ValueError("Invalid input format")
    except (ValueError, FileNotFoundError) as e:
        raise ValueError(f"Error processing input: {e}")
    return transactions

def process_expenses(transactions):
    if not transactions:
        raise ValueError("Input cannot be empty")

    month_totals = defaultdict(int)
    category_totals = defaultdict(int)
    expenses = []

    for date, category, amount in transactions:
        month = date[:7]
        month_totals[month] += amount
        category_totals[category] += amount
        expenses.append((date, category, amount))

    top_expenses = sorted(expenses, key=lambda x: x[2], reverse=True)[:5]
    
    return month_totals, category_totals, top_expenses

def save_summary(month_totals, category_totals, top_expenses, filename="summary.json"):
    summary = {
        "month_totals": dict(month_totals),
        "category_totals": dict(category_totals),
        "top_expenses": top_expenses
    }
    with open(filename, 'w') as json_file:
        json.dump(summary, json_file, ensure_ascii=False, indent=4)

if __name__ == "__main__":
    try:
        input_data = input("Enter expenses or CSV file path: ")
        transactions = parse_input(input_data)
        month_totals, category_totals, top_expenses = process_expenses(transactions)
        print("월별 총액:", dict(month_totals))
        print("카테고리별 총액:", dict(category_totals))
        print("가장 큰 지출 Top 5:", top_expenses)
        save_summary(month_totals, category_totals, top_expenses)
    except ValueError as e:
        print(f"Error: {e}")
```