# Blog MVT Project

## About the Project
Blog MVT is a web-based blogging application developed using Python and Django. It allows users to explore blog posts, read detailed articles, and learn more about the blog through a simple and user-friendly interface.

## Technologies Used
- Python
- Django
- HTML5
- CSS3
- Bootstrap
- SQLite

## Features
- Home Page
- Blog Post Listing
- View Blog Details
- About Page
- Contact Page
- Django MVT Architecture
- User-Friendly Interface
- Responsive Design

## Project Structure

```text
Blog-MVT-Project/
│
├── blog/
│   ├── migrations/
│   ├── templates/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   └── urls.py
│
├── myapp/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── db.sqlite3
├── manage.py
└── requirements.txt
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to Project Folder

```bash
cd Blog-MVT-Project
```

### 3. Create Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate Virtual Environment

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply Migrations

```bash
python manage.py migrate
```

### 7. Run Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

http://127.0.0.1:8000/

## Django MVT Architecture

- **Model:** Manages database and blog data.
- **View:** Handles application logic and requests.
- **Template:** Displays web pages to users.

## Future Enhancements
- User Registration and Login
- Create and Edit Blog Posts
- Comment System
- Search Functionality
- Image Upload
- Admin Dashboard

## Author

**Radhiga Sivakumar**

B.Tech – Information Technology

## License

This project is developed for educational purposes.
