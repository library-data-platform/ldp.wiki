LDP is believed to be compatible with [Microsoft Access](http://office.microsoft.com/access).

## Installation notes

* [Installing a PostgreSQL ODBC driver](https://github.com/folio-org/ldp/wiki/Microsoft-Access-PostgreSQL-driver)
* [Connecting with Access 2016](https://github.com/folio-org/ldp/wiki/Microsoft-Access-2016)
* [Connecting with Access 2019](https://github.com/folio-org/ldp/wiki/Microsoft-Access-2019)

## Using Access Pass-Through

* In the Access top menu, click “create” , then “query design”, close the “show table” window that pops up, and then click the “pass-through” button in the top menu (you are now in the query “design” menu)
* Once you have clicked the “pass-through” button, Access now knows that you will be running a pass-through query. Here you are running SQL code directly on the database server.
* Paste the SQL script you copies from GitHub into the query window
* Click “Run” in the top left corner of your screen

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_passthrough_1.png)

Popup Window:

* Once you click “run” to execute the pass-through query, Access will ask you to identify the data source you’re querying.
* Click the “Machine Data Source” tab to access the ODBC data source you set up earlier. Click on that data source and then the “OK” button.

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_passthrough_2.png)

Next Screen:

* Your query will run and the results should display in the query window

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_passthrough_3.png)
