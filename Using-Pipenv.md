**Note: I've moved away from pipenv because of problems described in the installation page of this wiki. Feel free to [import the requirements.txt file to pipenv](https://pipenv.readthedocs.io/en/latest/basics/#importing-from-requirements-txt). This page is deprecated.**

This boilerplate uses [pipenv](https://docs.pipenv.org/basics/#example-pipenv-workflow) as the default package manager. You may use [pip](https://github.com/tko22/flask-boilerplate/wiki/Using-Pip) if you'd like to. The official docs for pipenv are [here](https://docs.pipenv.org/). However, we will provide commonly used commands here.

### Activating the Virtual Environment
You need to always run commands specific to this app inside the virtual environment. Once you start your virtual environment, you should see something like this before your commands `(flask-boilerplate-_rcP-Rlt)`:
```
$ pipenv shell
```
Once you are inside the virtual environment, python will have the dependencies (i.e. Flask, SQLAlchemy, etc) installed so you are able to run tests, migrate the database, or start the server! To exit:
```
(flask-boilerplate-_rcP-Rlt) $ exit
```
### Using `pipenv run`
If you just want to run a couple commands and you don't want your command line to be inside the virtual environment you can use `pipenv run` before any command and it will run that command inside the virtual environment although you aren't inside the virtual environment in your shell. For example, I can migrate and upgrade the database without the `(flask-boilerplate-_rcP-Rlt)` before my commands with this:
```
$ pipenv run python manage.py db migrate
$ pipenv run python manage.py db upgrade
```
### Installing and adding other dependencies
If you'd like to add another package to your application, run:
```
$ pipenv install <package>
```
So if you'd like to add [flask-login](https://flask-login.readthedocs.io/en/latest/), run
```
$ pipenv install flask-login
```
The package will be installed to the virtual environment and it will be added to the list of dependencies in `Pipfile`
### Generating a `requirements.txt` file
To generate a `requirements.txt` file, which is another common way of managing dependencies, you may run
```
$ pipenv lock -r > requirements.txt
```