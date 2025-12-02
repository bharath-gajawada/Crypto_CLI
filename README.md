# Crypto CLI

A Command Line Interface (CLI) tool to manage cryptocurrency users, wallets, mining machines, and transactions. This project allows performing CRUD operations on a MySQL database designed for a crypto ecosystem.

## Features

- **User Management**: Create and manage crypto users.
- **Wallet Management**: Create and manage wallets with security features.
- **Mining Machines**: Track mining machines, their models, and energy consumption.
- **Transactions**: Record and view transactions between wallets.
- **Analysis**: View most used cryptocurrencies and exchange rates.
- **Projections**: Filter mining machines by energy consumption and coins by price.

## Prerequisites

- Python 3.x
- MySQL Server

## Installation

1.  **Clone the repository**
    ```bash
    git clone <repository-url>
    cd Crypto
    ```

2.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Database Setup**
    - Ensure your MySQL server is running.
    - Import the database schema and data:
      ```bash
      mysql -u root -p < database/dump.sql
      ```
      This will create a database named `crypto`.

4.  **Configuration**
    - Open `src/main.py`.
    - Update the database connection settings with your MySQL credentials:
      ```python
      username = "root"
      password = "your_password" # Update this
      ```

## Usage

Run the application:

```bash
python src/main.py
```

Follow the on-screen menu to navigate through different options:
1.  **INSERT**: Add new users, wallets, or mining machines.
2.  **DELETE**: Remove users or wallets.
3.  **UPDATE**: Update coin prices or usernames.
4.  **RETRIEVE**: View mining details, transactions, and perform projections.
5.  **Analysis**: Analyze crypto usage and exchange rates.
6.  **LOGOUT**: Exit the application.

## Project Structure

- `src/`: Contains the source code (`main.py`).
- `database/`: Contains the SQL dump file (`dump.sql`).
- `docs/`: Documentation files.
- `requirements.txt`: Python dependencies.

