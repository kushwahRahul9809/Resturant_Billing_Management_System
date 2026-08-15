🍽️ Restaurant Billing System

A desktop-based Restaurant Billing System built with Python and Tkinter. The application provides a graphical interface for entering customer details, selecting item quantities, calculating category-wise prices and taxes, and generating a formatted bill.

📸 Application Screenshot

<img width="1678" height="910" alt="Output" src="https://github.com/user-attachments/assets/f40c77b1-5e6e-4f38-b3ba-d03b83e9df27" />




📌 Project Overview

This project is a GUI billing application implemented using Python's built-in Tkinter library. It contains:

Customer name and contact number fields

Automatically generated bill number

Menu sections for different food/product categories

Quantity input fields for 21 items

Category-wise price calculation

Category-wise tax calculation

Formatted bill display

Clear/reset functionality

Exit functionality

The application window is created with Tkinter and configured as a 1350 × 700 desktop interface. The source code uses random.randint() to generate a four-digit bill number.

🛠️ Technologies Used

Technology

Purpose

Python

Application development

Tkinter

Graphical User Interface

Random

Automatic bill number generation

OS / Sys

Python standard-library imports

No external Python package is required for the application's GUI.

✨ Features

1. Customer Details

The application accepts:

Customer Name

Contact Number

Bill Number

The bill number is automatically initialized with a random four-digit value.

2. Menu & Quantity Entry

The interface provides quantity fields for three displayed sections:

Starter

Samosa

Paneer Tikka

Chicken Tikka

Vegetable Pakora

Papdi Chaat

Tomato Soup

Masala Papad

Main Course

Butter Chicken

Pasta

Basmathi Rice

Paneer Masala

Palak Paneer

Daal

Chole Bhuture

Snacks

Noodles

Aloo Tikki Chaat

Dahi Vada

Pav Bhaji

Bhel Puri

Soup

Pokara

3. Billing Calculation

The application calculates totals using predefined item prices and quantity entered by the user.

The source code applies:

5% tax to the first category total

1% tax to the second category total

10% tax to the third category total

The final bill combines the three category totals and their calculated taxes.

4. Bill Generation

The Total Bill action generates a formatted bill containing:

Bill number

Customer information

Product

Quantity

Price

Category taxes

Total bill amount

5. Clear Fields

The Clear Field button resets the entered quantities, customer information, bill number, totals, taxes, and bill display.

6. Exit

The Exit button closes the Tkinter application.

💰 Pricing & Tax Logic

The pricing logic in the source code uses the following values:

Category

Example Price Calculation

Tax

First category

Quantity × predefined item price

5%

Second category

Quantity × predefined item price

1%

Third category

Quantity × predefined item price

10%

The final bill is calculated as:

Total Bill =
Category 1 Total
+ Category 2 Total
+ Category 3 Total
+ Category 1 Tax
+ Category 2 Tax
+ Category 3 Tax

📂 Project Structure

Restaurant-Billing-System/
│
├── Resturant_Billing_Management_system.py
├── Output.png
└── README.md

▶️ How to Run

Step 1: Install Python

Download and install Python 3.x from the official Python website.

Step 2: Clone the Repository

git clone <your-repository-url>
cd Restaurant-Billing-System

Step 3: Run the Application

python Resturant_Billing_Management_system.py

The Restaurant Billing System GUI will open in a new window.

🧾 How to Use

Enter the Customer Name.

Enter the Contact Number.

Review the automatically generated Bill Number.

Enter quantities for the required menu items.

Click Total Bill.

Review the generated bill in the Bill Area.

Use Clear Field to start a new bill.

Use Exit to close the application.

🧠 Project Concepts Demonstrated

This project demonstrates practical use of:

Object-oriented programming with Python classes

Tkinter GUI development

Label, Entry, Button, Frame, LabelFrame, Text, and Scrollbar

StringVar and IntVar

Event-driven programming

Functions and methods

Conditional statements

Arithmetic calculations

Formatted text output

Basic billing and tax computation

🔍 Main Class & Functions

The main application is implemented through the Bill_App class.

Important methods/functions include:

Function / Method

Purpose

__init__()

Creates and configures the GUI

total()

Calculates category totals, taxes, and final bill

intro()

Initializes the bill display

billarea()

Displays selected products and final bill information

clear()

Resets application fields

exit1()

Closes the application

⚠️ Notes

The project is a desktop GUI billing application intended for learning and demonstration purposes. The current source code contains some naming inconsistencies between the displayed menu labels and internal variable/bill names; these do not change the overall purpose of the project but could be cleaned up in a future version.

🚀 Future Improvements

Possible enhancements include:

Add a database for storing bills

Add invoice printing

Add PDF invoice generation

Add date and time to bills

Add search for previous bills

Add inventory/stock management

Add login/authentication

Add editable menu prices

Add discount and GST options

Improve responsive GUI layout

Add receipt export functionality

Add sales reports and analytics

👨‍💻 Author

Rahul Kushwaha

This project was developed as a Python GUI project to demonstrate a practical restaurant billing workflow.

📄 License

This project is available for educational and personal project use. Add your preferred open-source license if you plan to distribute the project publicly.
