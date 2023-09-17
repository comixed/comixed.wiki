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

It is **strongly** recommended (and for major releases required) that, when installing a new version of the, you first run **dbbackup** on the old version. 

The backup file should then be copied to a different location.

After installing the new version, and prior to launching it, the existing database should be **deleted**. Then, using the new **dbrestore** tool, the backup file is used to restore the database. This process **also** upgrades the database itself to the current version embedded in the ComiXed. 

Not doing this can result in a corrupted database.

So, to simplify this into a recipe, you need to:
1. Close your running instance of ComiXed.
1. Run **dbbackup** in the currently installed version.
1. Copy the database archive file to a safe location.
1. Install the new version of ComiXed.
1. Delete your old database's files (NOT THE BACKUP).
1. Copy the database archive file to the new installation directory.
1. Run **dbrestore** in the newly installed version.
1. Start ComiXed.

You should see the new version running with your old data.

## Recovering The Previous Version

If this migration files, you can always restore your old version of ComiXed and use the **dbrestore** from that version to recreate your database.