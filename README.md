PyTrack: Advanced Expense & Savings Toolkit
PyTrack is a robust, zero-dependency Command Line Interface (CLI) application built with Python. It provides a professional-grade solution for tracking daily expenditures and managing savings goals with local data persistence.

🚀 Key Features
Dual-Stream Tracking: Separate ledgers for Expenses and Savings to keep your financial goals distinct from daily spending.

Navigation Escape Hatch: Type 'q' at any prompt to immediately return to the main menu—no more getting "trapped" in sub-menus.

Data Integrity Verification: A "Review & Confirm" loop ensures your data is 100% correct before it is committed to the disk.

Resilient File Parsing: Advanced error handling to skip empty lines or corrupted data in your CSV files.

Zero Dependencies: Runs on any system with Python 3.10+ using only the Standard Library.

🛠️ Technical Stack
Language: Python 3.10+

Storage: Flat-file CSV (expenses.csv, savings.csv)

Core Modules: csv (Data I/O), os (File Management), datetime (Automated Logging)

Architecture: Procedural with Defensive Programming patterns.

💻 Installation & Quick Start
Clone or Download:

Bash
git clone https://github.com/yourusername/pytrack-toolkit.git
cd pytrack-toolkit
Run the App:

Bash
python app.py
The app will automatically initialize the required .csv files on the first launch.

📖 User Guide
1. Adding an Expense
Choose Option 1. You can enter any category (e.g., Transport, School Fees, Rent). After entering the amount, the app will ask you to confirm. Press 'y' to save or 'n' to re-enter.

2. Managing Savings
Choose Option 3. Here you can log money set aside for specific goals. The app includes a built-in calculator to show your Total Savings Balance instantly.

3. Global Navigation
Made a mistake? Just want to go back? Type 'q' during any input phase to jump back to the Main Menu safely.

🧠 AI-Assisted Development Reflection
This project utilized an AI-Assisted Iterative Workflow to achieve production-level stability:

Logic Optimization: Implemented conditional break statements for a non-linear UI flow.

Bug Resolution: Diagnosed and fixed a common IndexError caused by trailing newlines in CSV files using length-validation logic.

Architectural Review: Validated the choice of a "Standard Library" approach to maximize portability for end-users.