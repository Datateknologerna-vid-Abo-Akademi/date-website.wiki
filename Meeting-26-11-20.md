# Get to know Django and our new website
This gist is for a dummy project to get started with Django development.

# 1. Prerequirements

- [ ] Install docker
- [ ] Clone DaTe-Website
- [ ] Setup DaTe-Website, following [README.me](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website#readme)

---
# 2. Let's get started (read this before you start implementing)
You will be creating a copy of our extinguished but still existing blog [Forward](https://date.abo.fi/forward/). 

We are going to implement a new feature. Therefore, we want to create a new GitHub branch.  
`git checkout -b feature/your_branch`

Very seldomly you want to make changes directly to develop or any other branch. The best practices with Git is to always create a new branch and then create a pull request.

### 2.1 Create a new module

`python manage.py startapp module_name` <-- This would be the normal way

but because we are running our Django project inside a container we will need to start the container and run the command from there..  

`docker-compose run web python /code/manage.py startapp module_name` <-- Runs the web container from within our compose file, and inside that container we run our python command.

This should have created a new module inside our project.



### 2.2 structure
This is the basic structure of a Django module. Not all the files have been generated, you can create the files first when you need them.

```bash
module_name/
    ├─ migrations/              # Ignore this one, for as long as possible
    ├─ static/                  # User defined static files
    |    └─ module_name/        # Note 'module_name'
    |           ├─ css          # Used defined css
    |           ├─ js           # User defined javascript
    |           └─ ...          # vendors etc.
    ├─ templates/               # Html/admin pages 
    |    ├─ admin/module_name/  # Custom admin pages/modules
    |    └─ module_name/        # Note 'module_name' inside templates
    ├─ __init__.py              # Python module init file, ignore this
    ├─ admin.py                 # Where you register the module to the admin page
    ├─ apps.py                  # App specific definitions, e.g. App_name
    ├─ filters.py               # Custom filters, e.g 'blogs by year'
    ├─ forms.py                 # Module forms
    ├─ models.py                # Where you define your objects/database
    ├─ tests.py                 # Tests, what is tests ?
    ├─ urls.py                  # Urls enter here, gets redirected
    └─ views.py                 # Urls gets redirected here.
```

## 3 Django files and their functions

### 3.1 Models
In this file, you will define your database tables. each class corresponds to a table in our database. Furthermore, we can define functions and methods to query our data and filter each field 

```python
# imports...

class Blog(models.Model): # models.Model indicated that this is a table in our DB
    title           # Char field
    pub_date        # Date field
    body            # Text field

    def summary(self):
        return self.body[:100]

    def was_published_recently(self):
        return self.pub_date >= timezone.now() - datetime.timedelta(days=1)

    def __str__(self):
        return self.title
    ...

class Comment:  
    user            # Char field <-- Not a ref. to User model
    blog            # Ref to Blog
    text            # Text field, comment body
    pub_date        # Date field

```
Remember, after you make changes to your models.py file you will have to make migrations.
Run the following command  
`date-makemigrations`  

Did you notice your migrations were not created by the previous command?
That might be because you haven't registered your module to the settings file.  
>  In your settings.py file. Under installed apps, register your module by name.

Django requires you to migrate after you have altered your migrations. Luckily our commands have this step built-in.  
To migrate run `date-start`. 


### 3.2 urls

In urls.py you define your endpoints.

For this file I want you to have a look at Django's documentation, it's a great place to find information about methods and best practices. [Django documentation](https://docs.djangoproject.com/en/3.1/topics/http/urls/)

hint: scroll down to the first example
```bash
"""
    urls.py
    
    Routes your requests to a given endpoint.
    Remember to register your app/urls in the base URLs (core/urls.py)

"""

 '/'                # Index
 '<int:blog_id>/'   # Detail
```

### 3.3 Views

```python
"""
    views.py

    This will process the data that is shown to the user.
"""
def index(request):
    ...

def detailed(request, blog_id):
    ...
```

### 3.4 Html

```bash
views/module_name/
        ├─ index.html       # All blogs
        └─ detail.html      # One blog
```

```html
<!-- This is our index.html page -->
<head>
    {% load staticfiles %} <!-- Loads django static files directory -->
    ...
</head>
<body>
    <h1>Forward</h1>
    <div>
        {% for blog in all_blogs %} <!-- Django syntax -->
            <a href="{% url 'blog:detail' blog.id %}"><h3>{{ blog.title }}</h3></a>
            <p>{{ blog.summary }}</p>
        {% endfor %}
    </div>
</body>
```

```html
<!-- This is our detail.html page -->
<head>
    {% load staticfiles %} <!-- Loads django static files directory -->
    ...
</head>
<body>
    <div>
        <h1>{{ blog.title }}</h1>
        <p>{{ blog.summary}}</p>
        <p> {{ blog.pub_date_pretty }}</p> <!-- FIX ME! -->
    </div>
    <div>
        {% for comment in comments %}
            <span>
                {{ comment.user }}
                {{ comment.text }}
                {{ comment.pub_date }}
            </span>
            <br>
        {% endfor %}
    </div>
</body>
```

### 3.5 Admin
```Python
"""
Admin.py
Register your model to the admin page
"""
from django.contrib import admin
from .models import Blog, Comment

# It's as simple as this
admin.site.register(Blog)
admin.site.register(Comment)
```
## 4. Tests
Professional developers LOVE to writes tests! (that's why we haven't done any..)

Here is how you run tests:


```bash
# "normal" django
> python manage.py test module_name

# with our docker-compose
> docker-compose web python /code/manage.py test module_name
```

### 4.1 Let's go over some basic tests

```python
# Tests in Django are pretty simple, but it's tedious to test each and every single method.. anyways, let's go over some simple tests for our module

import datetime

from django.test import TestCase
from django.utils import timezone

from .models import Blog, Comment

class BlogModelTests(TestCase):

    # Test 1. Test that our summary method only returns 100 first characters.
    def test_blog_summary(self):
        blog_post = Blog(title="Test post", pub_date=timezone.now(), body="Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Donec quam felis, ultricies nec, pellentesque eu, pretium quis, sem. Nulla consequat massa quis enim. Donec pede justo, fringilla vel, aliquet nec, vulputate eget, arcu. In enim justo, rhoncus ut, imperdiet a, venenatis vitae, justo. Nullam dictum felis eu pede mollis pretium. Integer tincidunt. Cras dapibus. Vivamus elementum semper nisi. Aenean vulputate eleifend tellus. Aenean leo ligula, porttitor eu, consequat vitae, eleifend ac, enim. Aliquam lorem ante, dapibus in, viverra quis, feugiat a, tellus. Phasellus viverra nulla ut metus varius laoreet. Quisque rutrum. Aenean imperdiet. Etiam ultricies nisi vel augue. Curabitur ullamcorper ultricies nisi. Nam eget dui. Etiam rhoncus. Maecenas tempus, tellus eget condimentum rhoncus, sem quam semper libero, sit amet adipiscing sem neque sed ipsum. Nam quam nunc, blandit vel, luctus pulvinar, hendrerit id, lorem. Maecenas nec odio et ante tincidunt tempus. Donec vitae sapien ut libero venenatis faucibus. Nullam quis ante. Etiam sit amet orci eget eros faucibus tincidunt. Duis leo. Sed fringilla mauris sit amet nibh. Donec sodales sagittis magna. Sed consequat, leo eget bibendum sodales, augue velit cursus nunc")

        self.assertIs(len(blog_post.summary) == 100, True)
```

Extend your tests with one more.
```python
    # Test 2. Return if the given object was published recently
    def test_blog_published_recently(self):
        # 30 days in the future = Not published yet.
        future_time = timezone.now() + datetime.timedelta(days=30)
        future_post = Blog(title="Test post", pub_date=future_time, body="short body")
        self.assertIs(future_post.was_published_rcently(), False)
        # Does it work ?

        # hint: FIX ME :)
```

Even more tests.

```python
...
from datetime import datetime

    def test_was_published_recently_with_old_post(self):
        """
        was_published_recently() returns False for blog posts whose pub_date
        is older than 1 day.
        """
        time = timezone.now() - datetime.timedelta(days=1, seconds=1)
        old_post = Blog(pub_date=time)
        self.assertIs(old_post.was_published_recently(), False)

    def test_was_published_recently_with_recent_post(self):
        """
        was_published_recently() returns True for blog posts whose pub_date
        is within the last day.
        """
        time = timezone.now() - datetime.timedelta(hours=23, minutes=59, seconds=59)
        recent_post = Blog(pub_date=time)
        self.assertIs(recent_post.was_published_recently(), True)
```

```python
# Your turn to implement some tests for the comments. Use 10-15 minutes on defining your tests. 

# You won't have to write the test! but at least make empty test functions.  
```
## 5. Creating a pull request for your new feature

Once your feature is completed it's time to merge it onto our QA branch (develop) for testing. 

These steps are straight forward.

1. Commit your changes
  - `git add .`
  - `git status` check that no unwanted files have been staged.
  - `git commit -m "<YOUR MESSAGE>"`
  - `git push -u origin feature/your_branch`
2. Check your feature on [GitHub](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website)
3. Create a pull request from `feature/your_branch` -> `develop`
  - Mark a person to review your PR, this is also considered good practice when working in a team with Git.

---
## 6. Summary

**Congratulations!** You have now created your first module in our project. 

You now know the following things:
- How to create a Django module
- How URL routing works
- How you define models
- How to refer these models in our views
- How to write Django Syntax on your HTML pages 
- How to register each model on the admin page
- How to test your modules

---

### End note: 
Please feel free to implement this model with more features. Style it with your own styles. Maybe fancy javascript animations?


```ASCII
  _                                                              
 | \  _. _|_  _. _|_  _  |  ._   _  |  _   _   _  ._ ._   _.     
 |_/ (_|  |_ (_|  |_ (/_ |< | | (_) | (_) (_| (/_ |  | | (_|     
              O                            _|                  _ 
    o  _|    / \  |_   _     /\  |   _.  _|  _  ._ _  o   ._ _|_ 
 \/ | (_|   /---\ |_) (_)   /--\ |< (_| (_| (/_ | | | |   |   |  
                                      Jimmy Fagerholm 24-11-2020
```