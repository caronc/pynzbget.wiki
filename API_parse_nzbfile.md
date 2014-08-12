## parse_nzbfile()

##### Summary
This function will extract the meta information from an NZB-File and return it in a dictionary format. Meta details are now available within most NZB-Files passed around though todays indexing sources.

This function although available to you is automatically called for Post-Processing and Scan Scripts. You can retreive all of the meta data from _self.nzbheaders_.

##### Dependencies
This function will not work correctly if [lxml](http://lxml.de/) is not available on your system.

##### Definition
```
parse_nzbfile(nzbfile, push_dnzb=True)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | --------- | -----------
| nzbfile | string | **Yes** | The path to the nzbfile to be parsed. By default this is called automatically for you using the environment variables:<br />* _NZBPP_NZBFILENAME_ for Post Processing Scripts<br />* _NZBNP_FILENAME_ (for Scan Scripts. However this function remains available to you in the event you want to parse something else.
| push_dnzb | boolean | No | Starting at NZBGet v12.0 content retrieved from RSS feeds would not have an NZB-File to parse and therefore certain environment variables are set instead. By setting this value to **True** you make sure these environment variables are loaded using the content parsed from an NZBFile to make a common location for older scripts (not using this framework) to fetch their content from.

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