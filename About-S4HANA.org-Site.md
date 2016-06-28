Based on the [SAP PAM (Product Availability Matrix)](https://support.sap.com/release-upgrade-maintenance/pam.html), there will be no ERP EhP9. 

After SAP ERP EhP8, all ERP Systems will be upgraded to [SAP S/4HANA](https://en.wikipedia.org/wiki/SAP_S/4HANA) on promise version.

This means after ERP EhP8, 
* SAP ERP will support only one (1) Database, SAP HANA
 * No support for Oracle Database anymore
 * No support for IBM DB2 Database anymore
 * No support for Microsoft SQL Server Database anymore
* SAP will redesign / simplify the database table designs in order to make full use of HANA capability
 * The new data model will not work on any database other than HANA

So,
* There will be a long way to have most of existing customers move to S4HANA (and drop Oracle)

And finally, we decide to have 2 separate web sites for the analytics:
* https://www.sapdatasheet.org and its affiliate sites for SAP ERP EhP8 and bellow
* https://www.s4hana.org site for SAP S4HANA 1511 and above

PAM for ERP EhP8 (as of June 2016):
![PAM ERP EhP8](https://raw.githubusercontent.com/sapdatasheet/s4hana/master/wiki/image/PAM-ERP-Ehp8.png)

PAM for S/4HANA 1511 on promise (as of June 2016)
![PAM S/4HANA 1511](https://raw.githubusercontent.com/sapdatasheet/s4hana/master/wiki/image/PAM-S4HANA-1511.png)
