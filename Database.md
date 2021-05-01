> Version 0.1.21121.2 \
> Created by [famaniel](https://github.com/famaniel) \
> Last modified by [famaniel](https://github.com/famaniel)

## Creating and updating a database

The underlying database management system is [SQLite](https://sqlite.org/index.html).
In order to automate as much of the development process as possible, the
projects allows a simple way to create, initialize and update the database,
using [Flask](https://flask.palletsprojects.com/en/1.1.x/).
Flask offers a very simple way of initializing a database, by defining and calling
an init command. The command is called from the command line. To make things easier, and
provide all necessary parameters, the project comes with a simple script that calls the
init command. It can be called from the command line by running the script ```flask_init```.

```bash
cd the-godparent
./flask_init
```

The script will call flasks own ```init``` command, which will perform the following tasks:

- Check if a database exists, and create it if necessary.
- Create a table called version, if not exists.
- Look inside the ```src/database/schema``` folder and execute all update scripts, that haven't been
  executed yet, in order.

This way, everytime ```flask_init``` is called, all changes on the database, since the last
call of the command, are applied.

### How to create an init script

Init scripts, which will be executed when ```flask_init``` is called, are created in the
```src/database/schema``` folder. The file must start with a version number of a the
following form:

```yyyy-ddd-nn```

Here, *yyyy* is the year with four digits, *ddd* is the number of the current day in the year,
e.g *032* for 1st February. The last two digits *nn* are a number that starts with 1, and will
be counted up with every consecutive check in. This version number is stored in the database,
so on following calls, only those scripts that weren't already executed are created.

This system allows agile development of the project, without having to recreate the entire database.
It also allows for major changes in the setup of already running installations.

The script can contain any valid SQLite code. To show in informational message, when the script is run,
insert a comment that begins with the word *-- INFO:* anywhere in your script.

```SQL
-- INFO: My personal comment
```

Everything after the word *INFO:* will be printed on screen when the script runs.

## Embedded Sql

Interaction with the database is a core element of any web-app.
Usually, the SQL-code is passed in form of a string. This often leads to
unreadable code, and SQL-Queries that are hard to test. 

The class ~~~embeddedsql.Reader~~~ allows to access SQL data from a file. 
To do this, the class is initialised with a namespace (default is 'database/sql').

The class has a @property for every sql file in that namespace. This allows
accessesing the SQL code via a property, and parse any parameters to it with the
~~~format()~~~ function.

For example, a file ~~~get_person_name.sql~~~ reads the first an last name of a
person.

```SQL
DECLARE @person_id INTEGER = {};

SELECT
     [first_name]
    ,[last_name]
FROM
    [Person]
WHERE
    [person_id] = @person_id
```

The reader class contains a property for that

```python

# Defines an SQL reader that will read sql commands from a resource.
# This makes sure python and SQL code stay separated.
class Reader():
    def __init__(self, namespace='database/sql'):
        """! Creates a new Reader
        @param namespace The namespace to use. Default is 'sql'        
        """
        self._namespace = namespace

    def __get_caller_name(self):
        """! Retruns the name of the calling function
        @return Name of the caller.
        """
        return sys._getframe(1).f_code.co_name

    def __get_resource(self, name):
        """! Returns a resource
        @param name Name of the sql resource to find.
        @return The sql string, when the resource was found.
        """
        with current_app.open_resource(f"{self._namespace}/{name}.sql") as f:
            return f.read().decode('utf8')

    @property
    def get_person_name(self):
        return self.__get_resource(self.__get_caller_name())
```

The SQL code can be accessed in any part of the code:

```python
from database import embeddedsql

sql = embeddedsql.Reader()

# ...
 
# retrieves the data from Person for the row with id 123
name = db.execute(sql.get_person_name).format(123)
```


