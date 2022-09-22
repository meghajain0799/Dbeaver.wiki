There are several ways to configure a oracle database connection and here we will be looking at the Oracle db connection setup using JDBC driver.

For connecting to Oracle db in Dbeaver the below prerequisites should be well in place:

1. Oracle Instant Client must be installed and should be of same version as of JDBC Driver used in DBeaver i.e. 12.2.0.1.

2. After successfully downloading the above client, in Dbeaver-> click Database-> Driver Manager-> search for Oracle driver-> edit -> scroll to libraries-> add file-> browse the path as shown in below picture. It will setup the oracle driver for you and it can be used without internet also.

![image](https://user-images.githubusercontent.com/54746218/191756173-8d75eba0-eeba-46f0-9101-8ca38b2c54dc.png)

3. Make sure in above picture if we click on Find Class it should show “oracle.jdbc.OracleDriver” as a class to select.

Now the Dbeaver is all setup to use Oracle db.

4. For new Oracle connection, click Database-> New database connection-> select Oracle-> and fill in all the required details.