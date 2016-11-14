The video page is constructed using a Jekyll collection with the data stored in YAML files as front matter.

The data files are located in the folder: ```/_videos```

The filename for the data file is formatted nn-name-of-section.yaml; where

* ```nn```: Two digit number (leading zero for numbers less than ten), used to order the output.
* ```name-of-section```: Name of the section is either the name of the band or art-bergmann (for solo career).
* ```.yaml```: YAML extension used by site.
```
---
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


