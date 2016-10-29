The following is a short guide for getting up and running with a new Django project. Many of these steps are optional (and will be labeled accordingly). However, I recommend you follow all of these steps to ensure you have an optimal setup.

## Contents
- [Initial Setup for a New Machine](#initial-setup-for-a-new-machine)
- [Creating a Virtual Environment](#creating-a-virtual-environment-optional)
- [Setting up the Initial Project File Structure](#setting-up-the-initial-project-file-structure)
- [Running the Development Server](#running-the-development-server)
- [Creating an Admin Superuser](#creating-an-admin-superuser-optional)
- [Adding Apps to Your Project](#adding-apps-to-your-project)
- [Final Considerations](#final-considerations)

## Initial Setup for a New Machine

While all of you should be good to go on your current machine, every new machine that you use for Django development must have [Python](https://www.python.org/downloads/) installed. My recommendation is to use Python 3.

In addition, if you're working on a Windows machine, installing [Git for Windows](https://git-scm.com/download/win) will save you many headaches.

Finally, a good plain-text editor such as [Atom](https://atom.io/) or [Sublime Text 3](https://www.sublimetext.com/3) is essential.

## Creating a Virtual Environment (optional)

Using a different virtual environment for each Django project will ensure that you have project dependencies that are completely isolated from your global install and other Python projects on your local machine. Virtual environments have their own installation directories which don't share libraries with other virtualenv environments.  While there are many ways to create virtual environments, the easiest is to use [Virtualenv](https://virtualenv.pypa.io/en/stable/).

### To Install Virtualenv

```
pip install virtualenv
```

### To Create a New Virtual Environment

Optionally, create a folder (`mkdir`) on your machine that will host your virtualenvs (e.g. a `venvs/` directory).

```
virtualenv SOME_ENV_NAME
```

### Activating a Virtualenv

On Windows:

```
source SOME_ENV_NAME/scripts/activate
```

On Linux or OSX:

```
source SOME_ENV_NAME/bin/activate
```

## Setting up the Initial Project File Structure

Technically, you can run an entire Django project via a single Python file (see my [`minimal-django` project](https://github.com/rnevius/minimal-django) for more information). However, the most common way of starting a new project is to use the `django-admin` command.

From the command line, `cd` into a directory where you'd like to store your code (e.g. a `webapps/` directory), then run the following command:

```
django-admin startproject SOME_PROJECT_NAME
```

This will create a `SOME_PROJECT_NAME` directory in your current directory, filled with a project boilerplate for getting up and running. This file structure will look like the following:

```
SOME_PROJECT_NAME/
    manage.py
    SOME_PROJECT_NAME/
        __init__.py
        settings.py
        urls.py
        wsgi.py
```

These files are:

- The outer `SOME_PROJECT_NAME/` root directory is just a container for your project. Its name doesn't matter to Django; you can rename it to anything you like.
- `manage.py`: A command-line utility that lets you interact with this Django project in various ways.
- The inner `SOME_PROJECT_NAME/` directory is the actual Python package for your project. Its name is the Python package name you'll need to use to import anything inside it (e.g. `SOME_PROJECT_NAME.urls`).
- `SOME_PROJECT_NAME/__init__.py`: An empty file that tells Python that this directory should be considered a Python package.
- `SOME_PROJECT_NAME/settings.py`: Settings/configuration for this Django project.
- `SOME_PROJECT_NAME/urls.py`: The URL declarations for this Django project; a "table of contents" of your Django-powered site.
- `SOME_PROJECT_NAME/wsgi.py`: An entry-point for WSGI-compatible web servers to serve your project.

## Running the Development Server

Change into the outer `SOME_PROJECT_NAME` directory (i.e. the one with `manage.py` in it) and run the following command:

```
python manage.py runserver
```

You'll see the following output on the command line:

```
Performing system checks...

System check identified no issues (0 silenced).

You have unapplied migrations; your app may not work properly until they are applied.
Run 'python manage.py migrate' to apply them.

October 27, 2016 - 15:50:53
Django version 1.10, using settings 'SOME_PROJECT_NAME.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

You've started the Django development server, a lightweight Web server written purely in Python **for development only**.

## Creating an Admin Superuser (optional)

To create an Admin user for your project, run the following:

```
python manage.py createsuperuser
```

## Adding Apps to Your Project

"Apps" typically have one job and can be described in one sentence. Each Django "project" (like the one you created above) can have multiple apps associated with it. Apps are packages that focus on things like `events`, `accounts`, `blog`, or `surveys`.

To create a new app, make sure you're in the same directory as `manage.py` and type this command:

```
python manage.py startapp SOME_PLURALIZED_APP_NAME
```

That'll create a directory `SOME_PLURALIZED_APP_NAME/`, which is laid out like this:

```
SOME_PLURALIZED_APP_NAME/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    views.py
```

You'll usually want to add this app to your `INSTALLED_APPS` list in `settings.py`, and make/migrate migrations via:

```
python manage.py makemigrations
```

...and:

```
python manage.py migrate
```

Read more about the migrations workflow [in the Django documentation](https://docs.djangoproject.com/en/1.10/topics/migrations/#workflow).

## Final Considerations

Your app will likely have static files, interact with forms, and more. The following are links to useful parts of the Django documentation:

- [Static Files](https://docs.djangoproject.com/en/1.10/howto/static-files/) (e.g. images, JavaScript, CSS)
- [Forms in Django](https://docs.djangoproject.com/en/1.10/topics/forms/)