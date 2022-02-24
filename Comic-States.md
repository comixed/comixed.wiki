# Overview

This page describes the state changes for comics as events occur.

```mermaid
stateDiagram-v2
   [*] --> ADDED: comic objected created
   ADDED --> UNPROCESSED: record inserted into the Comics table
   UNPROCESSED --> STABLE: contents loaded
   STABLE --> CHANGED: metadata changed
   STABLE --> CHANGED: page state changed
   CHANGED --> STABLE: metadata updated in comic
   CHANGED --> STABLE: comic archive recreated
   STABLE --> DELETED: marked for deletion
   CHANGED --> DELETED: marked for deletion
   DELETED --> CHANGED: unmarked for deletion
   DELETED --> [*]: record deleted from database
```