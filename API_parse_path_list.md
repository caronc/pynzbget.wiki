## parse_path_list()

##### Summary
Can take a delimited string of paths and split it into a _normalized_ list. This function supports:
* Linux relative paths (_a/relative/path_)
* Linux absolute paths (_/an/absolute/path_)
* Microsoft Windows relative paths (_a\relative\path_)
* Microsoft Windows absolute paths (_C:\absolute\path_)
* Microsoft Windows network paths (_\\\\network\path_)

This function was initially written to ease parsing input from end users where directories are included.  This function considers that spaces are valid (especially in Microsoft Windows paths) and allows you to easily define and parse path related variables defined in your script.

The supported delimiters are commas (**,**), pipes (**|**), semi-colons (**;**) and white space.

##### Definition
```PYTHON
parse_path_list(*args)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| args | string,<br />_list_ or _tuple_ of strings | No | Pass in as many strings and list/tuples of strings as you want as input to this function. All arguments passed in are combined when preparing the final results.

##### Returns
This function always returns a _unique_ _list_ of the directories that were parsed from the input.

##### Example
Consider the following defined in your NZBScript:
```
# OPTIONS

# Paths to important location.
#
# Specify your paths to the locations of interest
#ImportantPaths=C:\Program Files\My Secret Dir, \\FILESERVER\important\dir
```
Your actual script might look like this:
You can ensure these values are defined by calling validate() at the start of your script:
```PYTHON
if not validate('IMPORTANTPATHS'):
    return False

paths = self.parse_path_list(self.get('IMPORTANTPATHS'))
```

If used the options defined above, then the output would look as follows:
```JSON
  [
    "C:\Program Files\My Secret Dir",
    "\\FILESERVER\important\dir",
  ]
```