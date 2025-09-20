 # 📝 FastAPI To-Do API

   A simple **To-Do List API** built with **FastAPI**, **SQLite**, and **SQLAlchemy**.  
   Allows users to **create, read, update, and delete tasks** easily via API endpoints or interactive Swagger UI.

   ## 📖 Description

   This project is a **CRUD-based To-Do API**.  
   It uses **FastAPI** for API routes, **SQLAlchemy** for database operations, and **Pydantic** for request validation and response serialization.  
   The project is modular and follows best practices, making it **maintainable and extendable**.

   ## ⚡ Features

   - Create a new task  
   - Get all tasks  
   - Get a single task  
   - Update task details or completion status  
   - Delete tasks  
   - Interactive Swagger UI for testing endpoints  

   ## 📂 Project Structure

   fastapi\_todo\_api/
   │
   ├─ app/
   │   ├─ main.py        # FastAPI app entry point (routes)
   │   ├─ models.py      # SQLAlchemy models (Task table)
   │   ├─ schemas.py     # Pydantic schemas (validation & serialization)
   │   ├─ crud.py        # CRUD operations for tasks
   │   └─ database.py    # Database connection setup
   ├─ README.md          # Project documentation
   └─ .gitignore         # Files/folders ignored by Git

   ## 🚀 API Endpoints

   | Endpoint           | Method | Description                     |
   |--------------------|--------|---------------------------------|
   | `/tasks/`          | POST   | Create a new task               |
   | `/tasks/`          | GET    | Get all tasks                   |
   | `/tasks/{task_id}` | GET    | Get a single task by ID         |
   | `/tasks/{task_id}` | PUT    | Update a task by ID             |
   | `/tasks/{task_id}` | DELETE | Delete a task by ID             |

   > All endpoints return JSON responses by default.

   ## 🛠 Installation

   1. Clone the repository:

   git clone https://github.com/saba-imtiaz/fastaapi_todo_api.git
   cd fastaapi_todo_api
  
   2. Create and activate a virtual environment:

   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate

   4. Run the FastAPI app:

   uvicorn app.main:app --reload
   
   ## 👨‍💻 Author

   **Saba Imtiaz** – [GitHub Profile](https://github.com/saba-imtiaz)


