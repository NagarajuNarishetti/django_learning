# Telusko Django Learning Project

A learning Django project with apps like `account`, `calc`, and `travello`, plus templates and static assets.

## Requirements
- Python 3.12+
- pip
- (Recommended) virtual environment

## Setup (Windows PowerShell)
```bash
cd telusko
python -m venv .venv
. .venv/Scripts/Activate.ps1

# If you already have requirements.txt
pip install -r requirements.txt

# Otherwise, install Django and freeze
pip install django
pip freeze > requirements.txt
```

## Initialize database
```bash
python manage.py migrate
python manage.py createsuperuser
```

## Run server
```bash
python manage.py runserver
```
Open `http://127.0.0.1:8000/`.

## Notes
- SQLite DBs and `media/` uploads are ignored by git (see `.gitignore`).
- For production, use `collectstatic` and serve from a proper static host.

## Push this folder to GitHub
This folder can be the repo root. Run from inside `telusko/`:
```bash
cd telusko

# initialize & commit
git init
git add .
git commit -m "Initial commit: Telusko Django project"

git branch -M main
# set your remote
git remote add origin https://github.com/NagarajuNarishetti/django_learning.git

# push
git push -u origin main
```
If the remote already exists or you started git at a higher folder, adjust paths accordingly.

---
Repo: https://github.com/NagarajuNarishetti/django_learning.git
