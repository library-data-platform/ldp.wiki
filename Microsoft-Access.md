LDP is believed to be compatible with [Microsoft Access](http://office.microsoft.com/access).

## Installing PostgreSQL drivers

First, make sure your Windows machine has the right driver to connect to a PostgreSQL database. This is an ODBC driver that is tailored to PostgreSQL, and PostgreSQL shares ODBC drivers that can be installed a variety of ways.

1. It is recommended to use the MSI (Microsoft Installer) version of the ODBC driver installer.
2. On this page, scroll all the way down to find the latest versions of the driver.
3. For each PostgreSQL version (e.g., 12.0.0), you'll see three files: a plain .zip file, then one that ends with x86 and another that ends with x64.  The plain .zip contains a .exe file, but using this file doesn't seem to work well.  It is recommended to use the x64 file if you have a 64-bit Windows machine and the x86 file if you have a 32-bit Windows machine.
4. If you don't know if you have 32-bit or 64-bit Windows, go to your Windows settings and look for "About this PC".  You should see something like "System type", which should say 32-bit or 64-bit.  Most machines these days are 64-bit.
5. Download the right .zip file, then extract the contents to get to the .msi file
6. Run the .msi file to install the drivers

## Setup for MS Access 2016

1. Set up new ODBC data source in Windows:

* Navigate to Control Panel\All Control Panel Items\Administrative Tools
* Select the appropriate “ODBC Data Sources” link (32 or 64-bit)

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_2016_1.png)

* Click “Add”
* Choose “PostgreSQL Unicode...”

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_2016_2.png)

* Enter connection details and test connect. If connect is good, click “Save”
* **Note: Ensure that SSL Mode is set to "require"**

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_2016_3.png)

2. Open Access

* Create a new “Blank desktop database”
* Close the empty table that has been created by default.
* Click “External Data” in the top menu
* Click “ODBC Database”
* Choose “Link to the data source by creating a linked table” and click “OK”

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_2016_4.png)

* In the “Select Data Source” window that opens, click the second tab found at the top of the window (“Machine Data Source”). This will give you access to the system-level ODBC connection you created earlier.
* Choose the appropriate connection.
* Click "OK"

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_2016_5.png)

* In the next window that opens, click the “Select All” button on the right, click the “Save password” box so that it is checked, and click the “OK” button.
* A series of dialog boxes will open that tell you the remembered password will not be encrypted within the file. Click “Save Password” in each window.

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_2016_6.png)

You should now be connected to the Data Warehouse and can create queries.

## Setup for MS Access 2019

### Creating an MS Access file and setting up the connection

1. Open Access
2. Create a new “Blank desktop database”
3. Close the empty table that has been created by default.
4. Click “External Data” in the top menu
5. Under "New Data Source," expand "From Other Sources," then click “ODBC Database”
6. Choose “Link to the data source by creating a linked table” and click “OK”
7. In the “Select Data Source” window that opens, click the second tab found at the top of the window (“Machine Data Source”).
8. Click "New..." to set up a new connection to the LDP public instance*
9. Select "User Data Source"
10. In the list of drivers that pops up, scroll down until you see the PostgreSQL drivers. Choose “PostgreSQL Unicode”. Click "Next >".
11. Click "Finish."
12. In the window that opens, enter the connection details from above, using the "host" information for the "Server" field. For Description, give the connection a name.
13. Click "Test." If the connection is successful, click “Save.”
14. In the next window that opens, click the “Select All” button on the right, click the “Save password” box so that it is checked, and click the “OK” button. (Note: if you choose to save the password, you may have to confirm this choice for every linked table.)

Note: these instructions work for MS Access 2019. If they do not work for previous versions of MS Access, the MS Access 2016 instructions (see above) might work. In that version, you need to use the Windows ODBC administrator to set up the data connection outside of MS Access. I had trouble when I used the 64-bit version of the ODBC administrator to set up the data connection, so if you get an error with 64-bit, you might want to try the 32-bit version of the ODBC administrator.

## Running Pre-fab LDP Queries (from GitHub Repository)

As with many integrated library systems (ILS) of the past, Microsoft Access can be used as your front-end SQL query-writing utility for FOLIO’s Library Data Platform (LDP). When building one’s own queries in Access, interactions with the LDP should conform to one’s previous experiences with other ILS.

However, when taking advantage of the GitHub repository for pre-fab LDP queries, a slightly different pass-through query procedure will be necessary. This guide will walk you through that process for a machine running Windows 10.

### Through Select Your Query

* Navigate to the LDP query repository on GitHub: https://github.com/folio-org/ldp-analytics
* Click on the “sql” folder link

![](https://raw.githubusercontent.com/wiki/folio-org/ldp/images/microsoft_access_queries_1.png)

