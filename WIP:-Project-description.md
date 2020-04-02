# Datateknologerna vid Åbo Akademi rf - DaTe 2.0

> Jimmy Fagerholm  
  2020-04-02


## Purpose of this document  

The purpose of this document is to give the reader a brief introduction how our website is setup and how to maintain it. this is by no mean a strict rules and should be modified to match our preferences. 

## How to access repository and limitations  

The project repository should be open source, meaning that the repository should be available for anyone to watch. 
There are three main git branches that our maintainers will be maintaining, Datörerna. 

### Develop  

The development branch, this branch does not have any limitations and everyone with access to the repository should have read and write access to this branch.
### QA  

The Quality assurance branch. This is a protected branch and needs at least one peer reviewer to accept the changed before they can be merged into this branch. You are not able to commit directly to this branch; all commits must be made to a non-protected branch and submitted via a pull request.

The QA branch should be up-to-date with https://QA.datateknologerna.org where we test our changed before any changed go to our production server.
### Production  

This is our production branch; this branch should match our production version. This is also a protected branch and each commit needs to come through a pull request. A pull request needs at least one accepted review before it can be merged. 
Production version is located at https://www.datateknologerna.org

## How to access server  

The project runs inside Docker. We have one container for the Django app itself, one Redis container for handling websockets, one Postgress container and one volume where the database is stored.

The project can be located at `var/www/date-website`.  
The website is served with nginx and the nginx configurations can be found at /etc/nginx/sites-available/date` with a symbolic link to `/etc/nginx/sites-enabled/date`.  

Once inside the project root directory enable the project variables with `source project.env`.
Run with default commands `date-stop` and `date-start` 

date-start will start the project in detached mode, follow the logs by issuing `date-log`. 
