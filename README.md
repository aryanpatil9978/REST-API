# Blog REST API

A RESTful Blog API built using **Django** and **Django REST Framework** that enables authenticated users to create, manage, and search blog posts. The project demonstrates REST API development, authentication, authorization, filtering, pagination, and database management following modern backend development practices.

---

## Features

* Create, Read, Update, and Delete (CRUD) blog posts
* User authentication for protected API endpoints
* Object-level authorization (only the author can edit or delete their posts)
* Automatic author assignment for newly created posts
* Search posts by title and content
* Filter posts by creation date
* Paginated API responses
* Browsable REST API provided by Django REST Framework

---

## Tech Stack

| Technology            | Purpose              |
| --------------------- | -------------------- |
| Python                | Programming Language |
| Django                | Web Framework        |
| Django REST Framework | REST API Development |
| SQLite                | Database             |
| django-filter         | Filtering Support    |

---

## Project Structure

```text
blog/
│── blog/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
│── helloworld/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── permissions.py
│   ├── filters.py
│   ├── admin.py
│   └── urls.py
│
│── manage.py
│── db.sqlite3
└── README.md
```

---

## API Features

### Blog Posts

* Create a new blog post
* Retrieve all blog posts
* Retrieve a specific post
* Update an existing post
* Delete a post

### Search

Search posts using:

* Title
* Content

### Filtering

Filter blog posts based on:

* Creation Date

### Pagination

Responses are paginated using **LimitOffsetPagination** with a page size of **5** records.

---

## Authentication & Authorization

* Only authenticated users can access protected endpoints.
* Every newly created post is automatically linked to the logged-in user.
* Only the creator of a post can update or delete it.
* Other authenticated users have read-only access.

---

## Installation

### Clone the repository

```bash
git clone https://github.com/your-username/blog-rest-api.git
```

### Navigate to the project

```bash
cd blog-rest-api
```

### Create a virtual environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Apply migrations

```bash
python manage.py migrate
```

### Create a superuser

```bash
python manage.py createsuperuser
```

### Run the development server

```bash
python manage.py runserver
```

---

## API Endpoints

| Method | Endpoint | Description              |
| ------ | -------- | ------------------------ |
| GET    | `/`      | Retrieve all blog posts  |
| POST   | `/`      | Create a new blog post   |
| GET    | `/<id>/` | Retrieve a specific post |
| PUT    | `/<id>/` | Update a post            |
| PATCH  | `/<id>/` | Partially update a post  |
| DELETE | `/<id>/` | Delete a post            |

Authentication interface:

```
/api-auth/
```

---

## Screenshots

You can add screenshots of:

* Django REST Framework Browsable API
* Login page
* CRUD operations
* Search functionality
* Filtered results

---

## Future Enhancements

* JWT Authentication
* Categories and Tags
* Comments API
* Like/Unlike Posts
* Image Upload Support
* API Documentation (Swagger/OpenAPI)
* PostgreSQL Support
* Deployment using Docker

---

## Learning Outcomes

This project helped strengthen my understanding of:

* REST API Design
* Django REST Framework
* ModelViewSets
* Serializers
* Object-Level Permissions
* Authentication & Authorization
* Search & Filtering
* Pagination
* Database Modeling
* Backend Development Best Practices

---

## License

This project is developed for educational and learning purposes.
