# Introduction

This page provides an overview of how to consolidate the comics in a ComiXed library.

## What Is Consolidation?

By "consolidation" we mean "keep comics organized in a managed file system using consistent filenames for the comics and for the pages within those comics".


# Configuration

In order to consolidate the library, we need to define values for the three main aspects of the library. All configuration options are found on the **Configuration** page under the **Library** tab.


## A Managed File System: Where The Comics Will Live

All comics, once consolidated, will live under a single parent directory. This directory can be a local hard drive or a network share. What's important is that it's easily addressable by the ComiXed server.

This value is entered on the **Library Root Directory** input field and is required.


## Consistent Comic Filenames: The Comic Renaming Rules

This configuration option determines how the comics will be named under the parent directory defined above. It represents a *rule* and not a *specific name* and therefore should always contain renaming rule variables, which are shown on the page.

This value is entered on the **Comic Renaming Rule** input field and is required.

## Do NOT Include A File Extension In The Rule

ComiXed will apply an extension to a comic file when renaming it based on how it's archived. You should **NOT** include any sort of extension in the renaming rule.

### Example: Organizing Comics By Publisher, Series And Volume

**The Rule:** ```$PUBLISHER/$SERIES/$VOLUME/$SERIES v$VOLUME #$ISSUE(4) ($COVERDATE)```

This rule will create, below the parent directory, a subdirectory for the publisher name, another for the series name, and one for the volume. Within this directory it will create comics for that publisher/series/volume that are named for the series and include details such as the volume, issue number and cover date of the comic.

So, for example, Detective Comics issue #7 (published in May, 2012) would have the following filename using the above rule (assuming it's archived using Zip):

```DC Comics/Detective Comics/2011/Detective Comics v2011 #0007 (May 2012).cbz```

## Consistent Page Filenames: The Page Renaming Rules

Similar to comic files, the pages within them also have a renaming rule. This rule is **only** used when the comic archive is being recreated, either by re-archiving with the existing format or another format.

This value is entered on the **Page Renaming Rule** input field and is required.

### WARNING: Do No Include An Extension

As with comic file renaming rules, you should **not** include an extension in your page renaming rule. ComiXed with add the correct extension based on the filetype.

### Example: Naming All Pages "Page-####"

There is only one variable for the page renaming rule: ```$INDEX```. ComiXed will determine the correct length for this variable, which is replaced with the page's index in the comic (starting with ```1```). This is done to ensure that all pages sort correctly by filename.