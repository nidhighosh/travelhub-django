# 🌍 TravelHub - A Django Travel Website

**TravelHub** is a simple, attractive travel-themed website built using the Django framework.  
It showcases various travel destinations with beautiful imagery and a clean Bootstrap-based layout.

---

## ✨ Features

- 📸 Hero section with background image  
- 🧭 Responsive Navigation Bar (Home, Explore, About, Contact)  
- 🏞️ "Explore" page with 3 featured travel experiences  
- 🎨 Stylish design using Bootstrap 5  
- ⚙️ Clean file structure using Django's best practices  
- 📁 Static images and templates organized properly  

---

## 🛠️ Technologies Used

- Python 3  
- Django 4.x  
- HTML5, CSS3  
- Bootstrap 5  
- VS Code  
- Git & GitHub  

---

## 📁 Project Structure

```
travel_hub/
├── travel_hub/            # Main project settings folder
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── travelapp/             # Main Django app
│   ├── migrations/
│   ├── static/
│   │   └── images/
│   │       ├── mountain.png
│   │       ├── cherryblossom.jpg
│   │       └── city.jpg
│   ├── templates/
│   │   ├── base.html
│   │   ├── home.html
│   │   ├── explore.html
│   │   ├── about.html
│   │   └── contact.html
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
│
├── venv/                  # Virtual environment (excluded in .gitignore)
├── db.sqlite3             # Database
├── manage.py              # Django command-line utility
└── README.md
```

---

## 🚀 How to Run This Project Locally

1. **Clone the repo**  
   ```
   git clone https://github.com/your-username/django-travel-site.git
   cd django-travel-site
   ```

2. **Create a virtual environment**  
   ```
   python -m venv venv
   ```

3. **Activate it**  
   ```
   .\venv\Scripts\activate     # For Windows  
   source venv/bin/activate   # For Mac/Linux
   ```

4. **Install Django**  
   ```
   pip install django
   ```

5. **Run the server**  
   ```
   python manage.py runserver
   ```

6. **Visit in browser**  
   ```
   http://127.0.0.1:8000/
   ```

---

## ✅ Certificate Submission Checklist

- [x] Project includes templates, static files, views, and urls  
- [x] Project is uploaded on GitHub  
- [x] `.gitignore` properly set up to ignore `venv/` and `db.sqlite3`  
- [x] Screenshots taken from Chrome browser  

---

## 🙋‍♀️ Built By

**Nidhi Ghosh**  
2nd-year ECS student @ Mumbai University  
Passionate about tech, web design, and learning new frameworks 💻🌸
