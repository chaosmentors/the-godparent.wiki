> Version 0.1.21101.1 \
> Created by [famaniel](https://github.com/famaniel) \
> Last modified by [famaniel](https://github.com/famaniel)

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


