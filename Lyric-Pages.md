## Lyric Pages ##
Each song has its own page with lyrics.

These pages are located in the folder: ```/albums/<artist>/<album>/_posts```

The front matter for the each page is:
```
---
track: <n>
album: <album>
other_albums: [album 1, album 2, ...]
title: <title>
lyrics: [bergmann/first last/...] - OR - [first last/first last/...]
music: [bergmann/first last/...] - OR - [first last/first last/...]
---
```

* ```track: <n>```: Track number with no leading zeros.
* ```album: <album>```: Name of album in which this version of the song lyrics appear.
* ```other_albums:  [album 1, album 2, ...]```: Optional listing of other albums in which this song appears (regardless any changes in lyrics between the versions).
* ```title: <title>```: Title of the song - all lowercase and with any punctuation as it appears on the jacket.
* ```lyrics: [bergmann/first last/...] - OR - [first last/first last/...]```: Listing of lyric writers.  Don't populate if Bergmann wrote the lyrics solely as various scripts will substitute an empty value with 'bergmann'.  Always list Bergmann first without first name, followed by additional writers alphabetically with each name separated by a forward slash.  If Bergmann was not involved in writing the lyrics, list the writers alphabetically with each name separated by a forward slash.  All lowercase and with any punctuation as it appears on the jacket.
* ```music: [bergmann/first last/...] - OR - [first last/first last/...]```: See lyrics for instructions.