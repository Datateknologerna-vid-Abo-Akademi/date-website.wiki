# Welcome to the date-website wiki!

## General information

In order to run the application locally, you need Docker. The instruction to run the project locally can be found in the README.md-file in the Github repo.

## Dependencies

### Modules

The updated list of dependent modules are found [here](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/requirements.txt)

There are a couple of ways to add a new depency, but keep in mind that they may cause unnecessary bloat. 

1. You may add them manually to `requirements.txt`
2. You can use [virtualenv](https://virtualenv.pypa.io/en/latest/) to avoid installing the modules globally and freeze the installed packages to a `requirements.txt`-file

### Server

In production-mode, in other words `DEVELOP=False`, Django *can not* serve static files. These include the files defined by `STATICFILES_DIRS`, `MEDIA_ROOT` and `STATIC_ROOT` which are found in the [settings file](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/date/settings.py#L164)

This problem can be solved by either serving the static files through Nginx at the address defined by `STATIC_URL` and for media at `MEDIA_URL`. Another option is to use an third party module to connect to a external file server, such as [Amazon S3](https://aws.amazon.com/s3/)

