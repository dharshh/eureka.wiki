Welcome to the eureka wiki!

Test project for learning web app development

* Set up mysql
* Create eureka_db and set the user name and pwd as root and root
* pip install virtualenv
* pip install -U Django==1.7
* Clone django_web project
* Cd django_web
* virtualenv env
* source env/bin/activate
* pip install MySQL-python
* Edit your settings.py with the following:
DATABASES = {
   'default': {
       'ENGINE': 'django.db.backends.mysql', 
       'NAME': 'eureka_db',   
       'USER': 'root',
       'PASSWORD': 'root',
       'HOST': '', 
       'PORT': '', 
   }
}
* Cd django_web
* python manage.py syncdb
* pip install south
* pip freeze > requirements.txt
* python manage.py migrate
* python manage.py runserver