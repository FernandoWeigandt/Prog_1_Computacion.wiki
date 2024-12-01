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

As you can see, even though it looks very similar, there is some unfamiliar syntax. Lets look deeper to see what's going on.

First as you can see, we import `create_app()` method from module `main` (as it's stored in `__init__.py` file, when `main` module is called, the imports and elements are initialized) and the `os` lib. Then we call `create_app()` method. Lets look whats inside of this method:

Well to see the method is better to take a look into the entire `__init__.py` file stored in the main module.

```python
from flask import Flask
from dotenv import load_dotenv
from flask_restful import Api
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate
from flask_jwt_extended import JWTManager
from flask_mail import Mail
import os

api = Api()
db = SQLAlchemy()
migrate = Migrate()
jwt = JWTManager()
mailsender = Mail()

def create_app():
    app=Flask(__name__)
    load_dotenv()

    if not os.path.exists(os.getenv("DATABASE_PATH")+os.getenv("DATABASE_NAME")):
        os.mknod(os.getenv("DATABASE_PATH")+os.getenv("DATABASE_NAME"))

    app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
    app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:////'+os.getenv('DATABASE_PATH')+os.getenv('DATABASE_NAME')
    db.init_app(app)
    migrate.init_app(app,db)

    import main.resources as resources

    #User
    api.add_resource(resources.UsersResources, '/users')
    api.add_resource(resources.UserResources, '/user/<id>')
    #Book
    api.add_resource(resources.BooksResources, '/books')
    api.add_resource(resources.BookResources, '/book/<id>')
    #Rent
    api.add_resource(resources.RentsResources, '/rents')
    api.add_resource(resources.RentResources, '/rent/<id>')
    #Notifications
    api.add_resource(resources.NotificationsResources, '/notifications')
    api.add_resource(resources.NotificationResources, '/notification/<id>')
    #Comments
    api.add_resource(resources.CommentsResources, '/comments')
    api.add_resource(resources.CommentResources, '/comment/<id>')
    #Authors
    api.add_resource(resources.AuthorsResources, '/authors')
    api.add_resource(resources.AuthorResources, '/author/<id>')
    #BookCopy
    api.add_resource(resources.BookCopiesResources, '/copies')
    api.add_resource(resources.BookCopyResources, '/copy/<id>')

    api.init_app(app)

    app.config['JWT_SECRET_KEY'] = os.getenv('JWT_SECRET_KEY')
    app.config['JWT_ACCESS_TOKEN_EXPIRES'] = int(os.getenv('JWT_ACCESS_TOKEN_EXPIRES'))
    jwt.init_app(app)

    from main.auth import routes
    app.register_blueprint(routes.auth)
    
    app.config['MAIL_HOSTNAME'] = os.getenv('MAIL_HOSTNAME')
    app.config['MAIL_SERVER'] = os.getenv('MAIL_SERVER')
    app.config['MAIL_PORT'] = os.getenv('MAIL_PORT')
    app.config['MAIL_USE_TLS'] = os.getenv('MAIL_USE_TLS')
    app.config['MAIL_USERNAME'] = os.getenv('MAIL_USERNAME')
    app.config['MAIL_PASSWORD'] = os.getenv('MAIL_PASSWORD')
    app.config['FLASKY_MAIL_SENDER'] = os.getenv('FLASKY_MAIL_SENDER')
    mailsender.init_app(app)

    return app
```

Yea, now is clear, isn't it? Well, out of jokes, lets look what's going on. The first lines are mostly imports, but first we will focus in the line 1.

The first line of the file import Flask, and that's what we were suposed to do when creating a flask app. So in this file, we are creating a flask app. If we jump right into line 16 , where the `create_app` method is declared