

# 💳 ATM Simulator (Python Mini Project)

This is a simple **Python ATM Simulator** that mimics basic ATM operations such as checking balance, depositing money, and withdrawing funds. It demonstrates the use of loops, conditionals, and user input handling in Python.

---

## 🚀 Features

* User-friendly text-based interface
* Check account balance
* Deposit money
* Withdraw money with balance validation
* Option to exit safely

---

## 🧠 How It Works

1. The program starts with an initial balance.
2. The user can choose actions like checking balance, depositing, withdrawing, or exiting.
3. It updates the balance accordingly after each transaction.
4. Ensures sufficient balance before withdrawals.

---

## 📝 Example Code

```python
balance = 10000
while True:
    print("\n1. Check Balance")
    print("2. Deposit")
    print("3. Withdraw")
    print("4. Exit")

    choice = int(input("Enter your choice: "))

    if choice == 1:
        print(f"Your current balance is: ₹{balance}")
    elif choice == 2:
        deposit = float(input("Enter amount to deposit: "))
        balance += deposit
        print(f"₹{deposit} deposited successfully.")
    elif choice == 3:
        withdraw = float(input("Enter amount to withdraw: "))
        if withdraw <= balance:
            balance -= withdraw
            print(f"₹{withdraw} withdrawn successfully.")
        else:
            print("Insufficient balance!")
    elif choice == 4:
        print("Thank you for using our ATM. Goodbye!")
        break
    else:
        print("Invalid choice! Please try again.")
```

---

## ⚙️ Requirements

* Python 3.x
* No external libraries required

---

## ▶️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/atm-simulator-python.git
   ```
2. Navigate to the project directory:

   ```bash
   cd atm-simulator-python
   ```
3. Run the script:

   ```bash
   python atm.py
   ```

---

## 💡 Future Enhancements

* Add PIN verification for user authentication
* Save transaction history to a file
* Introduce multiple user accounts
* Add a GUI using **Tkinter**


