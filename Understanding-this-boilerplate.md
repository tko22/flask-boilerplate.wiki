Let's first look at the most basic flask app
```Python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<h1>Hello World!</h1>"

if __name__ == "__main__":
     app.run()
```
Pretty simple. when you run `python <file name>`, you start the flask server because it sets up `app` and executes `app.run()`. Remember that whenever you run a python file, it runs top to bottom, and it will execute whatever is under `if __name__ == "__main__"`. To understand that, look at [this](https://thepythonguru.com/what-is-if-__name__-__main__/). 

Now, obviously, we wouldn't want to put everything in one file, since you want your code to flow well and be readable based on the logic and dependencies of your application. For many applications, especially building out REST APIs with Postgres (what this boilerplate was intended for), we want to split out the models, which describe our interaction with the database tables, as well as splitting out the endpoints, based on what the endpoints are written for (authentication, different resources?, etc.). Thus, like many other projects, flask-boilerplate puts the entire flask application in a module, which I name `api`. Let's also split up the database model abstractions and the endpoints into `models` and `views` folders. 

So, how do we move the same executions as shown by the initial code and move it over to this new structure?

First, we must understand [python's import system](https://docs.python.org/3/reference/import.html). In python, whenever a folder has `__init__.py`, it is a package. Whenever, you import the package, the code in `__init__.py` will be executed. Whenever you import a file, you will also execute whatever is in that file. Remember that python is an interpreted language, meaning that if you provide any code instructions in the file, it will execute. Obviously, if you define functions or classes, they won't execute... but if you have a print statement outside of any defined function/class, it will execute once -- when you import it the first time in the scope of your application's execution. 

So, say you had a module mypackage:
```
package/
    __init__.py
    app.py
```
When you do `from mymodule import app` the first time, it will execute whatever is in `package/__init__.py` and put the variables, functions, etc into its namespace. 





For more on python code structure, look [here](https://docs.python-guide.org/writing/structure/) and for the official documentation on code structure for large applications, look [here](http://flask.pocoo.org/docs/0.12/patterns/packages/)

(when and where we connect to the db, how the flask app is instantiated, etc)