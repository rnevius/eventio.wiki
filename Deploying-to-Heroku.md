While there are myriad options for deploying Python/Django projects to the web, the easiest options are by far Platforms as a Service (PaaS) such as [Heroku](https://www.heroku.com/). Heroku allows developers to develop, run, and manage applications without the complexity of building and maintaining the infrastructure (servers) typically associated with deploying an app. Add a few lines of configuration text to a couple of files and you're done. The best part: Heroku is 100% free for non-resource-intensive projects like ours. 

## Steps
1. [Sign Up for a Heroku Account](#sign-up-for-a-heroku-account)
2. [Download and Install the Heroku CLI](#download-and-install-the-heroku-cli)
3. [Install Additional Project Dependencies](#install-additional-project-dependencies)
4. [Freeze Project Dependencies](#freeze-project-dependencies)
5. [Create a Procfile](#create-a-procfile)
6. [Specify a Version of Python](#specify-a-version-of-python)
7. [Commit Your Changes to Git](#commit-your-changes-to-git)
8. [Create a New Heroku Dyno](#create-a-new-heroku-dyno)
9. [Push Your Code to Heroku](#push-your-code-to-heroku)

## Sign Up for a Heroku Account

[Creat an account](https://signup.heroku.com/) on Heroku, if you don't already have one. Make a note of the email address and password you use, as you'll need it later.

## Download and Install the Heroku CLI

Download the specific Command Line Interface (CLI) for your operating system [here](https://devcenter.heroku.com/articles/heroku-command-line). Install the tool with the default options.

## Install Additional Project Dependencies

While the development server offered by Django (which is run via `python manage.py runserver`) is great for development, it is not an acceptable option for running apps in a "production" environment. Instead, we need to install something like Gunicorn (a production-ready web server) for serving our application and handling requests. Make sure to `cd` into your `eventio/` project, activate your virtual environment (`source ../venvs/eventio/scripts/activate`), and install Gunicorn into that virtual environment via pip:

```
pip install gunicorn
```

In addition, Django does not support serving static files (such as CSS files, images, and JavaScript) in production. In our local development environment, the Django development server handles serving static files. In a production environment, however, you'll need to use a dedicated static file server (such as Nginx) or a tool such as the [WhiteNoise](https://warehouse.python.org/project/whitenoise/) project for best-practice serving of static assets. In our case, we'll install WhiteNoise with pip:

```
pip install whitenoise
```

WhiteNoise requires a bit of configuration; so open your **settings.py** file, scroll to the bottom, and add the following definitions:

```
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
STATICFILES_STORAGE = 'whitenoise.django.GzipManifestStaticFilesStorage'
```

Once your settings file has been altered and saved, open up the **wsgi.py** file and change it (i.e. add two new lines of code) to look like this:

```
import os

from django.core.wsgi import get_wsgi_application
from whitenoise.django import DjangoWhiteNoise

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "eventio.settings")

application = get_wsgi_application()
application = DjangoWhiteNoise(application)
```

## Freeze Project Dependencies

By this point, we've installed a few Python packages with pip. We can list these out with:

```
pip list
```

In order for Heroku to know which packages we'll need installed on our production server, we have to "freeze" them into a requirements file:

```
pip freeze > requirements.txt
```

This will generate a new file containing a list of dependencies in your project's root directory.

## Create a Procfile

A Procfile is a Heroku-specific text file in the root directory of your application that defines process types and explicitly declares what command should be executed to start your app. In our case:

```
echo 'web: gunicorn eventio.wsgi --log-file -' > Procfile
```

This creates a new file and declares a single process type, `web`, and the command needed to run it. The name, `web`, is important here. It declares that this process type will be attached to the HTTP routing stack of Heroku, and receive web traffic when deployed.

## Specify a Version of Python

Since there are multiple versions of Python, we need to let Heroku know which version we'd like to use to run our app. To do this, we'll create a **runtime.txt** file and specify a Python version in it:

```
echo 'python-3.5.2' > runtime.txt
```

## Commit Your Changes to Git

Now is a good time to make sure your project still runs properly. Run your development server with `python manage.py runserver`, and open your app in a browser. If everything seems to be working, use `Ctrl+C` to stop the server.

Use `git status` to take a look at all of the changes you've made to your project since your last commit. You may see that you've made updates to different templates and configuration files, and you should see a couple of new files listed at the very bottom. If everything looks good, add all of your files to be committed:

```
git add --all .
```

Write a commit message and create a new commit with a helpful message of your choosing:

```
git commit -m "Configure Heroku"
```

Optionally, push these changes to Github:

```
git push origin master
```

## Create a New Heroku Dyno

A Heroku "dyno" is a lightweight Linux container that runs a single user-specified command (specified in a Procfile). In our case, we're going to create a web dyno that receives HTTP traffic.

First, we need to login to Heroku:

```
heroku login
```

NOTE: If you seen an error here, you may have to login via the default Windows Command Prompt. You can open the Command Prompt by using `Ctrl+R` to upen the Run application, typing in `cmd`, and hitting `Enter` on your keyboard. The Command Prompt can also be found in your start menu. Run the `heroku login` command and enter your credentials. When you're done, close the Windows Command Prompt and return to your Bash Terminal.

Once you're logged in, you'll need to create a new, empty dyno:

```
heroku create
```

The `heroku create` command will create a new server for you, and will provide you with a unique URL that you can use to view your project on the web. In my case, it looks like this: https://fierce-anchorage-59198.herokuapp.com/ . This URL can be changed in your Heroku dashboard. 

## Push Your Code to Heroku

Finally, push your code to Heroku. Heroku will see your **Procfile**, **runtime.txt**, and **requirements.txt**, and will use them to automatically provision your server:

```
git push heroku master
```

If everything worked, you should see output similar to the following:

```
...
-----> Launching... done, v7
       https://intense-falls-9163.herokuapp.com/ deployed to Heroku
```

Follow the provided link, and see your project in all its glory! Feel free to share this link with your friends, family, or app users.
