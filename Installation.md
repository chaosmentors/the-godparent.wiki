> Version 0.1.21101.1 \
> Created by [famaniel](https://github.com/famaniel) \
> Last modified by [famaniel](https://github.com/famaniel)

## Python version

The *godparent* is based on [Python](https://www.python.org). To run on your
device, the app needs to support Python in [version 3.7](https://docs.python.org/3.7/) or above.

## Dependencies

The service is depending on third-party-packages, to allow easier development
and added features. The dependencies are as follows:

- [SQLite >=3.35](https://sqlite.org/index.html): A lightweight, library-based SQL
  DBMS. Used to store the data.
- [Flask >= 1.1.2](https://flask.palletsprojects.com/en/1.1.x/foreword/): A python
  framework for developing web-based applications in python.
- [Flask-WTF >= 0.14](https://flask-wtf.readthedocs.io/en/stable/): A flask-extension
  for wrapping the [WTForms](https://wtforms.readthedocs.io/en/2.3.x/) framework
  into flask.
- [WTForms >=2.2.1](https://wtforms.readthedocs.io/en/2.3.x/): A lightweight python
  framework to design and deliver forms on web-applications.
- [Werkzeug <=1.0.1](https://werkzeug.palletsprojects.com/en/1.0.x/): A tool to
  create WSGI compatible applications.
- [Jinja >=2.11](https://jinja.palletsprojects.com/en/2.11.x/): A template
  processor for Python.

## Configuration

The service is configured through a configuration file, named ```config.json```.

This file contains the basic configuration parameters. It has to be stored in
the instance folder of the currently running instance. 

### Configuration parameters

#### ```SECRET_KEY```
The ```SECRET_KEY``` value is a string, that is used by the system to create
tokens and protect forms from [Cross-site request forgery](https://en.wikipedia.org/wiki/Cross-site_request_forgery) 
The secret key must be set to an individual value, which must not be known to
anyone on the outside. Therefore the instance folder should never be accessible
through calls of the web site.
