The video page is constructed using a Jekyll collection with the data stored in YAML files as front matter.

The data files are located in the folder: ```/_videos```

The filename for the data file is formatted ```nn-name-of-section.yaml```; where

* ```nn```: Two digit number (leading zero for numbers less than ten), used to order the sections.
* ```name-of-section```: Name of the section is either the name of the band or art-bergmann (for solo career).  Other future sections may include: interviews, misc, etc...
* ```.yaml```: YAML extension used by site.

The video data for the section is stored as front matter in respective data file:
```
name: "<section name>"
youtube-videos:
  - title: "Title of First Video"
    id: "youtube-unique-id"
  - title: "Title of Second Video"
    id: "youtube-unique-id"
---
```
* ```name```: Name of the section; bounded by quotes to prevent special characters from being interpreted.  Escape nested double-quotes with the backslash (```\```).  For example: ```"Nested \"quote\" in title"```
* ```youtube-videos:```: Indicates the start of the array of hashes; do not alter this line.
* ```  - title: "Title of First Video"```: Two spaces followed by a hyphen, space, the word ```title```, colon, space, and then a titlecase title of the video, bounded by quotes to prevent special characters from being interpreted.  Escape nested double-quotes with the backslash (```\```).
```
name: "young canadians"
youtube-videos:
 - title: "Young Canadians - Data Redux"
   id: "-PJP60MZm0o"
 - title: "Young Canadians - \"Automan\" live in 1979"
   id: "WBQ3lguU8sU"
---
```

The template page is: ```/videos.html```

The collection is specified in the ```_config.yml``` configuration file as:
```
collections:
  videos:
    permalink: /:videos/
```


