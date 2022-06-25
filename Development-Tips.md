# Database Issues
## Batch Processing
### Identify Records By Processing State

```
select ComicState, CreateMetadataSource, FileContentsLoaded, BlockedPagesMarked, UpdateMetadata, Consolidating, Recreating, count(*) as Instance from ComicBooks group by ComicState, CreateMetadataSource, FileContentsLoaded, BlockedPagesMarked, UpdateMetadata, Consolidating, Recreating;
```

Shows all Comics records grouped by the various flags used for batch processing.

Additionally, to identify Comics rows that have had their associated ComicFileDetails record created, use:

```
select ComicState, CreateMetadataSource, FileContentsLoaded, BlockedPagesMarked, UpdateMetadata, count(*) as Instance from ComicBooks where Id in (select ComicBookId from ComicFileDetails) group by ComicState, CreateMetadataSource, FileContentsLoaded, BlockedPagesMarked, UpdateMetadata;
```

### Records That Failed During Processing

To identify records that did not have their contents loaded, use:

```
select ComicState, CreateMetadataSource, FileContentsLoaded, BlockedPagesMarked, UpdateMetadata, count(*) as Instance from ComicBooks where Id not in (select ComicBookId from ComicFileDetails) group by ComicState, CreateMetadataSource, FileContentsLoaded, BlockedPagesMarked, UpdateMetadata;
```