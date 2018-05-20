# Application Structure
* ```api/views/``` - Holds files that define your endpoints
* ```api/models.py``` - Defines your database schema
* ```api/__init__.py``` - What is initially ran when you start your application
* ```api/utils.py``` - utility functions and classes - explained [here](./docs/conventions.md)
* ```tests/``` - Folder holding tests
#### Others
* ```config.py``` - Provides Configuration for the application. There are two configurations: one for development and one for production using Heroku. 
* ```manage.py``` - Command line interface that allows you to perform common functions with a command
* ```requirements.txt``` - A list of python package dependencies the application requires
* ```runtime.txt``` & ```Procfile``` - configuration for Heroku
* ```Dockerfile``` - instructions for Docker to build the Flask app
* ```docker-compose.yml``` - config to setup this Flask app and a Database
* ```postgres-data/``` - Postgres Docker Container data - doesnt exist until you build your docker images and start your containers
* ```migrations/``` - Holds migration files – doesn't exist until you ```python manage.py db init``` if you decide to not use docker