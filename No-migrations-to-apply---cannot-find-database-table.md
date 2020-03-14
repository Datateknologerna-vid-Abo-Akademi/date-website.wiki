## Problem

The app starts as normal but when you try to access the webpage the page loads in an error.

## Fix

First, check that all the database contains all the tables required (matching each model.py file).

then, if any table doesn't exist or a table doesn't contain the right columns. Do the following:

    `date-makemigrations` and  
    `date-migrate`.

If this results in 
> Running migrations: No migrations to apply.  

You might have to unapply Django migrations:  
**Caution**: this might remove content from your database.  
**fake** will fake the changes in your database, so this should not alter your tables.  


In your project root run:  
`docker-compose run web python /code/manage.py migrate --fake APPNAME zero` 
 
after faking the "unapplying migrations" run:  
`docker-compose run web python /code/manage.py migrate APPNAME`


IF YOU FIND ANY OTHER SOLUTION PLEASE ADD THEM TO THIS PAGE.