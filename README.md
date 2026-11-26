# Django Blog

A blogging web app built with Django. Write posts, attach multiple images, search by title prefix, and discuss through collapsible comment threads.

## Features

- **Multi-image gallery** – attach several images to a single post
- **Prefix search** – find posts by typing the start of a title
- **Collapsible comments** – keep long discussions tidy by expanding/collapsing threads
- **Media uploads** – user-uploaded images are handled via Django's media settings
- **Django admin** – manage posts and comments from the built-in admin panel

## Tech Stack

- **Backend:** Python, Django
- **Frontend:** HTML, CSS (Django templates)
- **Database:** SQLite (Django default)

## Project Structure

```
Django-blog/
├── blogs/        # Main blog app (models, views, urls)
├── mywebsite/    # Project config (settings, root urls, wsgi)
├── static/       # CSS and other static files
├── templates/    # HTML templates
├── manage.py     # Django management script
└── .gitignore
```

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/Shreshtha731/Django-blog.git
cd Django-blog
```

### 2. Create a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install django pillow
```

> Pillow is needed for image uploads.

### 4. Apply migrations

```bash
python manage.py migrate
```

### 5. Create an admin user

```bash
python manage.py createsuperuser
```

### 6. Run the server

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser. Admin panel is at http://127.0.0.1:8000/admin/.

## Usage

1. Log in to the admin panel and create a post.
2. Upload one or more images to build the gallery.
3. Visit the home page to browse posts, use the search bar to filter by title prefix, and open a post to read or leave comments.

## Future Improvements

- User registration and login
- Post categories and tags
- Pagination
- Deployment (e.g. Render / Railway)

## Author

**Shreshtha Kumar** – [@Shreshtha731](https://github.com/Shreshtha731)
