# RU To-Do App Mini Project

A simple Django To-Do application for creating, viewing, editing, completing, and deleting tasks.

## Screenshot

![RU To-Do App Screenshot](screenshots/todo-app.jpg)

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install django
python3 manage.py migrate
python3 manage.py runserver
```

Open http://127.0.0.1:8000/tasks/ (or http://127.0.0.1:8000/) in your browser.
