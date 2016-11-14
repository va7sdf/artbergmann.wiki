The video page is constructed using a Jekyll collection with the data stored in YAML files as front matter.

The data files are located in the folder: ```/_videos```

The filename for the data file is formatted ```nn-name-of-section.yaml```; where

* ```nn```: Two digit number (leading zero for numbers less than ten), used to order the sections.
* ```name-of-section```: Lower-case name of the section with all spaces and non-alphanumeric characters converted to hyphens.  The section name is either the name of the band or art-bergmann (for solo career).  Other future sections may include: interviews, misc, etc...
* ```.yaml```: YAML extension used by site.

The video data for the section is stored as front matter in respective data file:
```
name: "<section name>"
youtube-videos:
  - title: "Title of First Video"
    id: youtube-unique-id
  - title: "Title of Second Video"
    id: youtube-unique-id
---
```
* ```name```: Name of the section; bounded by double-quotes to prevent special characters from being interpreted.  Escape nested double-quotes with the backslash (```\```).  For example: ```"Nested \"quote\" in title"```
* ```youtube-videos```: Indicates the start of the array of hashes; do not alter this line.
* ```title```: Title of the video, copied directly from YouTube, bounded by quotes to prevent special characters from being interpreted.  Escape nested double-quotes with the backslash (```\```).
  * The keyword ```title``` must be one space after a hyphen, that's been indented two spaces.
* ```id```: The unique YouTube video id.
  * The keyword ```id``` must be indented four spaces; not indented with a tab; and, the text does not have to be enclosed in quotes.
  * To get the YouTube id, click the 'Share' button, and then copy the URL.  Remove the text "```https://youtu.be/```".  The text after the last forward-slash is the id.
```
name: "young canadians"
youtube-videos:
 - title: "Young Canadians - Data Redux"
   id: -PJP60MZm0o
 - title: "Young Canadians - \"Automan\" live in 1979"
   id: WBQ3lguU8sU
---
```

The template page is: ```/videos.html```

The collection is specified in the ```_config.yml``` configuration file as:
```
collections:
  videos:
    permalink: /:videos/
```


