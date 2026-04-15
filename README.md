📚 STUDYFLOW
Intelligent Student Academic Planner & Study Assistant

🚀 A smart web application designed to streamline academic productivity, improve focus, and manage student life efficiently.

📌 Overview

StudyFlow is an intelligent academic planner built using Django that helps students manage courses, assignments, deadlines, and study sessions in one place.

It solves the problem of platform fragmentation by providing a single dashboard for all academic activities.

🎯 Features
📅 Centralized Dashboard
Manage courses, assignments, and deadlines in one place
🔔 Smart Notification Engine
Automated reminders via email (SMTP) and in-app alerts
⏱️ Pomodoro Study Timer
Boost focus using structured study sessions
😊 Mood & Focus Tracking
Track productivity patterns and mental well-being
📝 Self-Assessment Module
Practice quizzes for continuous learning
📊 Progress Monitoring
Analyze performance and study habits
🛠️ Tech Stack
Layer	Technology
Backend	Django (Python)
Frontend	HTML5, CSS3, JavaScript
Database	SQLite (Development) / MySQL (Production)
Scheduler	Django-APScheduler
Notifications	SMTP (Email Service)
🏗️ System Architecture
Frontend (UI) → Django Views → Models → Database
Scheduler handles notifications
SMTP handles email alerts
⚙️ Installation & Setup
1️⃣ Clone Repository
git clone https://github.com/Devnarayandangi1206/studyflow.git
cd studyflow
2️⃣ Create Virtual Environment
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
3️⃣ Install Dependencies
pip install -r requirements.txt
4️⃣ Run Migrations
python manage.py migrate
5️⃣ Start Server
python manage.py runserver

👉 Open in browser:

http://127.0.0.1:8000/
💻 Project Structure
studyflow/
│── core/              # Main app logic
│── users/             # Authentication module
│── planner/           # Task & assignment management
│── notifications/     # Alert system
│── templates/         # HTML files
│── static/            # CSS, JS
│── db.sqlite3
│── manage.py
📋 Requirements
Software
Python 3.8+
Django 4.2+
Git
Hardware
Minimum 4GB RAM
Dual-core processor
🌍 Benefits
Reduces planning anxiety
Improves time management
Enhances focus & productivity
Encourages self-learning habits
Supports mental well-being tracking
🔮 Future Scope
🤖 AI-based schedule generation
📱 Mobile app integration
📊 Advanced analytics dashboard
📂 LMS integration (Google Classroom, etc.)
📖 References
Django Documentation
Research Papers on Digital Learning Systems
Academic Planner Studies (2023–2024)
