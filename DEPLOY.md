# Deployment Guide (Render)

This guide explains how to deploy the Task Manager app to Render.com for free.

## Prerequisites
- A GitHub account.
- A Render.com account (you can sign up with GitHub).
- This project pushed to a GitHub repository.

## Steps

1.  **Push to GitHub**
    - Create a new repository on GitHub.
    - Push your code to the repository:
      ```bash
      git init
      git add .
      git commit -m "Initial commit"
      git branch -M main
      git remote add origin <your-repo-url>
      git push -u origin main
      ```

2.  **Create a New Web Service on Render**
    - Go to your Render Dashboard.
    - Click **New +** and select **Web Service**.
    - Connect your GitHub account and select the repository you just created.

3.  **Configure the Service**
    - **Name**: Choose a name (e.g., `django-task-manager`).
    - **Region**: Choose the one closest to you.
    - **Branch**: `main`
    - **Runtime**: `Python 3`
    - **Build Command**: `./build.sh`
    - **Start Command**: `gunicorn taskmanager_project.wsgi:application`
    - **Plan**: Free

4.  **Environment Variables**
    - Scroll down to "Environment Variables" and add the following:
        - `PYTHON_VERSION`: `3.11.5` (or your python version)
        - `SECRET_KEY`: Generate a strong random string (you can use an online generator).
        - `DEBUG`: `False`
        - `ALLOWED_HOSTS`: `*` (or your render URL, e.g., `django-task-manager.onrender.com`)

5.  **Database Setup (PostgreSQL)**
    - Render provides a free PostgreSQL database (valid for 90 days, then you need to upgrade or recreate).
    - Go to Render Dashboard -> **New +** -> **PostgreSQL**.
    - **Name**: `taskmanager-db`
    - **Plan**: Free
    - Create the database.
    - Once created, copy the **Internal Database URL**.
    - Go back to your Web Service -> **Environment Variables**.
    - Add a new variable:
        - `DATABASE_URL`: Paste the Internal Database URL here.

6.  **Deploy**
    - Click **Create Web Service**.
    - Render will start building your app. Watch the logs.
    - Once the build finishes, it will say "Live".
    - Click the URL at the top to visit your live app!

## Troubleshooting
- If the build fails, check the logs.
- If static files (CSS) are missing, ensure `whitenoise` is installed and configured (it is already done in this project).
- If you see a database error, ensure `DATABASE_URL` is correct.
