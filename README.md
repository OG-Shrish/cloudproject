# Medical Supply Management System

A Flask-based web application for managing medical stores, medicines, products, customer orders, and inventory records through a centralized database-driven system.

The system provides a simple interface for maintaining medical supply information, recording medicine and product orders, managing inventory records, searching for available items, and interacting with the underlying relational database through SQLAlchemy ORM.

---

## 📌 Overview

Medical supply management involves maintaining accurate information about medicines, products, medical stores, customer orders, and available inventory.

This project provides a web-based solution for organizing these operations in one application.

The backend is built using **Python and Flask**, while **Flask-SQLAlchemy** is used as the ORM layer for database operations. The application is designed to work with relational databases and can use a local SQLite database during development or a configured database such as MySQL through the `DATABASE_URL` environment variable.

The application follows a simple architecture:

```text
User
  |
  v
Web Interface
  |
  v
Flask Application
  |
  v
SQLAlchemy ORM
  |
  v
Relational Database
```

---

# 🚀 Features

## 1. Medical Store Management

The application allows users to maintain information related to medical stores.

Features include:

* Add medical store information
* Store owner details
* Store contact information
* Store address information
* View stored medical store records

---

## 2. Medicine Management

The medicine management module allows the application to maintain medicine-related records.

Features include:

* Add medicine records
* Store customer information
* Record medicine orders
* Maintain medicine details
* View stored medicine/order records
* Delete existing records

---

## 3. Product Management

The system also supports management of medical products.

Features include:

* Add products
* Store product information
* View available products
* Search products
* Maintain product records

---

## 4. Inventory Management

The application maintains inventory information through database-backed records.

Inventory-related operations include:

* Store inventory information
* Maintain available quantities
* Record medicine/product information
* View inventory records
* Organize inventory data using relational database tables

---

## 5. Search and Availability

The application provides search functionality for medicines and products.

A user can search for an item and the system checks the database to determine whether the requested medicine or product is available.

Example workflow:

```text
User enters item name
        |
        v
Flask receives request
        |
        v
Database query
        |
        v
Item found?
    /       \
  Yes        No
   |          |
   v          v
Available   Not Found
```

---

## 6. Health Check Endpoint

The application provides a lightweight health-check endpoint that can be used to verify whether the Flask application is running.

```http
GET /health
```

Successful response:

```json
{
    "status": "ok"
}
```

This endpoint can also be useful when deploying the application to a cloud environment or when configuring application monitoring.

---

# 🛠️ Technology Stack

## Backend

* **Python**
* **Flask**
* **Flask-SQLAlchemy**
* **SQLAlchemy ORM**

## Database

* **MySQL**
* **SQLite** for local/default development
* **PyMySQL** for MySQL connectivity

## Frontend

* HTML
* CSS
* JavaScript
* Jinja2 Templates

## Development Tools

* Git
* GitHub
* Python Virtual Environment
* Flask Development Server

---

# 🏗️ Application Architecture

The application follows a lightweight Flask-based architecture.

```text
                    ┌─────────────────────┐
                    │       User          │
                    └──────────┬──────────┘
                               │
                               v
                    ┌─────────────────────┐
                    │  HTML/CSS/Jinja2    │
                    │     Templates       │
                    └──────────┬──────────┘
                               │
                               v
                    ┌─────────────────────┐
                    │   Flask Backend     │
                    │      main.py        │
                    └──────────┬──────────┘
                               │
                               v
                    ┌─────────────────────┐
                    │ Flask-SQLAlchemy    │
                    │   SQLAlchemy ORM    │
                    └──────────┬──────────┘
                               │
                               v
                    ┌─────────────────────┐
                    │ Relational Database │
                    │   MySQL / SQLite    │
                    └─────────────────────┘
```

---

# 📂 Project Structure

```text
cloudproject/
│
├── project/
│   │
│   ├── main.py
│   │
│   ├── medical.sql
│   │
│   ├── requirements.txt
│   │
│   ├── static/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   │
│   └── templates/
│       ├── index.html
│       ├── insert.html
│       ├── medicine.html
│       ├── post.html
│       ├── search.html
│       ├── items.html
│       └── ...
│
├── .gitignore
│
└── README.md
```

