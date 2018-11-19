# Welcome to the flask-boilerplate wiki!
This is an minimal but opinionated boilerplate meant for building out simple REST APIs deployed with Heroku primarily used at [Hack4Impact UIUC](https://github.com/hack4impact-uiuc). This app is written in Python 3.6 with Postgres 10 as the chosen data persistance. You can deploy it with another service, like AWS, Google Cloud, or DigitalOcean with Gunicorn and Nginx, but instructions for that are not provided. Included are simple examples and instructions developing with or without Docker are provided. I've also written a <a href="https://medium.freecodecamp.org/docker-development-workflow-a-guide-with-flask-and-postgres-db1a1843044a">blog post</a> about using Docker based on this repository.<br>

Some tools we use: 
- [pipenv](https://docs.pipenv.org/#) for dependency management
- [black](https://github.com/ambv/black) for code formatting
- [mypy](http://mypy-lang.org/) for optional static typing

 
## Getting Started
First, you must setup install and setup Python3 and Postgres. [Here](https://github.com/tko22/flask-boilerplate/wiki/Installation) are the installation docs. Once you are done, look into the structure of the boilerplate and the [conventions](https://github.com/tko22/flask-boilerplate/wiki/Conventions) and [simple examples on interacting with the database](https://github.com/tko22/flask-boilerplate/wiki/Troubleshooting) with SQLAlchemy. There's also a list of some [common bugs/problems](https://github.com/tko22/flask-boilerplate/wiki/Troubleshooting) I've ran into! All of the topics are to your right!

One great way to start after everything is set up is to read the [[Understanding this boilerplate]]. It will go through what executes and a little bit of the design choices I made when coming up with this boilerplate.

## Resources
- [Flask Docs](http://flask.pocoo.org/docs/latest)
- [Patterns from Flask (I pull a lot from this)](http://flask.pocoo.org/docs/1.0/patterns/)
- [Flask-SQLAlchemy](http://flask-sqlalchemy.pocoo.org/2.3/)
- [Different ways to use SQLAlchemy in Flask (we use Flask-Alchemy)](http://flask.pocoo.org/docs/1.0/patterns/sqlalchemy/)
- [Flask Application Contexts](http://flask.pocoo.org/docs/1.0/appcontext/#creating-an-application-context)
