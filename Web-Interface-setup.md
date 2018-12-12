The web interface is based on django. To run it on your local network you can use the development server by executing the following terminal command in the directory of the project

    $ python manage.py runserver 0.0.0.0:8000

Note: you need to define a file called `secret_vars.py` which contains two variables: SECRET_KEY (Django's secret key) and HOSTS (Allowed hosts).