> The exact contents of the `static/` and `templates/` directories may evolve as the application is developed.

---

# 🗄️ Database Design

The application uses SQLAlchemy models to represent database entities.

The current backend defines models for areas such as:

* Medicines
* Medical stores/posts
* Additional products

The database schema and SQL setup are provided through:

```text
project/medical.sql
```

The database layer is accessed through:

```python
Flask-SQLAlchemy
```

This provides an ORM-based approach rather than requiring every database operation to be written as raw SQL inside the Flask routes.

---

# 🔌 Database Configuration

The application reads its database configuration using the environment variable:

```text
DATABASE_URL
```

If `DATABASE_URL` is not provided, the application currently falls back to a local SQLite database:

```text
sqlite:///medical.db
```

For MySQL, the application can be configured using a MySQL SQLAlchemy connection string.

Example:

```text
mysql+pymysql://username:password@localhost/database_name
```

For example:

```text
mysql+pymysql://root:password@localhost/medical_supply
```

### Important

Database credentials should **never be committed to GitHub**.

Use environment variables or an appropriate secret-management mechanism when running the application in a production environment.

---

# 🔐 Configuration and Security

The application supports environment-based configuration for important values.

For example:

```text
SECRET_KEY
DATABASE_URL
```

The Flask application reads these values using environment variables.

Example:

```python
app.secret_key = os.getenv(
    "SECRET_KEY",
    "development-secret-key"
)
```

For local development, a development fallback is available.

For production deployment, a strong secret should be supplied through an environment variable rather than relying on the development fallback.

Similarly, database credentials should be supplied through environment configuration rather than hardcoded into source files.

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/OG-Shrish/cloudproject.git
```

Move into the project directory:

```bash
cd cloudproject/project
```

---

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

---

## 3. Install Dependencies

Install the dependencies listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

Current dependencies include:

```text
Flask==3.1.1
Flask-SQLAlchemy==3.1.1
PyMySQL==1.1.1
```

---

# 🗃️ Database Setup

The repository contains the SQL database file:

```text
project/medical.sql
```

If using MySQL, create the required database and import the SQL schema/data.

Example:

```bash
mysql -u root -p < medical.sql
```

Alternatively, the SQL file can be imported using:

* MySQL Workbench
* phpMyAdmin
* MySQL command-line client

After configuring the database, set:

```text
DATABASE_URL
```

to the appropriate SQLAlchemy connection string.

Example:

```text
mysql+pymysql://root:password@localhost/medical_supply
```

---

# ▶️ Running the Application

From the `project` directory:

```bash
python main.py
```

The Flask development server will normally start at:

```text
http://127.0.0.1:5000/
```

Open the address in a web browser.

---

# 🔄 Application Workflow

The overall application workflow can be summarized as:

```text
                Start Application
                       |
                       v
                Flask Web Server
                       |
                       v
                 Main Interface
                       |
          ┌────────────┼────────────┐
          |            |            |
          v            v            v
      Medicines     Products     Medical Stores
          |            |            |
          └────────────┼────────────┘
                       |
                       v
                 Order / Inventory
                       |
                       v
                  Search Items
                       |
                       v
                Database Queries
                       |
                       v
                 Display Results
