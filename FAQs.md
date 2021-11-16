# Database
## MySQL
### Encoding error when importing comics.

#### Description
The server throws an exception similar to the following during the import process:

```
Caused by: java.sql.SQLException: Incorrect string value: '\xEF\xBF\xBD\xEF\xBF\xBD...' for column 'Name' at row 1
```

This issue occurs when your database is not configured to handle UTF8 characters properly.

#### Solution
Shut down your server and run the following SQL script in the schema used by ComiXed:
```
ALTER TABLE Comics MODIFY COLUMN Filename varchar(1024) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci NOT NULL;
ALTER TABLE Comics MODIFY COLUMN Publisher varchar(128) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL;
ALTER TABLE Comics MODIFY COLUMN Series varchar(128) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL;
ALTER TABLE Comics MODIFY COLUMN Title longtext CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL;
ALTER TABLE Comics MODIFY COLUMN Notes longtext CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci;
ALTER TABLE Comics MODIFY COLUMN Description longtext CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci;
ALTER TABLE Credits MODIFY COLUMN Name varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL;
ALTER TABLE CharacterTags MODIFY COLUMN Name varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL;
ALTER TABLE LocationTags MODIFY COLUMN Name varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL;
ALTER TABLE StoryTags MODIFY COLUMN Name varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL;
ALTER TABLE TeamTags MODIFY COLUMN Name varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL;

```
Restart your server