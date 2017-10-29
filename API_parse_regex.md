## parse_regex()

#### Summary
Takes one or more string(s) and creates a set of compiled regular expressions from it.  The delimiters used are as follows: comma (**,**).

It can parse simple shell translations as well hence **\*** (a single asterix) would be automatically changed into **.\*** (the regex equivalent) automatically for you internally. This makes it easier on users in some cases who don't want to deal with rich complexity of regular expressions but still get the basic usage of it.

This function was initially written to ease parsing input from end users where tokens or individual entries are specified.

#### Definition
```PYTHON
parse_regex(*args, simple=True)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| args | string,<br />_list_ or _tuple_ of strings | No | Pass in as many strings and list/tuples of strings as you want as input to this function. All arguments passed in are combined when preparing the final results.
| simple | boolean | No | Defaults to **True**<br />* When set to **True** regular expressions are made easy and use shell type directives instead.

#### Returns
This function always returns a _unique_ _list_ of (case-sensitive) tokens that were parsed from the input.

#### Example
Consider the following defined in your NZBScript:
```
# OPTIONS

# Special Categories.
#
# Specify the categories of interest
#IgnoreExtensions=*.nfo, *.exe, *.txt
```
Your actual script might look like this:
You can ensure these values are defined by calling validate() at the start of your script:
```PYTHON
if not validate('IgnoreExtensions'):
    return False

extensions = self.parse_regex(self.get('IgnoreExtensions'))
```
With the above example, we would have an list of pre-compiled regex files:

```python
for extension_re in extensions:
   result = re.match('test.txt')
   if result:
      # matched!

# The above could be simplified like this too if you wanted!
result = next((r for r in extensions if r.match('test.txt')), None)
if result is not None:
  # We found a match!
```