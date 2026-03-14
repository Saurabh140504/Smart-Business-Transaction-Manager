Project Name : Smart Business Transaction Manager
Author: Saurabh Gopal Chaudhari

PROJECT OVERVIEW

Smart Business Transaction Manager is a simple command line Python project designed to manage small business financial transactions.

The system helps record income and expenses, store them in a CSV file, and perform basic financial analysis such as profit calculation, category analysis, and monthly summaries.

The goal of this project is to practice real world data handling using Python and build a beginner level data analytics style project.

PROJECT UNDERSTANDING

This project simulates a small shop transaction system where:

User can record income and expense transactions
All transactions are stored in a CSV file
Data is loaded automatically when the program starts
Transactions can be viewed, deleted, and analyzed
Financial summaries are generated using Python and pandas

The project focuses on building a structured data management system similar to what small businesses use for tracking daily financial activities.

CORE FEATURES

Add new transaction records
View all saved transactions
Delete transaction using ID
View transactions by selected month
Category level financial analysis
Calculate total income, expense, and net profit
Generate monthly financial summary
Display simple income vs expense chart

TRANSACTION DATA STRUCTURE

Each transaction record contains the following fields:

id → Unique transaction ID
type → Income or Expense
amount → Transaction amount
category → Business category
payment_mode → Payment method used
date → Transaction date
description → Short note about the transaction

CATEGORIES USED

Income Categories

product_sales
wholesale_orders
custom_orders
service_charges
delivery_income

Expense Categories

stock_purchase
shop_rent
electricity_bill
staff_salary
transport_cost
advertisement
misc_expense

These categories represent common financial activities in a small retail business.

PAYMENT MODES

cash
card
net_banking

KEY CONCEPTS PRACTICED

Working with CSV files for data storage
Data manipulation using pandas DataFrame
Grouping and aggregation operations
Input validation and structured user input
Using datetime for date based filtering
Basic data visualization using matplotlib
Designing menu driven CLI programs

LEARNING OUTCOMES

Understood how business transaction data can be structured
Learned how to store and retrieve data using CSV files
Practiced using pandas for simple financial analysis
Improved program structuring using functions
Developed a complete menu driven Python application
Strengthened problem solving skills for data analytics projects

TECHNOLOGIES USED

Python
Pandas
Matplotlib
CSV File Storage
Command Line Interface (CLI)

PROJECT STRUCTURE

Smart-Business-Transaction-Manager

main.py
Business_transactions.csv
README.md
requirements.txt
.gitignore