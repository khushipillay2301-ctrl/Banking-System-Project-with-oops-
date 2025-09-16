Banking System Project (Python)

 Overview

The Banking System Project is a Python-based application that simulates essential banking operations like creating accounts, depositing money, withdrawing funds, and checking balances.

This project was built to demonstrate the Object-Oriented Programming (OOP) principles in Python — Encapsulation, Inheritance, Polymorphism, and Abstraction — by connecting them with a real-world scenario of banking.

It is beginner-friendly and helps understand how OOP can simplify the design of complex systems.

 Objectives

Implement OOP concepts in a practical project.

Provide a modular structure where different types of accounts can be added easily.

Demonstrate data security and encapsulation for sensitive information (like balance).

Showcase method overriding (polymorphism) for specialized account operations.

Simulate a real-life banking experience with simple Python classes and methods.

 Features

✔️ Create new bank accounts with account number, holder name, and opening balance.

✔️ Deposit money into an account.

✔️ Withdraw money with balance validation.

✔️ Check account balance anytime.

✔️ Encapsulation: Private variables secure account details.

✔️ Inheritance: Specialized accounts (e.g., SavingsAccount, CurrentAccount).

✔️ Polymorphism: Overridden methods for different account behaviors.

✔️ Abstraction: Organized structure hiding unnecessary complexity.

Project Structure
BankingSystem/
│── bank_account.py      # Base class: BankAccount
│── savings_account.py   # Derived class: SavingsAccount
│── current_account.py   # Derived class: CurrentAccount (optional)
│── main.py              # Main file to run the program
│── README.md            # Documentation

 Code Explanation
  Base Class: BankAccount
class BankAccount:
    def __init__(self, acc_no, holder_name, balance=0):
        self.acc_no = acc_no
        self.holder_name = holder_name
        self.__balance = balance   # Encapsulation

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            print(f"Deposited {amount}. New Balance = {self.__balance}")
        else:
            print("Invalid deposit amount")

    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
            print(f"Withdrawn {amount}. Remaining Balance = {self.__balance}")
        else:
            print("Insufficient balance or invalid amount")

    def get_balance(self):
        print(f"Current Balance = {self.__balance}")


✔ Implements encapsulation by keeping __balance private.

✔ Provides deposit, withdraw, and balance inquiry methods.


 Derived Class: SavingsAccount
class SavingsAccount(BankAccount):
    def __init__(self, acc_no, holder_name, balance=0, interest_rate=0.05):
        super().__init__(acc_no, holder_name, balance)  # Inheritance
        self.interest_rate = interest_rate

    def add_interest(self):
        interest = self.get_balance() * self.interest_rate
        self.deposit(interest)
        print(f"Interest added: {interest}")


✔ Inheritance from BankAccount.

✔ Adds unique feature — interest calculation.

 Execution Example (main.py)
acc1 = SavingsAccount(101, "Khushi", 5000)

acc1.deposit(2000)     # Deposited 2000. New Balance = 7000
acc1.withdraw(3000)    # Withdrawn 3000. Remaining Balance = 4000
acc1.get_balance()     # Current Balance = 4000

 Tech Stack

Language: Python 

Concepts: OOP (Encapsulation, Inheritance, Polymorphism, Abstraction)

 Learning Outcomes

Gained practical knowledge of OOP in Python.

Learned to design scalable and reusable code.

Understood data security with encapsulation.

Explored real-world banking workflows in code.

 Acknowledgment

This project was created as part of my Python learning journey with Innomatics Research Labs.
Special thanks for providing guidance and mentorship throughout the project.

 License

This project is open-source and available under the MIT License.

 Feel free to fork this repo, raise issues, or suggest improvements!
 

