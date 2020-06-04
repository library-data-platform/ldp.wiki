[Tableau Desktop](https://www.tableau.com/products/desktop) is believed to be compatible with LDP.

### Connecting

* Start Tableau Desktop
* From Connect… To a Server… More… select PostgreSQL
* Input connection details

### Executing Custom SQL

* Select “New Custom SQL” from sidebar
* Paste in single SQL statement, but do not include trailing “;”
  * Tableau is unable to create a view, even a temporary one, but it can read from an existing view

Note: It is possible to join custom SQL to other existing tables in the database, which might be necessary if you can’t accomplish everything in a single SQL statement

See also: [Tableau documentation on custom SQL](https://onlinehelp.tableau.com/current/pro/desktop/en-us/customsql.htm)
