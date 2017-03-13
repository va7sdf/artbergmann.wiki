Each news article is a separate post document and formatted using Kramdown Markdown.

These pages are located in the folder: ```/press/yyyy-yyyy/_posts/```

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
* ```YYYY-MM-DD```: Full year, month [01-12], and day [01-31] of publication.  If the month and/or day are unknown, substitute those values with 01.  If the year is unknown, TBD.
* ```title-slug```: Lowercase title of the article, with all spaces and non-alphanumeric characters converted to hyphens (-) to form the slug.
* ```.markdown```: Markdown extension used by the site.

The front matter for each page is:

```
---
title: <title>
subtitle: [subtitle]
intro: [intro]
author: <first last>[, first last,...] 
publication: <publication>
---
```

* ```title```: Title of the article; all lowercase, with any punctuation as it appears in the original article.
* ```subtitle```: [OPTIONAL] Subtitle of the article; all lowercase, with any punctuation as it appears in the original article.
* ```intro```: [OPTIONAL] Introduction of the contributing writer - preserving punctuation, capitalization, formatting, etc...
* ```author```: First and last name of each author of the article, separated by commas if more than one; all lowercase and with any punctuation as it appears in the original article.
* ```publication```: Publication in which the article appears. All lowercase and with any punctuation as it appears in the original article.
* Omit the <> and [] characters. These denote \<required\> text and [optional] text.
* Use 'unknown' for any required value that is missing.

Only the copy of the article should be written below the front matter in the post content area (immediately beneath the second ---) using Kramdown Markdown only, where possible.  Use the ```<!--more-->``` separator to denote the end of the preview text. The separator should appear at the beginning of a newline with no blank line above or below.

The article should resemble how it appears in the publication as closely as possible - punctuation, capitalization, formatting, etc... Leave spelling mistakes and do not worry about denoting any mistakes with (sic). No empty lines should follow the last line of text. If transcribing the article and the word is or words are illegible, put in parenthesis (???) behind the word or, if multiple words, at the end of the line.
