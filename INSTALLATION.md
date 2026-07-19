# Complete Installation Guide

## Virtual Wireless Sensor Network Monitoring System

### Prerequisites
- Windows 10/11
- Python 3.8+ installed
- VS Code installed
- Git installed (optional but recommended)

---

## Installation Steps

### 1. Create Project Folder
```bash
mkdir sensor_monitoring_project
cd sensor_monitoring_project
```

### 2. Create Virtual Environment
```bash
python -m venv venv
```

### 3. Activate Virtual Environment (Windows)
```bash
# Command Prompt
venv\Scripts\activate

# OR PowerShell
.\venv\Scripts\Activate.ps1
```

### 4. Install Django
```bash
pip install django
```

### 5. Create Django Project
```bash
django-admin startproject sensor_monitoring_project .
```

### 6. Create Django App
```bash
python manage.py startapp monitoring
```

### 7. Install Additional Packages
```bash
pip install djangorestframework
```

### 8. Make Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 9. Create Superuser
```bash
python manage.py createsuperuser
```

### 10. Create Static and Templates Directories
```bash
# Create directories
mkdir -p templates
mkdir -p static/css
mkdir -p static/js
mkdir -p static/images
```

### 11. Run Development Server
```bash
python manage.py runserver
```

### 12. Access Application
- **Home Page**: http://127.0.0.1:8000/
- **Admin**: http://127.0.0.1:8000/admin/

---

## VS Code Setup

### 1. Install Python Extension
- Open VS Code
- Go to Extensions (Ctrl + Shift + X)
- Search for "Python" (by Microsoft)
- Click Install

### 2. Select Python Interpreter
- Press Ctrl + Shift + P
- Type "Python: Select Interpreter"
- Choose the one with "venv" in the path

### 3. Create .vscode/settings.json
```json
{
    "python.defaultInterpreterPath": "./venv/Scripts/python.exe",
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true,
    "python.formatting.provider": "black",
    "editor.formatOnSave": true
}
```

### 4. Open Integrated Terminal
- Press Ctrl + ~
- Terminal should automatically activate venv

---

## Troubleshooting

### Issue: Python not found
**Solution**: Reinstall Python and make sure to check "Add Python to PATH" during installation

### Issue: venv activation fails
**Solution**: Use PowerShell instead of Command Prompt
```bash
.\venv\Scripts\Activate.ps1
```

### Issue: Port 8000 already in use
**Solution**: Use a different port
```bash
python manage.py runserver 8001
```

### Issue: Django command not found
**Solution**: Ensure virtual environment is activated

### Issue: Database errors
**Solution**: Delete db.sqlite3 and run migrations again
```bash
rm db.sqlite3
python manage.py migrate
```

---

## Quick Start Script (Windows)

Create a file named `setup.bat`:

```batch
@echo off
echo Creating Virtual Environment...
python -m venv venv

echo Activating Virtual Environment...
call venv\Scripts\activate.bat

echo Installing Django...
pip install django

echo Installing Dependencies...
pip install djangorestframework

echo Running Migrations...
python manage.py migrate

echo Setup Complete!
echo Run: python manage.py runserver
pause
```

Then simply run: `setup.bat`
