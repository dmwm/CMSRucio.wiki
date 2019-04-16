
If you want to experiment with your own instance of Rucio Oracle 
database,  you can use general purpose database service provided by CERN 
IT-DB:

https://cern.service-now.com/service-portal/service-element.do?name=general-purpose-db

Here is a direct link to the instructions how to request  the account 
(need to be approved by DBA):

https://cern.service-now.com/service-portal/article.do?n=KB0000829

You will likely want either DEVDB11 or DEVDB12 database.

Once you get the account  and reset the password, you can put them in 
the corresponding sections of your rucio.cfg ( [database] ) and 
alembic.ini ([bootstrap]) on your rucio server and then run

/usr/rucio/tools/bootstrap.py  to create both root account and schema,

/usr/rucio/tools/reset_database.py   to initialize or reset the schema.

##  To see your current usage:

connect to <account>@DEVDB12 and issue the SQL command:
   
"select * from user_ts_quotas;"

If you do need more space, contact oracle.support@cern.ch to request an increase of your quota specifying the account, database (DEVDB12) and tablespace concerned with an explanation and estimate of your usage for the next one to three years.

## To see Oracle sessions running in your instance

login to https://session-manager.web.cern.ch/ with your account/password and database  

ATLAS database monitoring provides similar information in one page : https://atlas-service-dbmonitor.web.cern.ch/atlas-service-dbmonitor/dashboard/show_sessions.php?user=ATLAS_RUCIO_W&db=ADCR  

## Hint to avoid running full on the devdb* instances at CERN
from Martin:

Devdb keeps automatic backups of the operations, thus when you initialize/delete the DB a lot (such in tests) the space gets full very quickly.

I added a script https://github.com/rucio/rucio/blob/master/tools/purge_bin.py which purges the entire database including the backups. If you do these re-installs a lot I can recommend using this script :-)

## Oracle extensions

on top of the Oracles database schema, Rucio defines triggers and stored procedures for automated execution of certain tasks. 
The [code](https://github.com/rucio/rucio/tree/master/etc/sql/oracle) was originally written by Gancho Dimitrov for Atlas.  See [his talk](https://indico.cern.ch/event/773489/contributions/3316721/) at 2nd Rucio Community WS. 
In CMS Rucio instance we define a subset of generic triggers, some of which are temporarily disabled to allow the reuse of the dids during PhEDEx-to-Rucio catalog synchronization.
  
### List of existing triggers and their status in cms_rucio_dev_admin.int2r: 
<pre>
SQL> select trigger_name, status from user_triggers;

TRIGGER_NAME		       STATUS
------------------------------ --------
ACCOUNT_AVOID_UPDATE_DELETE    ENABLED
CHECK_DID_UNIQUENESS	       DISABLED
MIGRATE_DELETED_DID	       DISABLED
SCOPE_AVOID_UPDATE_DELETE      ENABLED

SQL> 
</pre>


## References 

* Oracle 11g documentation on triggers and procedures:
   * https://docs.oracle.com/cd/B28359_01/appdev.111/b28843/tdddg_procedures.htm
   * https://docs.oracle.com/cd/B28359_01/server.111/b28318/triggers.htm#CNCPT017