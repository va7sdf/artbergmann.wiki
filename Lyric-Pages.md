## Lyric Pages ##
Each song has its own page with lyrics.

These pages are located in the folder: ```/albums/<artist>/<album>/_posts/```

The filename for the page is formatted ```YYYY-01-01-nn-title-slug.markdown```; where:

* ```YYYY-01-01```: Full year of release and *01* for both the month and day; regardless the actual month and year of release.  \* The exceptions are albums that were recorded and then released out of chronological order with other albums.  These should use the date of recording.
* ```nn```: Track number; padded with a zero for tracks 1-9.
* ```title-slug```: Title of the song with all spaces and non-alphanumeric characters converted to hyphens (-) to form the slug.
* ```.markdown```: Markdown extension used by the site.

The front matter for each page is:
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

* ```track```: Track number with no leading zeros.
* ```album```: Name of album in which this version of the song lyrics appear.  All lowercase and with any punctuation as it appears on the jacket.
* ```other_albums```: [Optional] Comma separated listing of other albums in which this song appears (regardless any changes in lyrics between the versions).  All lowercase and with any punctuation as it appears on the jacket.
* ```title```: Title of the song.  All lowercase and with any punctuation as it appears on the jacket.
* ```lyrics```: [Optional] Listing of lyric writers.  Don't populate if Bergmann wrote the lyrics solely as various scripts will substitute an empty value with 'bergmann'.  Always list Bergmann first without first name, followed by additional writers alphabetically with each name separated by a forward slash.  If Bergmann was not involved in writing the lyrics, list the writers alphabetically with each name separated by a forward slash.  All lowercase and with any punctuation as it appears on the jacket.
* ```music```: [Optional] Listing of music writers. (See lyrics for instructions.)
Note: The values in the various front matter variables will be used in various views to display additional information about the song where necessary.

[Note: The carriage-return should follow the colon if any of the front matter variables do not have a value.  Basically, no spaces after the colon.]

Only the lyrics of the song should be written below the front matter in the post content area (immediately beneath the second ```---```) using Markdown only.  **Each line should be terminated by two blank spaces followed by the carriage return.**  The lyrics should resemble how they appear on the jacket cover as closely as possible - punctuation, capitalization, formatting, etc...  Leave spelling mistakes and do not worry about denoting any mistakes with (sic).  Use straight-quotes (" or ') rather than smart-quotes (“ ” or ‘ ’).  Substitute [HTML entities](https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references) with the actual character.  The exception is ```&nbsp;``` when used - sparingly - for formatting.  No empty lines should follow the last line of text.

If transcribing the lyrics and the word is or words are illegible, put in parenthesis ```(???)``` behind the word or, if multiple words, at the end of the line.
