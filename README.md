# Chat-App 💬

A real-time chat application built with **Django**.  
It provides seamless communication with a simple and interactive interface.  

---

## 🚀 Features
- Real-time messaging  
- User-friendly interface  
- Django backend + SQLite database  
- Templates & static files for UI  
- Ngrok support for tunneling  

---

## ⚙️ Setup

```bash
# Clone the repo
git clone https://github.com/Oludeadeola/Chat-app.git
cd Chat-app

# Create virtual environment
python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate # Mac/Linux

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Start server
python manage.py runserver
