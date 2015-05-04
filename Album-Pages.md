Each album has its own page with album cover(s), jacket cover information, and listing of all lyrics.

The path of each page is: ```/albums/<artist>/<album>/index.markdown```; where

* ```<artist>```: Artist or Band name with all spaces and non-alphanumeric characters converted to underscores (_) to form the directory name.  (The directory name should not end with an underscore.)
* ```<album_suffix>```: Title of album with all spaces and non-alphanumeric characters converted to underscores (_) to form the directory name.  The suffix (or infix) for the media type (such as ```_ep``` or ```_mc```) is included only when two albums, of the same name by the same artist or band, would generate conflicting directory names.  The suffix, ```_st```, for a self-titled album must appear after any media type.

The front matter for each page is:
```
---
artist: <artist or band>
title: <title>
slug: <slug>
---
```