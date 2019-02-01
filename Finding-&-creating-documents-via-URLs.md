## Finding existing notes
You can create search FSNotes for a specific note using a URL in the following format:

* fsnotes://find/searchstring1%20searchstring2

> Hint: in this and the following URLs, the strings will need to be url encoded. In the above example, "searchstring1 searchstring2"  encodes as "searchstring1%20searchstring2".

## Creating new notes
You can create new note files using URLs in the following formats:

* fsnotes://new
* fsnotes://new/?title=URI-escaped-title&html=URI-escaped-HTML-data
* fsnotes://new/?title=URI-escaped-title&txt=URI-escaped-plain-text
* fsnotes://new/?txt=URI-escaped-plain-text

## nvALT compatibility
FSNotes also provides the following URLs which are backwards-compatible with those provided by nvALT:

#### Searching
* nv://find/searchstring1%20searchstring2
* nv://note%20title (alias of /find above)

#### Creation 
* nv://make/?title=URI-escaped-title&html=URI-escaped-HTML-data&tags=URI-escaped-tag-string
* nv://make/?title=URI-escaped-title&txt=URI-escaped-plain-text
* nv://make/?txt=URI-escaped-plain-text

Additionally, the above URLs are also accessible by `nvalt://`