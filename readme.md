# Online Food App

### Basic Setup

```python
> mkdir online_food
> cd online_food
> python3 -m venv venv
> source venv/bin/activate
> deactivate

> pip list || pip freeze
> pip install django
> django-admin startproject online_food_main .

# Run the project
> python manage.py runserver

# Admin Panel Setup
python manage.py migrate
python manage.py createsuperuser
```

### Problem

**Error**: That port is already in use.
**Solution**: `sudo lsof -t -i tcp:8000 | xargs kill -9`
