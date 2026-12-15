# Expense Management System

A Python-based Expense Management System built using **Streamlit, FastAPI, and MySQL**. The application provides a user interface for managing and tracking expenses, with a REST API connecting the frontend to the MySQL database.

## 📌 Project Overview

The Expense Management System is designed to simplify expense tracking and management. It uses Streamlit for the frontend, FastAPI for backend API development, and MySQL for storing expense records.

The application follows a frontend-backend architecture, where the Streamlit interface communicates with the FastAPI backend through HTTP requests.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Frontend and user interface |
| FastAPI | Backend REST API |
| MySQL | Database management |
| Requests | HTTP communication between frontend and backend |
| Pandas | Data handling and manipulation |
| Uvicorn | ASGI server for running FastAPI |

## 📂 Project Structure

```text
Project_Expense_Tracking/
│
├── frontend/
│   └── app.py                 # Streamlit frontend application
│
├── db_helper.py               # Database connection and query operations
│
├── server.py                  # FastAPI backend
│
├── requirements.txt           # Project dependencies
│
└── README.md                  # Project documentation
```

*Note: Adjust the backend filename and include any additional files or folders present in your actual project.*

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate to the project directory:

```bash
cd Project_Expense_Tracking
```

### 2. Set Up the Python Environment

You can use Anaconda or a standard Python installation.

Activate your Anaconda base environment:

```bash
conda activate base
```

Alternatively, create and activate a virtual environment:

```bash
python -m venv .venv
```

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

Install the required Python packages:

```bash
pip install fastapi "uvicorn[standard]" streamlit requests pandas mysql-connector-python
```

Alternatively, if a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

### 4. Configure MySQL Database

Make sure MySQL Server is installed and running on your system.

Create the project database using MySQL:

```sql
CREATE DATABASE expense_tracker;
```

Update the database connection configuration in `db_helper.py` with your MySQL credentials:

```python
host = "localhost"
user = "your_username"
password = "your_password"
database = "expense_tracker"
```

**Important:** Use the actual database name, table structure, and connection settings defined in your project. Do not expose database credentials in a public repository.

## ▶️ Running the Application

The application requires two separate terminals because the frontend and backend run independently.

### Step 1: Start the FastAPI Backend

Open the first terminal and navigate to the project directory.

Run the backend using Uvicorn:

```bash
uvicorn server:app --reload
```

Replace `server` with your actual backend Python filename (without `.py`) if it is different. This command assumes your FastAPI instance is named `app`.

The backend will be available at:

```text
http://localhost:8000
```

### Step 2: Access FastAPI API Documentation

FastAPI automatically generates interactive API documentation.

Open the following URL in your browser:

```text
http://localhost:8000/docs
```

You can use Swagger UI to explore and test the available API endpoints.

### Step 3: Start the Streamlit Frontend

Open a second terminal, navigate to the project root directory, and run:

```bash
streamlit run .\frontend\app.py
```

The Streamlit application will open in your browser, usually at:

```text
http://localhost:8501
```

Keep both terminals running while using the application.

## 🔗 Frontend–Backend Communication

The Streamlit frontend communicates with the FastAPI backend using HTTP requests through the Requests library.

The frontend uses the backend API URL:

```python
API_URL = "http://localhost:8000"
```

An expense retrieval endpoint referenced in the frontend is:

```text
GET /expenses/{expense_date}
```

Example:

```text
http://localhost:8000/expenses/2024-08-15
```

The backend processes the request and interacts with the MySQL database to retrieve the corresponding expense records.

## 📚 Key Components

**1. Streamlit Frontend**

- Provides the user interface.
- Sends HTTP requests to the backend.
- Displays expense-related information.

**2. FastAPI Backend**

- Exposes REST API endpoints.
- Handles frontend requests.
- Connects application operations with the database layer.

**3. Database Helper**

- Manages MySQL database connectivity.
- Executes SQL queries.
- Fetches expense records from the database.

**4. MySQL Database**

- Stores expense-related records.
- Provides persistent data storage.

## 🧪 Testing

The project uses Python testing tools such as `pytest` during development.

Install pytest if required:

```bash
pip install pytest
```

Run the test suite from the project root:

```bash
pytest -v
```

## 🔮 Future Enhancements

- Expense categorization and filtering.
- Monthly and yearly expense summaries.
- Interactive expense analytics and visualizations.
- Budget tracking and spending alerts.
- Export expense reports.

## 👨‍💻 Author

**Nitesh Patil**

Bachelor's Degree in Computer Science and Engineering (Data Science)

GitHub: [Your GitHub Profile](https://github.com/)

---

⭐ If you find this project useful, feel free to star the repository!