```

---

# 🧩 Main Application Components

## `main.py`

`main.py` contains the main Flask application.

Responsibilities include:

* Flask application initialization
* Database configuration
* SQLAlchemy initialization
* Database models
* Application routes
* Medicine management
* Medical store management
* Product management
* Search functionality
* Inventory-related operations
* Health-check endpoint
* Rendering HTML templates

---

## `medical.sql`

Contains the SQL database schema and sample database information used for setting up the relational database.

---

## `requirements.txt`

Defines the Python dependencies required by the application.

Current dependencies:

```text
Flask==3.1.1
Flask-SQLAlchemy==3.1.1
PyMySQL==1.1.1
```

---

## `templates/`

Contains the Jinja2 HTML templates used to render the application's web interface.

The templates are responsible for presenting:

* Forms
* Medicine information
* Product information
* Medical store information
* Search results
* Inventory/order information

---

## `static/`

Contains static frontend resources such as:

* CSS
* JavaScript
* Images
* Other frontend assets

---

# 🌐 Application Routes

The Flask backend currently provides routes for major application operations.

Examples include:

| Route              | Method    | Purpose                       |
| ------------------ | --------- | ----------------------------- |
| `/`                | GET       | Main application page         |
| `/insert`          | GET, POST | Add medical store information |
| `/medicines`       | GET, POST | Medicine/order management     |
| `/list`            | GET       | Display stored records        |
| `/delemp/<int:id>` | GET       | Delete a medicine record      |
| `/search`          | GET, POST | Search medicines/products     |
| `/addmp`           | POST      | Add medicine                  |
| `/addpd`           | POST      | Add product                   |
| `/items`           | GET       | Display medicines             |
| `/items2`          | GET       | Display products              |
| `/health`          | GET       | Application health check      |

---

# 🧪 Development

For development, the application can be run using Flask's built-in development server.

The application currently runs with:

```python
app.run(debug=True)
```

Debug mode should be disabled before deploying the application to a production environment.

---

# ☁️ Deployment Considerations

The application is structured so that database configuration can be provided through environment variables.

For production deployment, the following areas should be configured appropriately:

* Production WSGI server
* Environment variables
* Database credentials
* `SECRET_KEY`
* Production database
* Debug mode disabled
* HTTPS
* Application logging
* Health monitoring

The `/health` endpoint can be used as a basic application health check when deploying behind a cloud platform or load balancer.

---

# 🔮 Future Improvements

Potential future improvements include:

### Authentication & Authorization

* User registration
* Login/logout
* Role-based access control
* Admin dashboard
* Store-manager accounts

### Inventory

* Medicine expiry-date tracking
* Low-stock alerts
* Batch management
* Stock movement history
* Automated reorder recommendations

### Analytics

* Inventory dashboard
* Sales analytics
* Stock trends
* Product availability statistics
* Monthly reports

### Backend

* REST API
* Better request validation
* Centralized error handling
* Database migrations
* Automated testing
* Production logging

### Deployment

* Production WSGI configuration
* Docker support
* Cloud deployment
* Managed MySQL database
* CI/CD pipeline
* Application monitoring

---

# 🎯 Project Objectives

The main objectives of the project are:

1. Digitize medical supply management.
2. Reduce dependency on manual inventory records.
3. Centralize medicine and product information.
4. Provide database-backed order management.
5. Improve medicine and product search.
6. Provide a structured relational database architecture.
7. Build a foundation that can be extended with authentication, analytics, automation, and cloud deployment.

---

# 📚 Learning Outcomes

This project demonstrates practical implementation of:

* Flask web development
* Python backend development
* SQLAlchemy ORM
* Relational database management
* MySQL connectivity
* CRUD operations
* HTML/Jinja2 templating
* HTTP routing
* Form handling
* Environment-based configuration
* Git and GitHub collaboration
* Basic production deployment considerations

---

# 🤝 Collaboration

This project is maintained collaboratively using Git and GitHub.

The repository uses feature branches for development.

Example:

```bash
git checkout -b feature-name
```

After making changes:

```bash
git add .
git commit -m "Describe your changes"
git push origin feature-name
```

Changes can then be submitted through a Pull Request for review and merging.

---

# 📌 Project Status

**Status:** Active Development

The current version focuses on core medical supply, medicine, product, order, inventory, search, and database management functionality.

Future versions can extend the system with authentication, analytics, automated inventory alerts, testing, and production cloud deployment.

---

# 👨‍💻 Author

**Shrish Ahankari**

GitHub: [@OG-Shrish](https://github.com/OG-Shrish)

---

# 📄 License

This project is licensed under the MIT License.
