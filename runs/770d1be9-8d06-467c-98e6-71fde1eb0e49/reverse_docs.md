```markdown
# Expense Tracker Module Documentation

## Module Map
The module is comprised of the following functions:
- `parse_input(data_source)`: Processes the user input to extract transaction data.
- `process_expenses(transactions)`: Computes the monthly totals, category totals, and identifies the top expenses.
- `save_summary(month_totals, category_totals, top_expenses, filename="summary.json")`: Saves the computed statistics into a JSON file.

## Data Flow
1. **Input Phase**:
   - User provides input which can be either in plain text format (date, category, amount) or a CSV file path.
   - Input is passed to `parse_input()`.

2. **Parsing Phase**:
   - `parse_input()` checks the input type.
   - If it's a CSV, it reads the file and parses each row ensuring the correct format (date, category, amount).
   - If it's plain text, it splits each line on commas and checks the format.
   - Transactions are collected into a list of tuples: `(date, category, amount)`.

3. **Processing Phase**:
   - The list of transactions is sent to `process_expenses()`.
   - For each transaction:
     - Amounts are aggregated into monthly and category totals.
     - A list of all expenses is compiled.
   - The top 5 largest expenses are determined and returned.

4. **Output Phase**:
   - The results, including monthly totals, category totals, and top expenses, are printed to the console.
   - The output data is formatted into a dictionary and passed to `save_summary()` which writes it to `summary.json`.

## Invariants
- Input data must always be correctly formatted. Each transaction must contain a date, a category, and a valid integer amount.
- The program must never proceed with an empty transaction list.
- The output file `summary.json` must be created if it does not already exist.
- The results must be consistent: the monthly and category totals must accurately reflect the input data processed.

## Failure Modes
- Input Errors:
  - If the input is empty or incorrectly formatted (such as missing fields), a **ValueError** is raised with a clear error message.
  - If the CSV file does not exist, a **FileNotFoundError** is raised.

- Output Errors:
  - Any failure when writing to the output file should be caught and reported.

- Performance Issues:
  - The program must complete processing within 1 second for the given inputs as per the success criteria.
```