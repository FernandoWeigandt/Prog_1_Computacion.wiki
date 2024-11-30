# Quick Overview into the backend

The backend of this app is mainly based in two frameworks:
- Flask ([see more](https://flask.palletsprojects.com/es/stable/))
- SQLAlquemy ([see more](https://docs.sqlalchemy.org/en/20/genindex.html))

This are only the main frameworks used in this proyect, but there are also more libs used for the proyect to work. All of this will be covered in the following sections.

## Starting

The first things you have to know is what is Flask. What I recommend is to read the official docs of Flask. However, I'll give a quick explanation about the functionality and how the proyect is set to work.

## Flask introduction

Flask is a lightweight WSGI web application framework. It is designed to make getting started quick and easy, with the ability to scale up to complex applications.

> You may say: "Yeah, a WSGI. What in the earth is that thing? 

Well, let me explain you. The Web Server Gateway Interface (WSGI) is a simple [calling convention](https://en.wikipedia.org/wiki/Calling_convention) for [web servers](https://en.wikipedia.org/wiki/Web_server) to forward requests to [web applications](https://en.wikipedia.org/wiki/Web_application) or [frameworks](https://en.wikipedia.org/wiki/Web_framework) written in the [Python programming language](https://en.wikipedia.org/wiki/Python_(programming_language)). It's basically a python standard that defines how a web server and applications communicate with each other.

Now we know what is a WSGI, lets continue with Flask. 

In flask an app may look like this:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```

So what did that code do?

1. First we imported the [Flask](https://flask.palletsprojects.com/en/stable/api/#flask.Flask) class. An instance of this class will be our WSGI application.
2. Next we create an instance of this class. The first argument is the name of the application’s module or package. `__name__` is a convenient shortcut for this that is appropriate for most cases. This is needed so that Flask knows where to look for resources such as templates and static files. 
3. We then use the [route()](https://flask.palletsprojects.com/en/stable/api/#flask.Flask.route) decorator to tell Flask what URL should trigger our function.
4. The function returns the message we want to display in the user’s browser. The default content type is HTML, so HTML in the string will be rendered by the browser.

Save it as `app.py` or something you like. Avoid `flask.py` because it would conflict with flask itself.

Then to execute it there are multiple ways:
1. Using `flask` cli command:
```bash
# If you name it app, flask automatically detect it and run it
flask run
# Other way to run is
flask --app `app-name` run
```
2. Using python:
```bash
python3 app.py
```
See [Command Line Interface](https://flask.palletsprojects.com/en/stable/cli/) for more details.

After watching this, lets see what is going on in this proyect.

## Flask in this proyect

In this proyect, if you navigate throught the backend directory, you will see an `app.py` file. As you may guess, this file contains the rules to start the backend app. So, lets take a look inside it.

```python
from main import create_app
import os

app = create_app()

app.app_context().push()

from main import db

if __name__ == '__main__':
    db.create_all()
    app.run(debug=True,port=os.getenv('PORT'))
```

As you can see, even though it look's very similar, there are some unfamiliar syntax. Lets look deeper to see whats going on.

First as you can see, we import `create_app()` method from module `main` and the `os` lib. Then we call `create_app()` method. Lets look whats inside of this method: