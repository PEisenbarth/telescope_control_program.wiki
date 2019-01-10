The web interface is based on Django. To run it on your local network you can use the development server by executing the following terminal command in the project's directory

    $ python manage.py runserver 0.0.0.0:8000

Note: you need to define a file called `secret_vars.py` which contains two constants: SECRET_KEY (Django's secret key) and HOSTS (list with allowed hosts).

