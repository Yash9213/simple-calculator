# Simple Calculator

This is a basic Python script that calculates a discounted price for an item based on its cost.

## 🧮 Description

The script takes the **price of an item** as input and applies a discount according to the following logic:

- If the **price** is **greater than or equal to 400**, a **10% discount** is applied.
- Otherwise, a **20% discount** is applied.

## 🚀 Usage

1. Run the Python script:
   ```bash
   python simple_calculator.py
Enter the price of the item when prompted:

yaml
Copy code
enter the price of item: 500
The script will display the discounted price:

Copy code
450.0
🛠️ Example
text
Copy code
Input: 350
Output: 280.0

Input: 600
Output: 540.0
⚠️ Notes
The script assumes valid numeric input.

Discounts are calculated as simple percentage reductions.

🧩 Fixed Version
The original code in the file contains minor syntax errors.
Here’s a corrected version for reference:

python
Copy code
price_of_item = int(input("Enter the price of item: "))

if price_of_item >= 400:
    print(price_of_item - price_of_item / 10)
else:
    print(price_of_item - price_of_item / 20)
Author: Yash Kumar
