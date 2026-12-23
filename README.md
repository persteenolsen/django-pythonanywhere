
# Python + Django + MySQL + Models + PythonAnywhere

This example demonstrates how to build and deploy a Django 5 web application using PythonAnywhere, MySQL, SQLite, Django Models and the Django Admin Backend.

**Last updated:** 23-12-2026

## Demo at PythonAnywhere

https://persteen.pythonanywhere.com/

## Installing

- Download Python from the official website: https://python.org/
- Verify your Python installation in PowerShell:

      python --version

- Install the Python extension for Visual Studio Code. This also provides Pylance.
- Download or fork this Django Starter Website from GitHub.
- Create a virtual environment named `.venv` for local development.
- In VS Code, you can create a virtual environment using: View → Command Palette → Python: Create Environment.

## Install locally using Python commands in Windows 10 PowerShell

Create a virtual environment:

    python -m venv .venv

Activate the virtual environment:

    .venv\Scripts\activate

Install the required packages:

    pip install -r requirements.txt

Update requirements.txt if you have installed or changed packages:

    pip freeze > requirements.txt

Start the Django development server:

    python manage.py runserver

Your Django application is now available at:

http://127.0.0.1:8000/

## Install using Python commands in the PythonAnywhere Bash Console

Create a virtual environment:

    mkvirtualenv --python=python3.12 myvirtualenv

Activate it:

    workon myvirtualenv

Install the required packages:

    pip install -r requirements.txt

Alternatively, install the packages individually:

    pip install whitenoise==6.11.0
    pip install PyMySQL==1.1.2
    pip install python-dotenv==1.0.1
    pip install Django==5.1.11

Navigate to your Django project directory:

    cd ~/mysite

When using the virtual environment, Django 5.1.11 will be available.

If you do not activate the virtual environment, PythonAnywhere may use its global Python and Django installations instead.

**Important:** Make sure that the virtual environment configured under the PythonAnywhere Web tab is the same one you use in the Bash Console.

## How it Works

Our Django application, `example`, is configured as an installed application in `mysite/settings.py`:

    INSTALLED_APPS = [
        # ...
        'example',
    ]

We allow all subdomains in `ALLOWED_HOSTS`, in addition to 127.0.0.1:

    ALLOWED_HOSTS = ['*']

For a production website, it is recommended to specify your actual domain instead of using a wildcard.

The WSGI module must expose the Django application through a public variable named `app`:

    # mysite/wsgi.py
    app = get_wsgi_application()

The corresponding `WSGI_APPLICATION` setting uses the `app` variable from the `mysite.wsgi` module:

    # mysite/settings.py
    WSGI_APPLICATION = 'mysite.wsgi.app'

This Django example uses the Web Server Gateway Interface (WSGI) to handle requests on PythonAnywhere.

## Routing

There are several views in `example/views.py` which load HTML Django Templates from the `templates` directory.

The views are exposed through URLs in `example/urls.py`:

    # example/urls.py
    from django.urls import path

    from example.views import index
    from example.views import about
    from example.views import me

    urlpatterns = [
        path('', index),
        path('about', about),
        path('me', me),
    ]

Finally, these URLs are made accessible to the Django server through `mysite/urls.py`:

    # mysite/urls.py
    from django.urls import path, include

    urlpatterns = [
        ...
        path('', include('example.urls')),
    ]

## Templates

To use Django templates, create a directory named `templates` at the project root and put your HTML files there.

There is only one Django application in this project, so the `templates` directory can be located at the project root.

Tell Django where to look for templates in `mysite/settings.py`.

Find the `TEMPLATES = []` section and add the templates directory:

    'DIRS': [BASE_DIR / 'templates'],

## Running Locally

Start the Django development server:

    python manage.py runserver

Your Django application is now available at:

http://127.0.0.1:8000/

## The Admin Backend and Databases

The Django Admin Backend uses a MySQL database on PythonAnywhere for production.

The project can also be configured to use SQLite for local development.

### MySQL at PythonAnywhere

To connect to MySQL, install the required Python package.

This project uses PyMySQL:

    pip install PyMySQL

If you use a virtual environment, make sure PyMySQL is included in `requirements.txt`.

Take a look at these files for the MySQL configuration:

- `mysite/mysql_setup.py`
- `mysite/__init__.py`
- `mysite/settings.py`

The project loads MySQL database settings from a `.env` file using environment variables:

    DB_ENGINE
    DB_NAME
    DB_USER
    DB_PASSWORD
    DB_HOST

The `.env` file must never be uploaded to a public GitHub repository. Add it to `.gitignore`.

### SQLite for Local Development

For local development, you can configure SQLite in `mysite/settings.py`.

Find the `DATABASES = {}` section and use:

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.sqlite3',
            'NAME': BASE_DIR / 'db.sqlite3',
        }
    }

Comment out or replace the MySQL configuration when using SQLite.

### Creating a Django Superuser at PythonAnywhere

To create a superuser for the Django Admin Backend, use the **Bash Console**, not the MySQL Console.

