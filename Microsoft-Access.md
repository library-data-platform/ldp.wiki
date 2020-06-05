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

