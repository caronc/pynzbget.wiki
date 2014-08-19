## push_dnzb()

#### Summary
Pushes a DNZB variable to the NZBGet Server. DNZB variables are used to identify elements of the content downloaded. Common DNZB variables used are:

| Variable | Description |
| -------- | ----------- |
| CATEGORY | Newznab type websites will provide a category to the downloaded content, such as **'Movie > SD'**, or **'Movie > HD'**.  You may also see **'TV > SD'** or **'TV > HD'**.
| PROPERNAME | A distinct title of the item downloaded. It is just a parsed (and formatted) _subset_ of the **NAME** variable (if defined).
| EPISODENAME | Used with TV Series; this identifies the name of the episode (where the title would be defined in _PROPERNAME_
| MOVIEYEAR | The year the video was release
| MOREINFO | This is a random field which can contain a URL to a location that provides more information about the content retrieved.
| NAME | This is the full filename (without the extension) that identifies the content of the file.
It's important to note that these variables may not always be available to you depending on the source NZBGet fetched it's content from.  But if you can obtain this information, you can save a lot of leg work from other scripts by passing it along.  This the purpose of this function.

You can use [nzb_set()](API_nzb_set) when or if you acquire different information about the content and push it at the end of your script for others to use.

#### Definition
```PYTHON
push_dnzb(nzbheaders=None)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| nzbheaders | dict() | No | nzbheaders is expected to be a key/value dictionary to which all keys are automatically set up to post to the NZBGet Server in the correct format.  If no nzbheaders are specified, then the ones accumulated internally are used.

#### Returns
* **True** if the values were pushed correctly to the server.
* **False** if the value could not be pushed due to an error.