Django automatically creates the user in the database configured in `mysite/settings.py` and handles password hashing.

**Important:** If your MySQL settings are loaded from a `.env` file through the PythonAnywhere WSGI configuration, the environment variables are not automatically available in the Bash Console.

You must load them before running Django management commands.

**Step 1. Start a Bash Console**

Open a Bash Console in your PythonAnywhere account. Make sure you are using the virtual environment configured for your website.

**Step 2. Navigate to your Django project**

    cd /home/yourusername/mysite

**Step 3. Load the environment variables**

    export $(grep -v '^#' .env | xargs)

This loads the variables from your `.env` file into the current Bash session.

Note: This command assumes your `.env` file contains simple KEY=value entries without shell-special characters or spaces requiring special handling.

**Step 4. Verify the database configuration**

Run:

    python manage.py shell -c "from django.conf import settings; print(settings.DATABASES['default']['ENGINE'])"

The expected result when using MySQL is:

    django.db.backends.mysql

**Step 5. Create your superuser**

    python manage.py createsuperuser

Django will ask for:

- Username
- Email address
- Password
- Password confirmation

Your superuser is now created in your configured MySQL database.

You can access the Django Admin Backend at:

    https://yourdomain.pythonanywhere.com/admin/

**Important:** Remember to load the `.env` variables in the Bash Console before running Django management commands that require database access.

For example:

    python manage.py createsuperuser
    python manage.py makemigrations
    python manage.py migrate
    python manage.py collectstatic

You do not need to insert users manually into MySQL. Always use Django's `createsuperuser` command.

### Django Migrations

Create database migrations:

    python manage.py makemigrations

Apply migrations to MySQL or SQLite:

    python manage.py migrate

You must run migrations when setting up the project for the first time and whenever you add, update or delete Django models.

## Static Files for the Frontend

There is only one Django application in this project.

The directories `static` and `assets` can be created at the project root.

Make sure the Python package `whitenoise` is installed from `requirements.txt` if you are using a virtual environment on PythonAnywhere.

Check that the following middleware is included in `MIDDLEWARE` in `mysite/settings.py`:

    'whitenoise.middleware.WhiteNoiseMiddleware',

Find the static file configuration in `mysite/settings.py`:

    STATIC_URL = 'static/'

The `static` directory contains the static files used by the application.

Configure the static root:

    STATIC_ROOT = BASE_DIR / 'static'

## Additional Directory for Static Files

If you want to use an additional directory for static files, you can configure the `assets` directory in `mysite/settings.py`:

    STATICFILES_DIRS = [
        BASE_DIR / 'assets',
    ]

The files in `assets` will be collected into the static root when running:

    python manage.py collectstatic

Note: `collectstatic` may not be necessary during local development, but it is normally required when deploying static files to PythonAnywhere.

## Check That Django Is Serving Static Files

After deployment, test an image using its URL:

    https://yourdomain.pythonanywhere.com/static/pso-django.jpg

Or when running locally:

    http://127.0.0.1:8000/static/pso-django.jpg

If everything is configured correctly, your photo should be displayed.

CSS files can be tested in the same way.

You can now use images and CSS in your Django templates.

## Deployment to PythonAnywhere

Before deployment, make sure your static files are ready.

Run:

    python manage.py collectstatic

Make sure `DEBUG = False` in `mysite/settings.py` for production.

Check that `ALLOWED_HOSTS` contains your actual PythonAnywhere domain.

Copy your local project files to PythonAnywhere.

On PythonAnywhere:

1. Configure your virtual environment in the Web tab.
2. Check your WSGI configuration file.
3. Make sure your `.env` file is present in your project directory.
4. Make sure the WSGI configuration loads the `.env` variables.
5. Check your MySQL database configuration.
6. Configure your static files in the Web tab.
7. Reload your web application.

Remember that the Bash Console does not automatically load the `.env` variables just because they are loaded in the WSGI configuration. Use the instructions in the section "Creating a Django Superuser at PythonAnywhere" when running management commands.

## Models

This example also demonstrates how to add a simple Django Model named `Post`, which can be administered through the Django Admin Backend and displayed on the frontend.

### Step 1. Create the Model

Create a file named `example/models.py` and add your new `Post` model.

### Step 2. Register the Model

Register your model in:

    example/admin.py

This makes the model available in the Django Admin Backend.

### Step 3. Create the View

Create a view for handling posts in:

    example/views.py

### Step 4. Add the URL

Add a view and URL for the blog in:

    example/urls.py

### Step 5. Create the Template

Create a template for displaying posts:

    templates/blog.html

### Step 6. Create the Migration

Make sure the `example/migrations` directory exists and contains an `__init__.py` file.

Run:

    python manage.py makemigrations example

**Note:** It is important to specify the application name, `example`, in the command.

This creates a migration file that describes the changes needed to create the database table for your new model.

### Step 7. Apply the Migration

Run:

    python manage.py migrate

This creates the `Post` table in your SQLite or MySQL database.

You are now ready to administer your posts through the Django Admin Backend and display them on the frontend.

## Happy Django Development! :-)

