# 📚 Notes Sharing System

A web-based **Notes Sharing System** developed using **Python and Django** that enables users to upload, manage, search, and download study notes through a secure and user-friendly interface.

---

## 🚀 Features

* User Registration & Login
* Secure Authentication
* Upload Study Notes
* Download Notes
* Search Notes
* Category-wise Notes Management
* Contact Form
* Admin Dashboard
* Responsive User Interface

---

## 🛠️ Technologies Used

* Python
* Django 3.2.8
* SQLite
* HTML5
* CSS3
* Bootstrap
* JavaScript

---

## 📁 Project Structure

```
Notes-Sharing-System/
│── manage.py
│── db.sqlite3
│── requirements.txt
│── README.md
│
├── NotesSharingProject/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── notes/
│   ├── migrations/
│   ├── templates/
│   ├── static/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   └── urls.py
```

---

## 💻 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/notes-sharing-system.git
```

### 2. Go to the Project Folder

```bash
cd notes-sharing-system
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply Migrations

```bash
python manage.py migrate
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

### 8. Open the Application

```
http://127.0.0.1:8000/
```

---

## 👤 Admin Access

Create an administrator account:

```bash
python manage.py createsuperuser
```

Then open:

```
http://127.0.0.1:8000/admin
```

---

## 🎯 Future Enhancements

* Email Verification
* Password Reset
* PDF Preview
* Note Rating & Reviews
* Notifications
* Cloud Storage Integration
* REST API Support

---

## 👨‍💻 Author

**Tanmay Pujari**
Master of Computer Applications (MCA)

---

## 📄 License

This project is developed for educational purposes.
