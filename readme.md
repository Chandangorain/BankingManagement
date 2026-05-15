# Banking Management System

A simple console-based banking management system implemented in Java with MVC pattern. This application allows users to create accounts, deposit money, withdraw funds, check balances, and persist account data to a file.

## Features

- **Create Account**: Create a new bank account with a unique account number and name.
- **Deposit**: Add money to an existing account.
- **Withdraw**: Withdraw money from an account (if sufficient balance is available).
- **Check Balance**: View the current balance of an account.
- **Data Persistence**: Account data is saved to and loaded from a text file (`accounts.txt`).

## Project Structure

- `Account.java`: Represents a bank account with account number, name, and balance. Includes methods for deposit and withdrawal.
- `BankController.java`: The main controller class that handles the application logic, menu navigation, and data persistence.
- `BankView.java`: Handles user interface interactions via the console, including displaying menus and collecting user input.
- `accounts.txt`: A text file that stores account data in CSV format (accountNumber,name,balance).
- `readme.md`: This file, containing project documentation.

## How to Run

1. Ensure you have Java installed on your system (JDK 8 or higher recommended).
2. Compile the Java files:
   ```
   javac Account.java BankView.java BankController.java
   ```
3. Run the application:
   ```
   java BankController
   ```
4. Follow the on-screen menu to interact with the banking system.

## Usage

Upon running the application, you'll see a menu with the following options:

1. **Create Account**: Enter an account number and name to create a new account.
2. **Deposit**: Enter an account number and amount to deposit money.
3. **Withdraw**: Enter an account number and amount to withdraw money (if balance allows).
4. **Check Balance**: Enter an account number to view the current balance.
5. **Exit**: Save data and exit the application.

Account data is automatically saved to `accounts.txt` after each transaction and loaded when the application starts.

## Data Format

The `accounts.txt` file stores account information in the following format:
```
accountNumber,name,balance
```

Example:
```
1234,John Doe,100.50
5678,Jane Smith,250.00
```

## Requirements

- Java Development Kit (JDK) 8 or higher
- Basic understanding of console applications

