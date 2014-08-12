## parse_list()

##### Summary
Takes one or more string(s) and/or lists of strings and seperates it into one unique list based on a set of delmeters applied to it.  The delimiters used are as follows: comma (**,**), slash (**/**), backslash (**\**), colon (**:**), semi-colon (**;**), square-brackets (**[** and **]**), and white space.

This function was initially written to ease parsing input from end users where tokens or individual entries are specified.

##### Definition
```PYTHON
parse_list(*args)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| args | string,<br />_list_ or _tuple_ of strings | No | Pass in as many strings and list/tuples of strings as you want as input to this function. All arguments passed in are combined when preparing the final results.

##### Returns
This function always returns a _unique_ _list_ of (case-sensitive) tokens that were parsed from the input.

##### Example
Consider the following defined in your NZBScript:
```
# OPTIONS

# Special Categories.
#
# Specify the categories of interest
#SpecialCategories=tv, tv2, movies, music
```
Your actual script might look like this:
You can ensure these values are defined by calling validate() at the start of your script:
```PYTHON
if not validate('SPECIALCATEGORIES'):
    return False

categories = self.parse_list(self.get('SPECIALCATEGORIES'))
```

If we're just using default options identified above, then the output would like this:
```JSON
  [
    'tv',
    'tv2',
    'movies',
    'music',
  ]
```