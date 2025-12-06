# Bank & Shopping Management System (C++)

A modular C++ console application that combines **bank account management** with a **shopping and billing system**.  
This project demonstrates concepts such as **classes, objects, friend functions, static members, arrays, encapsulation**, and **modular programming**.  
It is ideal for academic projects, learning OOP, or experimenting with integrated system design.

---

## 🧩 Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Class Design](#class-design)
- [Flow Summary](#flow-summary)
- [File Structure](#file-structure)
- [How to Build & Run](#how-to-build--run)
- [Sample Output](#sample-output)
- [Technical Highlights](#technical-highlights)
- [Future Improvements](#future-improvements)
- [Conclusion](#conclusion)

---

## 🔍 Overview

The **Bank & Shopping Management System** is a command-line application that simulates real-world banking and shopping operations. Users begin by creating a bank account, then access banking functions or proceed to shopping, where they can manage a cart and perform billing.  
Billing requires password/PIN verification and checks available account balance before deducting the purchase amount.

The application is entirely written in **C++**, using three modules:

- `bank.cpp` – Bank account operations  
- `shopping.cpp` – Shopping cart management  
- `mini_main.cpp` – Main program flow integrating both modules  

---

## ⭐ Key Features

### 🏦 Banking Module
- Create new bank account with:
  - Name, Aadhar Number, Address, Email
  - Auto-generated account number
  - Password setup
- Deposit funds
- Withdraw funds (with password verification)
- Check account balance
- Secure PIN-based billing authentication

---

### 🛒 Shopping Module
- Add items to shopping cart (name, price, quantity)
- View all items with item-wise totals
- Delete specific items
- Edit item quantity
- Automatic computation of total bill
- Limited to 20 cart items (static limit)
- Cart resets after successful billing

---

### 💳 Billing System
- Compares total cart value with available bank balance
- Requires PIN/password authentication
- Deducts amount from account balance if valid
- Displays final balance and success message
- Prevents purchase if insufficient funds

---

## 🏗️ System Architecture
```
┌──────────┐
│ User     │
└────┬─────┘
│ Input    │
┌────▼─────┐       ┌────────────────┐
│ Bank     │<------│ Billing Logic  │
│(bank.cpp)│------>│ (friend func.) │
└────▲─────┘       └────────────────┘
│          │
┌────▼─────┐
│ Shopping │
│(shopping.cpp)
└──────────┘
```
The **billing** process is implemented using a `friend` function that has authorized access to both classes.

---

## 🧱 Class Design

### `class bank`
- Maintains account number (static)
- Contains personal details & balance
- Implements password verification
- Provides deposit, withdraw, balance enquiry
- Exposes a friend function for billing

### `class shopping`
- Manages item list (array of 20)
- Tracks total amount using static counter
- Allows add/view/delete/edit cart items
- Provides total bill to billing function
- Resets cart after purchase

---

## 🔄 Flow Summary

1. User launches application  
2. Enters personal details → Account created  
3. Banking Menu appears:
   - Deposit
   - Withdraw
   - Check Balance
   - Go to Shopping
4. Shopping Menu allows:
   - Add item
   - View cart
   - Delete/Edit item
   - Billing
5. During billing:
   - User enters PIN
   - System checks balance
   - Deducts amount or denies transaction
6. After billing → cart resets  
7. User returns to banking menu  

---

## 📂 File Structure
```
├── bank.cpp # Banking class implementation
├── shopping.cpp # Shopping cart class
├── mini_main.cpp # Main control flow and billing
└── README.md # Project documentation

---
```

## 🧪 Sample Output (Illustrative)
```
Enter Aadhar number:
123412341234
Enter name of the Account holder:
John Doe
Enter password to set:
1234
Enter amount to deposit:
5000

----Bank Menu----
1.Deposit 2.Withdraw 3.Balance enquiry 4.Proceed to shopping 5.exit

----Welcome to Shopping----
1.Add to cart 2.View cart 3.Delete item 4.Billing 5.break

Enter item to add:
Laptop
Enter price:
3000
Enter quantity:
1
Item Added Successfully

Enter the pin:
1234
Billing successful! Amount deducted: 3000
Remaining Balance: 2000
Thank You For Shopping


---
```
## 🛠️ How to Build & Run

### **Using g++**
Run this in your terminal:

```bash
g++ mini_main.cpp -o BankShoppingSystem
./BankShoppingSystem

```
## 🧠 Technical Highlights

- **Encapsulation**  
  - User data and bank balance are kept private inside the `bank` class.

- **Friend Function**  
  - Enables controlled and secure interaction between the `bank` and `shopping` modules for billing.

- **Static Members**  
  - Auto-incrementing account numbers in the banking system.  
  - Shopping cart item count managed globally within the `shopping` class.

- **Modular C++ Design**  
  - Logic is split across multiple source files (`bank.cpp`, `shopping.cpp`, `mini_main.cpp`) for better organization and maintainability.

- **Array-Based Cart**  
  - Uses a fixed-size array to store cart items, demonstrating structured data handling in C++.

- **Input Validation**  
  - Basic checks to prevent invalid operations such as overdrafts or billing with insufficient balance.

---

## 🚀 Future Improvements

- Convert in-memory data to **file-based persistent storage** (save and load accounts and carts).
- Add a **product catalog** instead of manually typing item names and prices.
- Implement **multiple users/accounts** with a simple login system.
- Use **`std::vector`** instead of static arrays for dynamic cart management.
   
 ## 🏁 Conclusion
- This C++ mini project demonstrates:
  - Object-oriented programming
  - Real-world system simulation
  - Bank + shopping integration
  - Use of structures, classes, friend functions
  - Menu-driven console operations
  



