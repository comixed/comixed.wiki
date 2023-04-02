# Database Issues
## Batch Processing
### Identify Records By Processing State

```
select d.ComicState, c.CreateMetadataSource, c.FileContentsLoaded, c.BlockedPagesMarked, c.UpdateMetadata, c.Consolidating, c.Recreating, count(*) as Instance 
  from ComicBooks c join ComicDetails d on c.Id = d.ComicBookId
  group by d.ComicState, c.CreateMetadataSource, c.FileContentsLoaded, c.BlockedPagesMarked, c.UpdateMetadata, c.Consolidating, c.Recreating;
```

Shows all Comics records grouped by the various flags used for batch processing.

Additionally, to identify Comics rows that have had their associated ComicFileDetails record created, use:

```
select d.ComicState, c.CreateMetadataSource, c.FileContentsLoaded, c.BlockedPagesMarked, c.UpdateMetadata, count(*) as Instance 
  from ComicBooks c join ComicDetails d on c.Id = d.ComicBookId
  where c.Id in (select ComicBookId from ComicFileDetails) 
  group by d.ComicState, c.CreateMetadataSource, c.FileContentsLoaded, c.BlockedPagesMarked, c.UpdateMetadata;
```

### Records That Failed During Processing

To identify records that did not have their contents loaded, use:

```
select d.ComicState, c.CreateMetadataSource, c.FileContentsLoaded, c.BlockedPagesMarked, c.UpdateMetadata, count(*) as Instance
 from ComicBooks c join ComicDetails d on d.ComicBookId = c.Id 
  where c.Id not in (select ComicBookId from ComicFileDetails)
  group by d.ComicState, c.CreateMetadataSource, c.FileContentsLoaded, c.BlockedPagesMarked, c.UpdateMetadata;
```