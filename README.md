Smart Inventory Mutation Tracker

Overview:
This program simulates a warehouse inventory system and analyzes how shallow and deep copy behave when data is modified.

Data Structure:
The inventory is stored as a list of dictionaries. Each item contains a nested details dictionary with price, stock, and supplier rating.

Functions:
The program uses three main functions to create inventory, apply discount and stock changes, and compare original and modified data.

Copy Methods:
A shallow copy and a deep copy are created from the original inventory. The shallow copy shares inner references, while the deep copy is fully independent.

Mutation Process:
A custom rule is applied using the roll number. Only the item at index (roll number % length of inventory) is modified. The price is reduced by 10 percent and stock is increased.

Analysis:
The program compares original data with both copies. It checks which items changed and which remained the same, and counts them.

Behavior Difference:
In shallow copy, nested dictionaries are shared. When price or stock is modified in the copy, the original data also gets affected. In deep copy, all nested structures are copied independently, so the original remains unchanged.

Shallow Copy Issue:
Shallow copy fails to isolate changes because it copies only the outer structure. Inner objects like the details dictionary still point to the same memory. So modifying copied data also modifies original data.

Output:
The program displays original inventory, shallow copy result, deep copy result, differences observed, and tuple summary showing number of changed and unchanged items.
