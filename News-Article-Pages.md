Each news article is a separate post document and formatted using Markdown.

These pages are located in the folder: ```/news/yyyy-yyyy/_posts/```

* ```yyyy-yyyy``` in the path is one of the following ranges:
    * undated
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
* ```YYYY-MM-DD```: Full year, month, and day of publication.  If the month and/or day are unknown, substitute those values with 01.  (See the front matter description below for articles without full dates.)
* ```title-slug```: Lowercase title of the article with all spaces and non-alphanumeric characters converted to hyphens (-) to form the slug.
* ```.markdown```: Markdown extension used by the site.

The front matter for each page is:

```
---
title: <title>
article_author: <first last>[, first last,...] [(additional info)]
article_publication: <publication>
article_date: <mmmm d, yyyy>|FREE FORM
---
```

* ```"title"```: Title of the article; bounded by quotes to prevent special characters from being interpreted.  All lowercase and with any punctuation as it appears in the original article.
* ```article_author```: Author(s) of the article.  All lowercase and with any punctuation as it appears in the original article.  [Optional] Any additional info about the author(s).
* ```article_publication```: Publication in which the article appears.  All lowercase and with any punctuation as it appears in the original article.
* ```article_date```: If the month, day, and year is known, then use the format ```mmmm d, yyyy``` in lowercase (ie: ```february 8, 1953```).  Otherwise use a free form date that's all lowercase and with any punctuation as it appears in the original article.  Omit the day (ie: Tuesday) from the date.

[Note: Use 'unknown' for any value that is missing.]

Only the copy of the article should be written below the front matter in the post content area (immediately beneath the second ---) using Markdown only. Should the article include a subtitle, then this should be at the very beginning before the post content and prefixed by four ```####``` to denote a ```<h4>```.<sup>[1]</sup>  (All lowercase and with any punctuation as it appears in the original article.)  Each line should be terminated by two blank spaces followed by the carriage return. The article should resemble how it appears in the publication as closely as possible - punctuation, capitalization, formatting, etc... Leave spelling mistakes and do not worry about denoting any mistakes with (sic). No empty lines should follow the last line of text.

If transcribing the article and the word is or words are illegible, put in parenthesis (???) behind the word or, if multiple words, at the end of the line.

1. The Vancouver Sun often includes some sort of segue to an article if its by a contributing writer.  Use italics (_) for these lines