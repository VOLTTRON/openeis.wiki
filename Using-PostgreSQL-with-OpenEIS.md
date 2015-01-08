# Motivations for using PostgreSQL
The primary motivation for using PostgreSQL, over the built-in Sqlite3, is a marked performance improvement. Limitations in Sqlite prevent it from performing as optimally as PostgreSQL. OpenEIS has been extensively tested against both PostgreSQL and Sqlite3. It is therefore recommended that PostgreSQL be used in production environments.

## Limitations of Sqlite3
By default, OpenEIS uses Sqlite3 for the database engine to ease initial installation and testing. While Sqlite provides full functionality, its simplicity of design and embedded nature result in performance issues under certain conditions. One of the main issues, with regard to OpenEIS, is the Django ORM's handling of dates when working with Sqlite. Some of these issues are corrected by using a thin wrapper around Django's Sqlite database engine. There are, however, two big issues which cannot be overcome: lack of a true date/time type and no support for access by multiple processes.

### Dates and times stored as strings
Sqlite stores dates/times as strings requiring them to be parsed to datetime/date/time objects whenever they are read from the database. This is a slow operation and greatly impacts performance.

### Multi-process access
The lack of support for multiple processes to simultaneously access a Sqlite database is currently a limitation to running multiple applications or data ingests in the background. Instead, they must run in a thread within the same process and, due to the Global Interpreter Lock (GIL), the responsiveness of the web interface may suffer when the workload is high. A future release may require PostgreSQL so that jobs may be truly executed in parallel using a framework like Celery. Currently, both databases use the threaded model.

# Prepare PostgreSQL for use with OpenEIS

Follow the steps below to install PostgreSQL and configure it and OpenEIS. This guide assumes that OpenEIS is already installed in on the system either via cloning and bootstrapping or via an installer. The root of the install location is referred to in this document as the "OpenEIS working directory."

## 1. Install PostgreSQL
OpenEIS has been thouroghly tested against PostgreSQL 9.3, however, it will likely work against any version 9 installation.

**On Debian and Ubuntu-based systems:**

    $ sudo apt-get install postgresql

**On Arch Linux:**

    $ sudo pacman -S postgresql
    $ sudo systemctl start postgresql
    $ sudo systemctl enable postgresql  # to start automatically at boot

**On Windows:**

Download and run the appropriate Windows installer from EnterpriseDB's [download site](http://www.enterprisedb.com/products-services-training/pgdownload#windows). Choose a secure password for the postgres database user and enter it when prompted during install, remembering it for use in the next step (and to use for maintenance at a later date). Also make note of the data directory.

Next, the database configuration file `pg_hba.conf` must be modified to allow SSPI authentication. This file is found in the data directory created on install, typically `C:\Program Files\PostgreSQL\VERSION\data` where `VERSION` is PostgreSQL's numeric version (i.e. 9.3). Open `pg_hba.conf` with a text editor, scroll to the bottom of the file, and change these lines:

    # TYPE  DATABASE        USER            ADDRESS                 METHOD
    
    # IPv4 local connections:
    host    all             all             127.0.0.1/32            md5
    # IPv6 local connections:
    host    all             all             ::1/128                 md5

to

    # TYPE  DATABASE        USER            ADDRESS                 METHOD
    
    # IPv4 local connections:
    host    all             postgres        127.0.0.1/32            md5
    host    all             all             127.0.0.1/32            sspi
    # IPv6 local connections:
    host    all             postgres        ::1/128                 md5
    host    all             all             ::1/128                 sspi

Finally, save the configuration file and restart PostgreSQL using the following procedure:

1. Click *Start* or press the *Windows* key to open the run dialog
2. Type `mmc.exe services.msc` in the run dialog and press the *Enter* key
3. Find *postgresql* (or similar entry) in the services list and select it
4. Click *Restart* in the panel, toolbar, or context menu

## 2. Create database and user
**On Linux and other Unix-like systems:**

    $ sudo -u postgres createuser --no-createdb --no-createrole --no-superuser $USER
    $ sudo -u postgres createdb --owner $USER openeis

**On Windows:**

Open an administrator command console:

1. Click *Start* or press the *Windows* key to open the run dialog
2. Type `cmd.exe` in the run dialog
3. While simultaneously holding down the *Control* and *Shift* keys, press the *Enter* Key (*Ctrl+Shift+Enter*).
4. Click the *Yes* button if the User Account Control dialog is presented.

Now change (`cd`) to the OpenEIS working directory and execute the following commands, entering the password used in the previous step when prompted:

    > createuser.exe --username postgres --no-createdb --no-createrole --no-superuser %USERNAME%
    > createdb.exe --username postgres --owner %USERNAME% openeis

If the PostgreSQL commands are not found, you will need to add the full path of the PostgreSQL `bin` directory to the PATH environment variable or prefix the commands with their full paths. The `bin` directory is typically found at `C:\Program Files\PostgreSQL\VERSION\bin` where VERSION PostgreSQL's numeric version (i.e. 9.3).

## 3. Install Django dependencies
The following commands must be run from the OpenEIS working directory.

**On Linux and other Unix-like systems:**

    $ env/bin/pip install psycopg2

**On Windows:**

Download the Windows installer for psycopg2 from its [download site](http://www.stickpeople.com/projects/python/win-psycopg/) and save it. Make sure that the installer you download matches the PostgreSQL version downloaded in step one above. Then install the package into the virtual environment using the following command from the OpenEIS working directory, replacing `PATH_TO_INSTALLER` with the path to the downloaded file:

    > env\Scripts\easy_install.exe PATH_TO_INSTALLER

## 4. Configure OpenEIS
Create and/or edit the file `.openeis/settings.py` in the users home directory (i.e. /home/user/.openeis/settings.py or C:\Users\user\.openeis\settings.py) or in the OpenEIS working directory to include the following:

    from openeis.server.settings import *
    
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            #'HOST': 'localhost',  # Uncomment on Windows
            'NAME': 'openeis',
        }
    }

**On Windows Only:**
Remove the first comment marker before the `'HOST'` key.

If your OpenEIS instance was installed using the OpenEIS Windows installer, the first import line must be changed to:

    from openeis.local.settings import *

## 5. Synchronize the database
The following commands must be run from the OpenEIS working directory.

**On Linux and other Unix-like systems:**

    $ env/bin/openeis syncdb

**On Windows:**

    > env\Scripts\openeis.exe syncdb

If the syncdb command didn't ask to create a superuser, then the database settings were not properly configured and the steps above should be reviewed to correct the problem.

# Conclusion
The setup above is useful for a single user using the openeis database on a shared PostgreSQL installation. If multiple users share the PostgreSQL installation, other steps must be taken, such as creating distinct databases for each user or have each user run their own instance of PostgreSQL. These are advanced configuration topics and are outside the scope of this document. For more information, please refer to the [Django](https://docs.djangoproject.com/en/1.6/) and [PostgreSQL](http://www.postgresql.org/docs/) documentation.