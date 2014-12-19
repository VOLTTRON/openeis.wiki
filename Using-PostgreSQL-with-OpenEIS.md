# Motivations for using PostgreSQL
The primary motivation for using PostgreSQL over the built-in Sqlite3 is a marked performance improvement. Limitations in Sqlite prevent it from performing as optimally as PostgreSQL. OpenEIS has been extensively tested against both PostgreSQL and Sqlite3. It is therefore recommended that PostgreSQL be used in production environments.

## Limitations of Sqlite3
By default, OpenEIS uses Sqlite3 for the database engine to ease initial installation and testing. While Sqlite provides full functionality, its simplicity of design and embedded nature result in performance issues under certain conditions. One of the main issues, with regard to OpenEIS, is the Django ORM's handling of dates when working with Sqlite. Some issues are corrected by OpenEIS using a thin wrapper around Django's Sqlite database engine. There are, however, two big issues which cannot be overcome: lack of a true date/time type and no support for access by multiple processes.

### Dates and times stored as strings
Sqlite stores dates/times as strings requiring them to be parsed to datetime/date/time objects each time they are read from the database. This is a slow operation and greatly impacts performance.

### Multi-process access
The lack of support for multiple processes to simultaneously access a Sqlite database is currently a limitation to running multiple applications or data ingests in the background. Instead, they must run in a thread within the same process and, due to the Global Interpreter Lock (GIL), the responsiveness of the web interface may suffer when the workload is high. A future release may require PostgreSQL so that jobs may be truly executed in parallel using a framework like Celery.
