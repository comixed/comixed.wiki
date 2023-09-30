# Overview

This page describes the process for backing and restoring the embedded database for a ComiXed server.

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