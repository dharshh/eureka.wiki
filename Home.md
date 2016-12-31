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


**End Points:**

* http://127.0.0.1:8000/api/providers/2 - GET
* http://127.0.0.1:8000/api/create_provider/ - POST

payload:

{
"provider_name" : "Tommy Store", 
"provider_description" : "I am another dummy data too", 
"category_id" : "1", 
"subcategory_id" : "1", 
"country_id" : "1", 
"state_id" : "1", 
"city_id" : "1", 
"locality_id" : "2", 
"pin_code" : "560067", 
"landmark" : "Roopena agraharaa", 
"address" : "This is my address tooo", 
"latitude" : "123452", 
"longitude" : "254321"
}