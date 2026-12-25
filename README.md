Supermarket Billing System

Roll No. - 26011CSEAI0157

## What the project does
This is a C program that makes a bill for a supermarket. You add products, add items to the cart and then checkout to print the receipt. A discount is given on the subtotal (5% above 500, 10% above 1000) and 5% tax is added. 
Edge Cases - It rejects purchase quantities exceeding available stock or <=0 and deducts purchased stock only when checkout is confirmed.

## How to compile and run the program

gcc billing.c -o billing
./billing


## Sample input and output

Input: (1 = add product, 3 = add to cart, 5 = checkout):

1
101
Rice
120
50
3
101
5
5
y


Output:

=========================================
                 RECEIPT
=========================================
Item             Qty     Price     Amount
-----------------------------------------
Rice               5    120.00     600.00
-----------------------------------------
Subtotal:                          600.00
Discount:                           30.00
Tax:                                28.50
-----------------------------------------
FINAL PAYABLE:                     598.50
=========================================
Confirm checkout? (y/n): y
Thank you! Bill paid and stock updated.
