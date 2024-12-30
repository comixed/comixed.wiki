# Overview

This page contains fixes for common errors that have occurred with users of the ComiXed project.

## Batch Processes
### Batch Processes Blocking Startup

If the server fails to start due to batch job issues, then the batch processes need to be purged from the database. To accomplish this, execute the following commands in the database:

```
DROP TABLE  IF EXISTS BATCH_STEP_EXECUTION_CONTEXT;
DROP TABLE  IF EXISTS BATCH_JOB_EXECUTION_CONTEXT;
DROP TABLE  IF EXISTS BATCH_STEP_EXECUTION;
DROP TABLE  IF EXISTS BATCH_JOB_EXECUTION_PARAMS;
DROP TABLE  IF EXISTS BATCH_JOB_EXECUTION;
DROP TABLE  IF EXISTS BATCH_JOB_INSTANCE;
```