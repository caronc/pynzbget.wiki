## get_files()

##### Summary
Retrieves a list of files given one or more directories. This script greatly simplifies file parsing which just about every NZBGet script needs to take advantage of at some point. The advantage of this wrapper is the returned results can be filtered by regular expressions, file prefixes and suffixes.

##### Definition
```PYTHON
get_files(search_dir, regex_filter=None, prefix_filter=None,
          suffix_filter=None, fullstats=False, followlinks=False,
          min_depth=None, max_depth=None, case_sensitive=False)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| search_dir | string,<br />list or tuple of string | **Yes** | Specify one or more _files_ or _directories_ here you wish to scan for content.
| regex_filter | string,<br />list or tuple of string<br />_compiled_ regular expression<br />list or tuple of _compiled_regular expressions | No | Defaults to **None**<br /> Specify a regular expression that **must** match the _filename_ to be included in the final results.
| prefix_filter | string,<br />list or tuple of string | No | Defaults to **None**<br /> Specify a prefix that **must** match against to head of the _filename_ to be included in the final results.
| suffix_filter | string,<br />list or tuple of string | No | Defaults to **None**<br /> Specify a suffix that **must** match against to end (tail) of the _filename_ to be included in the final results.
| fullstats | boolean | No | Defaults to **False**<br />* When set to **True** additional information is extracted from each successfully matched filename such as it's filesize, access time, create time, and modified time..
| followlinks | boolean | No | Defaults to **False**<br />* When set to **True** symbolic links are followed.
| min_depth | integer | No | Default to **None**<br />* When set to a (positive) integer value, it will represent the minimum directory depth to base results on. A value of **None** means there is no maximum depth restriction.
| max_depth | integer | No | Default to **None**<br />* When set to a (positive) integer value, it will represent the maximum directory depth to base results on. A value of **None** means there is no maximum depth restriction.
| case_sensitive | boolean | No | Default to **False**<br />* When set to **True** _regex_filter_, _prefix_filter_ and _suffix_filter_ are much more restrictive by forcing exact matches based on the arguments specified.  If no filters were specified then this variable has no usage.

##### Returns
This function _always_ returns a dictionary even if no results were found. The result structure looks as follows:
```PYTHON
{
   "/full/path/matched.mkv": {
      "basename": "matched.mkv",
      "dirname": "/full/path",
      # Extensions are always in lowercase
      "extension": "mkv",

      # If fullstatus == True then the following 
      # additional content is provided (below)

      # filesize is in bytes
      "filesize": 10000,
      # accessed date
      "accessed": datetime.datetime(),
      # created date
      "created": datetime.datetime(),
      # created date
      "modified": datetime.datetime(),
   }
}
```

##### Example
The following shows how you can preform a simple retrieval of files from within a Post-Process script:
```PYTHON
files = self.get_files(
   self.directory,
   suffix_filter='.mkv,.avi,.divx,.xvid,.mov,.wmv,.mp4,.mpg,.mpeg,.vob,.iso'
)

# If the dictionary is just way to much info for you, that's okay too.
# You see, all the legwork and filtering is done for you. You can just
# use the keys() function to return 'just' the filenames themselves
print files.keys()
```