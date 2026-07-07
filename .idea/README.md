# 🏦 Banking System using Java Exception Handling

A **console-based Banking System** developed in Java that demonstrates **Object-Oriented Programming (OOP)** concepts and **Exception Handling**. The application allows users to perform basic banking operations such as deposit, withdrawal, account search, and money transfer while handling invalid operations through custom exceptions.

---

## 📌 Project Overview

This project simulates a simple banking system where multiple bank accounts are managed by a bank. It focuses on implementing Java exception handling using both built-in and user-defined exceptions.

---

## 🚀 Features

- Create and manage bank accounts
- Search account using account number
- Deposit money
- Withdraw money
- Transfer money between accounts
- Display account details
- Validate user inputs
- Custom exception handling

---

## 🛠 Technologies Used

- Java
- Object-Oriented Programming (OOP)
- Exception Handling
- Arrays
- Console-based Application

---

## 📂 Project Structure

```
Banking-System/
│
├── banking
│   ├── app
│   │   ├── Bank.java
│   │   └── BankApp.java
│   │
│   └── exception
│       ├── BankAccount.java
│       ├── InvalidAccountException.java
│       ├── InvalidAmountException.java
│       ├── InsufficientBalanceException.java
│       └── DailyLimitExceededException.java
│
└── README.md
```

---

## 📚 Concepts Used

- Classes & Objects
- Encapsulation
- Constructors
- Arrays
- Exception Handling
- Custom Exceptions
- Method Overloading
- Packages
- Scanner Class

---

## ⚠ Exception Handling

### Built-in Exceptions
- InputMismatchException

### User-Defined Exceptions

| Exception | Description |
|----------|-------------|
| InvalidAccountException | Thrown when an account number does not exist. |
| InvalidAmountException | Thrown when the deposit or withdrawal amount is invalid. |
| InsufficientBalanceException | Thrown when the account balance is insufficient. |
| DailyLimitExceededException | Thrown when the withdrawal exceeds the daily limit. |

---

## 📋 Banking Operations

### Deposit

- Deposit amount into an account
- Amount must be greater than zero

### Withdraw

- Withdraw amount from an account
- Checks:
  - Valid amount
  - Daily withdrawal limit
  - Sufficient balance

### Transfer

- Transfer amount from one account to another
- Uses withdrawal validation before transferring

### Search Account

- Search account using account number

### Display

Displays:

- Account Number
- Account Holder Name
- Current Balance

---

## ▶ Sample Output

```
Enter Sender Account Number : 101
Enter Receiver Account Number : 102
Enter Amount : 5000

Withdraw Successful
Current Balance : 75000.0

Transfer Successful

Sender Details
-------------------------
Account Number : 101
Account Holder : Ramesh
Balance        : 75000.0

Receiver Details
-------------------------
Account Number : 102
Account Holder : Suresh
Balance        : 55000.0
```

---

## ❌ Exception Examples

### Invalid Amount

```
Enter Amount : -1000

InvalidAmountException:
Deposit amount must be greater than zero.
```

---

### Insufficient Balance

```
Enter Amount : 100000

InsufficientBalanceException:
Insufficient Balance.
```

---

### Invalid Account

```
Account Not Found
```

---

### Daily Limit Exceeded

```
Daily Limit Exceeded.
```

---

## 💻 How to Run

### Clone the Repository

```bash
git clone https://github.com/<your-username>/BankAccount.git
```

### Open Project

Open the project in:

- IntelliJ IDEA
- Eclipse
- VS Code

### Compile

```bash
javac banking/app/*.java banking/exception/*.java
```

### Run

```bash
java banking.app.BankApp
```

---

## 🎯 Learning Outcomes

- Understanding Java Exception Handling
- Creating Custom Exceptions
- Using try-catch-finally
- Using throw and throws
- Package Organization
- Object-Oriented Programming Concepts
- Banking System Simulation

---

## 📖 Future Enhancements

- File Handling for account storage
- Login Authentication
- Interest Calculation
- Transaction History
- Menu-driven Application
- JDBC Database Integration
- GUI using Java Swing/JavaFX

---

## 👩‍💻 Author

**Kavitha Selvam**

GitHub: https://github.com/kavizzk

---

## ⭐ If you found this project useful, give it a star on GitHub!
