# Stock Portfolio Tracker

A command-line Python program that calculates the total value of a stock portfolio, built as **Task 2** for CodeAlpha.

## Features

- Shows the available stocks and their prices
- Accepts stock names in uppercase or lowercase
- Validates stock names and quantities
- Adds up quantities if you enter the same stock more than once
- Displays a summary with total shares and total investment
- Optionally saves the report to `portfolio.txt`

## Available Stocks

| Symbol | Price |
| --- | --- |
| AAPL | $180 |
| TSLA | $250 |
| GOOGL | $140 |
| MSFT | $330 |
| AMZN | $125 |

> Prices are fixed sample values in the code, not live market data.

## Requirements

- Python 3.6 or later
- No external libraries

## How to Run

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
python stock_tracker.py
```

On some systems, use `python3 stock_tracker.py` instead.

## How to Use

1. Enter a stock symbol from the list.
2. Enter the number of shares (a positive whole number).
3. Repeat for other stocks, then type `done`.
4. Choose `y` to save the report, or `n` to exit without saving.

## Sample Report

For 2 shares of AAPL and 1 share of TSLA:

```text
=============================================
         STOCK PORTFOLIO SUMMARY
=============================================
Stock       Qty    Price        Value
---------------------------------------------
AAPL          2 $    180 $        360
TSLA          1 $    250 $        250
---------------------------------------------
Total Shares:             3
Total Investment:         $610
=============================================
```

Saving again overwrites the previous `portfolio.txt`.

## Code Overview

| Function | Purpose |
| --- | --- |
| `get_portfolio()` | Collects and validates user input |
| `build_report()` | Creates the summary and calculates totals |
| `main()` | Runs the program and handles saving |

## Possible Improvements

- Fetch live prices from a stock API
- Export the report as CSV
- Allow removing or editing entries
