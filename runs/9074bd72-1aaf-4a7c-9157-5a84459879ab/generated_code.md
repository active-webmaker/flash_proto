```python
import json
import os
import csv
from collections import defaultdict
from datetime import datetime

def load_data(input_source):
    data = []
    if os.path.exists(input_source):
        with open(input_source, mode='r', encoding='utf-8') as file:
            reader = csv.reader(file)
            for row in reader:
                if len(row) != 3:
                    raise ValueError("CSV 파일의 각 행은 날짜, 항목, 금액이 필요합니다.")
                try:
                    date_str, category, amount_str = row
                    date = datetime.strptime(date_str, '%Y-%m-%d')
                    amount = int(amount_str)
                    data.append((date, category, amount))
                except ValueError:
                    raise ValueError(f"잘못된 입력 형식: {row}")
    else:
        for line in input_source.splitlines():
            if line.strip() == "":
                continue
            parts = line.split(',')
            if len(parts) != 3:
                raise ValueError("입력은 날짜, 항목, 금액의 형식을 따라야 합니다.")
            try:
                date_str, category, amount_str = parts
                date = datetime.strptime(date_str.strip(), '%Y-%m-%d')
                amount = int(amount_str.strip())
                data.append((date, category.strip(), amount))
            except ValueError:
                raise ValueError(f"잘못된 입력 형식: {line}")
    return data

def summarize_expenses(data):
    monthly_totals = defaultdict(int)
    category_totals = defaultdict(int)
    
    for date, category, amount in data:
        month_key = date.strftime('%Y-%m')
        monthly_totals[month_key] += amount
        category_totals[category] += amount

    top_expenses = sorted(data, key=lambda x: x[2], reverse=True)[:5]
    return monthly_totals, category_totals, top_expenses

def save_summary(monthly_totals, category_totals, top_expenses, filename='summary.json'):
    summary = {
        'monthly_totals': dict(monthly_totals),
        'category_totals': dict(category_totals),
        'top_expenses': [{'date': d.strftime('%Y-%m-%d'), 'category': c, 'amount': a} for d, c, a in top_expenses]
    }
    with open(filename, 'w', encoding='utf-8') as f:
        json.dump(summary, f, ensure_ascii=False, indent=4)

def main(input_source):
    try:
        data = load_data(input_source)
        if not data:
            raise ValueError("입력 데이터가 없습니다.")
        monthly_totals, category_totals, top_expenses = summarize_expenses(data)
        print("Monthly Totals:\n", monthly_totals)
        print("Category Totals:\n", category_totals)
        print("Top 5 Expenses:\n", top_expenses)
        save_summary(monthly_totals, category_totals, top_expenses)
    except Exception as e:
        print(f"Error: {e}")

if __name__ == "__main__":
    input_source = input("Enter expenses (or CSV file path): ")
    main(input_source)
```