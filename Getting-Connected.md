## Connecting with an ODBC DSN

As with other SQLAlchemy dialects that use ODBC, connecting via a DSN is the preferred method. Create the DSN and then refer to it in your connection URI like so:

```python
from sqlalchemy import create_engine
engine = create_engine("sybase+pyodbc://scott:tiger@your_dsn")
```

## Using a Hostname Connection

You can use a classic "hostname connection", but you *must* specify the name of the ODBC driver using the `driver=` keyword (note that `driver=` is lowercase):

```python
connection_uri = (
    "sybase+pyodbc://scott:tiger@myhost:port/databasename?driver=FreeTDS+ODBC+driver"
)
engine = create_engine(connection_uri)
```

## Connecting with an ODBC connection string

You can supply a typical ODBC connection string to create a "DSN-less" connection like so:

```python
import urllib
from sqlalchemy import create_engine
connection_string = (
    'DRIVER=FreeTDS ODBC driver;'
    'SERVER=192.168.0.191;'
    'UID=scott;PWD=tiger;'
    'DATABASE=mydatabase;'
)
connection_uri = f"sybase+pyodbc:///?odbc_connect={urllib.parse.quote_plus(connection_string)}"
engine = create_engine(connection_uri)
```