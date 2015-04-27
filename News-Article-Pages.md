Each news article has its own page.

These pages are located in the folder: ```/news/yyyy-yyyy/_posts/```

* ```yyyy-yyyy``` in the path is one of the following ranges:
    * pre-1980
    * 1980-1984
    * 1985-1989
    * 1990-1994
    * 1995-1999
    * 2000-2004
    * 2005-2009
    * 2010-2014
    * 2015-2019

The filename for the page is formatted ```YYYY-MM-DD-title-slug.markdown```; where
* ```YYYY-MM-DD```: the full year, month, and day of publication.  If the month and/or day are unknown, substitute those values with 01.  (See the front matter description below for articles without full dates.)
* ```title-slug```: the title of the article with all spaces and non-alphanumeric characters converted to hyphens (-) to form the slug.
* ```.markdown```: the markdown extension used by the site.

The front matter for each page is:

```
---
title: <title>
article_publication: <publication>
article_date: [FREE FORM]
---
```

* ```title```: title of the article.  All lowercase and with any punctuation as it appears in the original article.
* ```article_publication```: the publication in which the article appears.
* ```article_date```: [Optional] free form date to override the date that Jekyll derives from the filename.  (The default date display is ```February 8, 1953```)