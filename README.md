This project is a simple pizza shop billing program created using Python.
It demonstrates how to take user input, validate it, perform calculations, and display a clear receipt.

How It Works
Menu Setup

The program stores pizza sizes and toppings in two separate dictionaries with their respective prices.

Using dictionaries makes it easy to update prices and access them quickly without multiple if-else conditions.

Menu Display

The program loops through these dictionaries to display all available pizza sizes and toppings along with their prices.

This ensures the menu updates automatically if any price changes in the dictionary.

Taking Orders

The user is prompted to choose:

Pizza size (Small, Medium, or Large)

Quantity of pizzas

A topping (e.g., Cheese, Mushroom, Paneer, Chicken)

The program validates each input to ensure it matches available options before continuing.

Bill Calculation

The total pizza cost is calculated as pizza price × quantity.

The topping cost is also calculated as topping price × quantity.

The final bill is the sum of pizza cost and topping cost.

Bill Display

The receipt is printed in a neat format showing:

Pizza size and quantity

Topping chosen

Pizza cost

Topping cost

Final total

This gives the customer a clear breakdown of the charges.

Key Concepts Used
Dictionaries for storing and retrieving prices.

Loops for displaying menu items.

Input validation to prevent invalid selections.

Arithmetic operations for calculating totals.

Formatted output for a clear, user-friendly bill.
