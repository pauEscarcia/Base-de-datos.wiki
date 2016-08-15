#Create the model to the database


| Category      |     Type                   | 
| ------------- |:--------------------------:| 
| name          | CharField(max_length=60)   | 
| description   | TextField                  | 

| Clasification |     Type                   | 
| ------------- |:--------------------------:| 
| name          | CharField(max_length=60)   | 
| description   | TextField                  | 
| category_rel  | ManyToManyField            | 

| Activity         |     Type                   | 
| -----------------|:--------------------------:| 
| name             | CharField(max_length=60)   | 
| description      | TextField                  | 
| availability     | CharField                  | 
| clasification_rel| ManyToManyField            | 
| cost             | TextField                  | 
| currency         | TextField                  | 

| Provider         |     Type                   | 
| -----------------|:--------------------------:| 
| date             | DateTimeField              |
| name             | CharField(max_length=60)   | 
| direction        | TextField                  | 
| manager          | CharField                  | 
| emaii            | EmailField                 | 
| page             | URLField                   | 
| facebook         | CharField                  | 
| youtube          | CharField                  | 
| whatsapp         | CharField                  | 
| instagram        | CharField                  | 
| twitter          | CharField                  | 
| tumblr           | CharField                  | 
| business_phone   | CharField                  | 
| cel_phone        | CharField                  | 
| latitude         | FloatField                 | 
| longitude        | FloatField                 | 
| activity_rel     | ManyToManyField            | 



##Creating an application
To keep everything tidy, we will create a separate application inside our project. It is very nice to have everything organized from the very beginning. To create an application we need to run the following command in the console (from `proyect` directory where `manage.py` file is):
```
ent\Scripts\activate
cd project
python manage.py startapp browser
```
After creating an application we also need to tell Django that it should use it. We do that in the file `trixdiscover/settings.py` We need to find `INSTALLED_APPS` and add a line containing 'browser'). 
##Creating a blog post model

In the `blog/models.py` file we define all objects called `Models` - this is a place in which we will define our blog post.
Let's open `blog/models.py`, remove everything from it and write code like this:
```
from __future__ import unicode_literals

from django.db import models
from django.utils import timezone

class Category(models.Model):
	idCategory = models.AutoField(primary_key=True)
	name= models.CharField(max_length=60)
	description= models.TextField()

#	def publish(self):
#		self.published_date = timezone.now()
#		self.save()

	def __str__(self):
		return self.name

class Clasification (models.Model):
	#idClasificacion = models.AutoField(primary_key=True)
	name= models.CharField(max_length=60)
	description= models.TextField()
	#category_idCategory = models.ForeignKey(Category)
	category_rel = models.ManyToManyField(Category)

	def __str__(self):
		return self.name
class Activity (models.Model):
	name= models.CharField(max_length=60)
	description= models.TextField()
	availability= models.CharField(max_length=60)
	duration= models.CharField(max_length=60)
	clasification_rel = models.ManyToManyField(Clasification)
	cost= models.TextField()
	currency= models.CharField(max_length=60)

	def __str__(self):
		return self.name
class Provider (models.Model):
	date = models.DateTimeField(default=timezone.now)
	name = models.CharField(max_length=60)
	direction= models.CharField(max_length=60)
	manager= models.CharField(max_length=60)
	emaii= models.EmailField()
	page= models.URLField()
	facebook= models.CharField(max_length=60, blank=True, null=True)
	youtube= models.CharField(max_length=60, blank=True, null=True)
	whatsapp= models.CharField(max_length=60, blank=True, null=True)
	instagram= models.CharField(max_length=60, blank=True, null=True)
	twitter= models.CharField(max_length=60, blank=True, null=True)
	tumblr= models.CharField(max_length=60, blank=True, null=True)
	business_phone= models.CharField(max_length=60)
	cel_phone= models.CharField(max_length=60, blank=True, null=True)
	latitude=models.FloatField()
	longitude=models.FloatField()
	activity_rel = models.ManyToManyField(Activity)

	def __str__(self):
		return self.name

```

## Create tables for models in your database
The last step here is to add our new model to our database. First we have to make Django know that we have some changes in our model (we have just created it!). Go to your console window and type `python manage.py makemigrations browser`. It will look like this:
```
(ent)C:\Users\usuario\Documents\GitHub\gitHub\trixdiscovercms\project>manage.py makemigrations browser
Migrations for 'browser':
  0001_initial.py:
    - Create model Activity
    - Create model Category
    - Create model Clasification
    - Create model Provider
    - Add field clasification_idClasification to activity
```

Django prepared for us a migration file that we have to apply now to our database. Type `python manage.py migrate browser` and the output should be:

``` 
(ent)C:\Users\usuario\Documents\GitHub\gitHub\trixdiscovercms\project>manage.py migrate browser
Operations to perform:
  Apply all migrations: browser
Running migrations:
  Rendering model states... DONE
  Applying browser.0001_initial... OK
```

### Django admin
To add, edit and delete posts we've just modeled, we will use Django admin.
Let's open the `blog/admin.py` file and replace its content with this:

```
from django.contrib import admin
from .models import  Category, Clasification, Activity, Provider

# Register your models here.
admin.site.register(Category)
admin.site.register(Clasification)
admin.site.register(Activity)
admin.site.register(Provider)
```


OK, time to look at our Post model. Remember to run ` python manage.py runserver` in the console to run the web server. Go to the browser and type the address http://127.0.0.1:8000/admin/




