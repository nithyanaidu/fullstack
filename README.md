# Virtual Wireless Sensor Network Monitoring System

A modern Django-based web application that simulates and monitors a wireless sensor network. This project demonstrates real-time sensor data visualization with a responsive UI built with Bootstrap 5.

## Features

- 🏠 **Home Page** - Attractive hero section with navigation and project information
- 📊 **Live Dashboard** - Real-time sensor data visualization with animated cards
- 📈 **Interactive Charts** - Temperature and humidity graphs using Chart.js
- 🔔 **Sensor Monitoring** - Display of multiple sensor parameters (Temperature, Humidity, Air Quality, Battery Level, Node Status)
- 🎨 **Modern UI** - Blue gradient design with responsive Bootstrap 5 layout
- ⚡ **Real-time Updates** - JavaScript-powered data updates every 3 seconds
- 🔧 **Admin Panel** - Django admin interface for data management

## Project Structure

```
sensor_monitoring_project/
├── venv/                          # Virtual environment
├── sensor_monitoring_project/      # Project configuration
│   ├── __init__.py
│   ├── settings.py               # Django settings
│   ├── urls.py                   # URL routing
│   ├── asgi.py
│   └── wsgi.py
├── monitoring/                    # Django app
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py                  # Admin configuration
│   ├── apps.py
│   ├── models.py                 # Database models
│   ├── tests.py
│   ├── urls.py                   # App URLs
│   └── views.py                  # View logic
├── templates/
│   ├── base.html                 # Base template
│   └── home.html                 # Home page template
├── static/
│   ├── css/
│   │   └── style.css            # Custom styles
│   ├── js/
│   │   └── script.js            # JavaScript functionality
│   └── images/
│       └── placeholder.jpg       # Placeholder images
├── db.sqlite3                     # SQLite database
└── manage.py                      # Django management script
```

## Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step-by-Step Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/nithyanaidu/fullstack.git
cd fullstack
```

#### 2. Create Virtual Environment
```bash
python -m venv venv
```

#### 3. Activate Virtual Environment

**On Windows (Command Prompt):**
```bash
venv\Scripts\activate
```

**On Windows (PowerShell):**
```bash
.\venv\Scripts\Activate.ps1
```

**On macOS/Linux:**
```bash
source venv/bin/activate
```

#### 4. Install Dependencies
```bash
pip install django
pip install djangorestframework
```

#### 5. Navigate to Project Directory
```bash
cd sensor_monitoring_project
```

#### 6. Apply Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

#### 7. Create Superuser (Admin Account)
```bash
python manage.py createsuperuser
```
Follow the prompts to create your admin account.

#### 8. Run Development Server
```bash
python manage.py runserver
```

#### 9. Access the Application
- **Home Page**: http://127.0.0.1:8000/
- **Admin Panel**: http://127.0.0.1:8000/admin/

## How to Run in VS Code on Windows

### Step 1: Open Project in VS Code
```bash
code .
```

### Step 2: Open Integrated Terminal
- Press `Ctrl + ~` or go to Terminal → New Terminal

### Step 3: Activate Virtual Environment
```bash
venv\Scripts\activate
```

### Step 4: Navigate to Project Directory
```bash
cd sensor_monitoring_project
```

### Step 5: Run Server
```bash
python manage.py runserver
```

### Step 6: Open in Browser
- Press `Ctrl + Click` on the server link or manually navigate to `http://127.0.0.1:8000/`

### Optional: Install VS Code Extensions
- **Python** (Microsoft)
- **Django** (batisteo)
- **Thunder Client** (rangav) - for API testing

## Usage

1. **Home Page**: Browse the hero section and learn about the project
2. **Dashboard**: View live sensor data that updates every 3 seconds
3. **Charts**: Check temperature and humidity trends over time
4. **Admin Panel**: Log in with superuser credentials to manage sensor data

## Technology Stack

- **Backend**: Django 4.x
- **Frontend**: HTML5, CSS3, JavaScript (ES6)
- **UI Framework**: Bootstrap 5
- **Charts**: Chart.js
- **Database**: SQLite3
- **Icons**: Bootstrap Icons

## Database Schema

### SensorData Model
```
- id (Primary Key)
- temperature (Float) - Temperature in Celsius
- humidity (Float) - Humidity percentage
- air_quality (String) - Air quality status
- battery (Integer) - Battery level percentage
- timestamp (DateTime) - Data recording time
```

## Features Explanation

### Real-time Updates
JavaScript runs every 3 seconds to fetch and update sensor values, creating a live monitoring experience.

### Responsive Design
The application is fully responsive and works seamlessly on desktop, tablet, and mobile devices.

### Data Visualization
Chart.js provides interactive graphs for temperature and humidity trends.

### Admin Interface
Manage sensor data directly from Django's built-in admin panel.

## Future Enhancements

- Add more sensor types
- Implement real database with PostgreSQL
- Add user authentication
- Create REST APIs
- Add data export functionality
- Implement alerts for critical values
- Add historical data analysis

## License

MIT License - Feel free to use this project for your college major project.

## Support

For issues or questions, please open an issue on the GitHub repository.
