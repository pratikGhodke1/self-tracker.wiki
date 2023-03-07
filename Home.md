This is application which tracks all your personal things ;). This application is developed in python 3.10 using Flask framework with various number of Flask extensions.

Tech Used
- Python 3.10
- Flask (RESTful)
- Pydantic
- Sqlite3 (temp)
- gunicorn

# Project Structure
```
.
├── api
│   ├── config
│   │   └── __init__.py
│   ├── constants
│   │   └── __init__.py
│   ├── __init__.py
│   ├── model
│   │   └── __init__.py
│   ├── routes
│   │   ├── __init__.py
│   │   ├── routes_utils.py
│   │   └── status.py
│   ├── schema
│   ├── service
│   └── util
│       ├── __init__.py
│       └── utils.py
├── app.py
├── poetry.lock
├── pyproject.toml
├── README.md
└── tests
    ├── __init__.py
    └── test_api_version.py
```
# Installation & Setup
This application uses poetry to manage all the dependencies, virtual environment and running application.

### Application Setup
1. Verify python version
    > python -V # python3.10

2. Install poetry
    > pip install poetry

3. Install dependencies using poetry
    > poetry install

### Running Development Server
Simply run python command to start the server. By default, it will run in `development` mode.
> python app.py

### Running Production Server using WSGI
Use `gunicorn` to run the `wsgi.py` file.
> gunicorn -w 4 --bind 0.0.0.0:5002 "wsgi:application"


# Services
This application comprises of various participating services which plays crucial role to maintain the proper flow and communication.
You can check all the [services](https://github.com/pratikGhodke1/self-tracker/wiki/Services) out.

Currently functional services
1. Status Monitoring
2. User Management

# Schema
There are schemas defined for different entities involved in this application which does correlate with others. These schemas will keep changing as the application is being developed.

Take a look at database schemas [here](https://github.com/pratikGhodke1/self-tracker/wiki/Schemas).


# Endpoints
There are different services which have their own set of endpoints such for rest of the world to communicate.
Checkout those [here](https://github.com/pratikGhodke1/self-tracker/wiki/Endpoints).