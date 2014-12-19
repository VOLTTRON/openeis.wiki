# Motivations for using PostgreSQL
The primary motivation for using PostgreSQL over the built-in Sqlite3 is a marked performance improvement. Limitations in Sqlite prevent it from performing as optimally as PostgreSQL. OpenEIS has been extensively tested against both PostgreSQL and Sqlite3. It is therefore recommended that PostgreSQL be used in production environments.

## Limitations of Sqlite3
By default, OpenEIS uses Sqlite3 for the database engine to ease initial installation and testing. While Sqlite provides full functionality, its simplicity of design and embedded nature result in performance issues under certain conditions. One of the main issues, with regard to OpenEIS, is the Django ORM's handling of dates when working with Sqlite. Some issues are corrected by OpenEIS using a thin wrapper around Django's Sqlite database engine. There are, however, two big issues which cannot be overcome: lack of a true date/time type and no support for access by multiple processes.

### Dates and times stored as strings
Sqlite stores dates/times as strings requiring them to be parsed to datetime/date/time objects each time they are read from the database. This is a slow operation and greatly impacts performance.

### Multi-process access
The lack of support for multiple processes to simultaneously access a Sqlite database is currently a limitation to running multiple applications or data ingests in the background. Instead, they must run in a thread within the same process and, due to the Global Interpreter Lock (GIL), the responsiveness of the web interface may suffer when the workload is high. A future release may require PostgreSQL so that jobs may be truly executed in parallel using a framework like Celery.

# Prepare PostgreSQL for use with OpenEIS

## Installing PostgreSQL
On Debian and Ubuntu-based systems:

    $ sudo apt-get install postgresql

On Arch Linux:

    $ sudo pacman -S postgresql
    $ sudo systemctl start postgresql
    $ sudo systemctl enable postgresql  # if you want it to start at boot

On Windows:

Download and run the appropriate Windows installer from EnterpriseDB's [download site](http://www.enterprisedb.com/products-services-training/pgdownload#windows).

## Create database and user
On Linux and other Unix-like systems:

    $ sudo -u postgres createuser --no-createdb --no-createrole --no-superuser --no-password $USER
    $ sudo -u postgres createdb --owner $USER openeis

On Windows:

    TODO: add instructions

## Install Django dependencies
The following commands must be run from the OpenEIS working directory.

On Linux and other Unix-like systems:

    $ env/bin/pip install psycopg2

On Windows:

    TODO: add instructions

## Configure OpenEIS
Create and edit the file `$USER/.openeis/settings.py` to include the following:

    from openeis.server.settings import *
    
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'NAME': 'openeis',
        }
    }

## Synchronize the database
The following commands must be run from the OpenEIS working directory.

On Linux and other Unix-like systems:

    $ env/bin/openeis syncdb

On Windows:

    > env\Scripts\openeis syncdb