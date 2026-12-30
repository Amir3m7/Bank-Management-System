# Bank Database Management System

A web-based banking simulation developed as a Database Systems course project in Fall 2023. The application integrates a PostgreSQL relational database with a Flask backend and an interactive web interface using Brython.

## Features

- User authentication and session management
- Bank account management and balance inquiries
- Fund transfers between bank accounts
- Transaction history and date-based filtering
- Bank account blocking and unblocking
- Loan eligibility calculation based on account balance history
- Loan management and installment payments
- Loan repayment history tracking

## Technologies Used

- **Backend:** Python, Flask
- **Database:** PostgreSQL
- **Database Programming:** SQL, PL/pgSQL
- **Database Connectivity:** Psycopg2
- **Frontend:** HTML, CSS, Brython
- **Client-Server Communication:** AJAX

## Database Design

The relational database consists of five main tables:

| Table | Description |
|---|---|
| `users` | User information and authentication data |
| `accounts` | Bank accounts, balances, and account status |
| `transactions` | Financial transactions and balance history |
| `loans` | Loan information and associated accounts |
| `payments_of_loan` | Loan installments and payment status |

Primary keys, foreign keys, and database constraints are used to establish relationships and maintain data integrity.

Banking operations are implemented using PL/pgSQL functions, including transaction processing, account management, loan eligibility calculation, and installment payments.

## System Architecture

```mermaid
flowchart TD
    A[Frontend - HTML, CSS, Brython] 
    -->|AJAX Requests| B[Flask Backend]
    B -->|Psycopg2| C[PostgreSQL Database]
    C --> D[PL/pgSQL Functions]
```

## Project Structure

```text
bank-database-project/
├── app.py           # Flask backend and application routes
├── bank.sql         # Database schema and PL/pgSQL functions
├── templates/       # HTML templates
├── static/
│   ├── css/         # Stylesheets
│   ├── script/      # Brython client-side scripts
│   └── images/      # UI image assets
└── README.md
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Amir3m7/bank-database-project.git
   cd bank-database-project
   ```

2. Install the required Python packages:

   ```bash
   pip install flask psycopg2-binary
   ```

3. Create a PostgreSQL database named `db_project` and initialize it using the schema, sample data, and function definitions in `bank.sql`. Skip standalone demonstration queries during initialization.

4. Configure the database connection in `app.py` using your local PostgreSQL credentials.

5. Run the application:

   ```bash
   python app.py
   ```

6. Open `http://127.0.0.1:5000` in your browser.

## Project Objectives

- Relational database design and implementation
- SQL and PL/pgSQL programming
- Integration of databases with web applications
- Implementation of banking workflows and transaction processing
- Full-stack web application development

## Academic Context

Developed as part of the Database Systems course in Fall 2023.

This project is an educational banking simulation and is not intended for production use.
