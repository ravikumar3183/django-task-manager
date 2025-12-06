# Django Task Manager

A simple task management web application built with Django.

## Features
- User registration, login, and logout
- Create, read, update, and delete (CRUD) tasks
- Mark tasks as complete/incomplete
- Dashboard view for logged-in users
- Responsive design

## Setup Instructions

### Prerequisites
- Python 3.x installed

### Installation

1.  Clone the repository or navigate to the project folder:
    ```bash
    cd taskmanager_project
    ```

2.  Create a virtual environment (optional but recommended):
    ```bash
    python -m venv venv
    ```

3.  Activate the virtual environment:
    - Windows: `venv\Scripts\activate`
    - Mac/Linux: `source venv/bin/activate`

4.  Install dependencies:
    ```bash
    pip install django
    ```

5.  Run migrations:
    ```bash
    python manage.py migrate
    ```

6.  Create a superuser (optional, for admin access):
    ```bash
    python manage.py createsuperuser
    ```

### Running the Application

1.  Start the development server:
    ```bash
    python manage.py runserver
    ```

2.  Open your browser and navigate to:
    - Home/Dashboard: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
    - Login: [http://127.0.0.1:8000/login/](http://127.0.0.1:8000/login/)
    - Signup: [http://127.0.0.1:8000/signup/](http://127.0.0.1:8000/signup/)

## Project Structure
- `taskmanager_project/`: Main project configuration
- `tasks/`: Task management app
    - `models.py`: Database models
    - `views.py`: Application logic
    - `forms.py`: Form definitions
    - `templates/`: HTML templates
    - `static/`: CSS files
