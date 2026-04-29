# Expense Tracker - Ubuntu Touch App

A modern, dark-themed expense tracker application built for Ubuntu Touch using QML (frontend) and Python Flask (backend).

## Features

- User Authentication (Login / Register)
- Add expenses with title, amount, category, date, and notes
- Categorized expense tracking
- View monthly total and category-wise breakdowns
- Delete expenses
- Smooth UI transitions and dark mode design

## Project Structure

- `qml/`: Contains all UI pages and components
- `backend/`: Contains the Flask server and SQLite database logic
- `run.py`: Local desktop runner for Windows / Linux
- `clickable.yaml`: Ubuntu Touch build configuration

## Running Locally (Desktop)

This project includes a runner script to easily test the application on your desktop without an Ubuntu Touch emulator.

1. Install Python dependencies:
   ```bash
   pip install -r backend/requirements.txt
   ```
2. Run the application:
   ```bash
   python run.py
   ```
   *(This script will start the Flask server in the background and launch the QML UI using PySide6.)*

## Building for Ubuntu Touch

Use Clickable to build the application for an Ubuntu Touch device.
```bash
clickable
```
## Project Structure

```text
ExpenseTracker/
│
├── backend/
│   ├── app.py
│   ├── database.py
│   ├── expense_tracker.db
│   └── requirements.txt
│
├── qml/
│   ├── Main.qml
│   ├── LoginPage.qml
│   ├── DashboardPage.qml
│   ├── AddExpensePage.qml
│   ├── HistoryPage.qml
│   ├── ReportsPage.qml
│   └── components/
│
├── clickable.yaml
├── manifest.json
├── ExpenseTracker.desktop
├── ExpenseTracker.apparmor
├── README.md
└── run.py

*Note: For a fully integrated Ubuntu Touch package, the Flask backend should be bundled or started via the app's startup scripts.*
