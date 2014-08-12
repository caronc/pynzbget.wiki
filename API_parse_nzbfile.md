## parse_nzbfile()

##### Summary
This function will extract the meta information from an NZB-File and return it in a dictionary format. Meta details are now available within most NZB-Files passed around though today's indexing sources.

This function although available to you is automatically called for Post-Processing and Scan Scripts. You can retrieve all of the meta data from [nzb_get()](API_nzb_get).

##### Dependencies
This function will not work correctly if [lxml](http://lxml.de/) is not available on your system.

##### Definition
```PYTHON
parse_nzbfile(nzbfile, check_queued=False)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | --------- | -----------
| nzbfile | string | **Yes** | The path to the nzbfile to be parsed. By default this is called automatically for you using the environment variables:<br />* _NZBPP_NZBFILENAME_ for Post Processing Scripts<br />* _NZBNP_FILENAME_ (for Scan Scripts. However this function remains available to you in the event you want to parse something else.
| check_queued | boolean | No | Defaults to **False**<br />If this value is set to **True** and the defined nzbfile is not found, this script will begin taking countermeasures to detect a moved NZB-File  instead.  This can allow parse_nzb() to process global variables even after NZBGet renames them to _.queued_ and _.[0-9].queued_.

##### Returns
This function always returns dictionary of key/value pairs that were successfully extracted from the NZB-File being parsed. If nothing was found, then an empty dictionary is returned.

##### Example
Accessing existing meta data in Post Processing or Scan Scripts are as simple as the following:
```PYTHON
    def main(self, *args, **kwargs):
        if not validate():
            return False

        # The name of the contained item within the NZB-File.
        # This does not include file extensions but provides detailed
        # information (as a filename) on it's content.
        # ie: A.Great.Movie.1983.DVDRip.x264-AWESOME
        name = self.nzbheaders.get('name')

        # The proper name usually just identifies the parsed title of
        # the contents.
        # ie: A Great Movie
        proper_name = self.nzbheaders.get('propername')

        # The movie year is only present if a year can be associated
        # with the video
        # ie: 1983
        movie_year = self.nzbheader.get('movieyear')

        # The category associated with the content
        # ie: Movies > SD
        category = self.nzbheader.get('category')

        # Some NZB-Files contain an episodename
        # ie: episodename
        episodename = self.nzbheader.get('episodename')  
```

It's important to know that not all indexing websites provide meta information but most of them do.  As time goes on more or less content may be available.