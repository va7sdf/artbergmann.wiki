The video page is constructed using a Jekyll collection with the data stored in YAML files as front matter.

The data files are located in the folder: ```/_videos```

The template page is: ```/videos.html```

The collection is specified in the ```_config.yml``` configuration file as:
```
collections:
  videos:
    permalink: /:videos/
```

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
