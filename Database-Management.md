# Overview

This page describes the process for dealing with issues regarding the database, including backing up and restoring the embedded database for a ComiXed server.

# Backup And Restore

There are two scripts included (as of **v1.6**) with the release bundle:

 * **dbbackup.sh**, **dbbackup.bat** - creates a backup of the existing database
 * **dbrestore.sh**, **dbrestore.bat** - restores a backup, recreating the existing file

**NOTE:** The operations cannot be performed while the server is running.


## Backing Up The Database

When the database is backed up it creates a new file is created named **comixed-backup-$VERSION.zip**. Any existing file of that name is overwritten.


## Restoring The Database

To restore a previously backed up database, you will need to specify the filename (see above). This will **not** overwrite any existing database; i.e., if the target database file already exists, then the command will exit with an error.


# Migration Between Releases

Please consult the **UPGRADING.md** file in your **existing installation** for details on how to migrate between releases.


# Deleting Failed Imports

There are, unfortunately, times when an issue regarding the database occurs and incomplete imports need to be removed. 

To delete any comic entries that have failed to import properly, the following SQL can be executed.

```
delete from pages where comicbookid in (select comicbookid from comicdetails where comicstate = 'UNPROCESSED');
delete from comicmetadatasources where comicbookid in (select comicbookid from comicdetails where comicstate = 'UNPROCESSED');
delete from comicmetadatasources where comicbookid in (select comicbookid from comicdetails where comicstate = 'UNPROCESSED');
delete from comictags where comicdetailid in (select id from comicdetails where comicstate = 'UNPROCESSED');
delete from comicdetails where comicstate = 'UNPROCESSED';
delete from comicbooks where id not in (select comicbookid from comicdetails);
```