## parse_url()

#### Summary
A powerful url parser that extracts all of the meta information from it. It's designed to parse input from the user passed in via NZBGet to eliminate any minor issues and simplify configuration by amalgamating, the port, host, user and password all into one.

Valid syntaxes are:
* **{schema}**:://**{user}**@**{host}**:**{port}**/**{path}**/**{query}**
* **{schema}**:://**{user}**:**{pass}**@**{host}**:**{port}**/**{path}**/**{query}**
* **{schema}**:://**{host}**:**{port}**/**{path}**/**{query}**
* **{schema}**:://**{host}**/**{path}**/**{query}**
* **{schema}**:://**{host}**
* **{host}**

You can also use query string (GET Style) parameters too such as:

* **{schema}**:://**{host}**?**key**=**val**
* **{schema}**:://**{host}**?**key1**=**val1**&**key2**=**val2**&**key3**=**val3**

#### Definition
```PYTHON
parse_url(url, default_schema='http')
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| url | string | No | The URL you wish to parse.
| default_schema | string | No | If no **{schema}** is present, then this is the default one applied.

#### Returns
* This function returns _None_ if the content specified could not be correctly parsed.
* If the content could successfully be parsed, then the following JSON is populated:
```PYTHON
{
   # The parsed (string) username if one was found, otherwise this field retains a
   # value of `None`
   "user": None,

   # The parsed (string) password if one was found, otherwise this field retains a
   # value of `None`.
   "password": None,

   # The parsed (integer) port number if one was found, otherwise this field
   # retains a value of `None`.
   "port": None,

   # The parsed (string) host. There will never be a dictionary that does not have
   # this field defined.  If a hostname was not detected, then the entire function
   # would return `None`
   "host": "localhost",

   # The (string) directory path detected in the URL. If a path was not detected,
   # then this field retains a value of `None`.
   "path": None,

   # The (string) query detected in the URL. If a query was no detected, then
   # this field retains a value of `None`.
   "query": None,

   # The parsed (string) full path. Effectively, this is just the `path` and
   # `query` values defined above concatenated.
   "fullpath": None,

   # The parsed (string) schema. If a schema wasn't detected, then this will
   # read the `default_schema` variable provided into this script.  In the
   # event a schema is successfully extracted from the url, it is automatically
   # converted to lowercase.
   "schema": "http",

   # A cleaned version of the specified url; in most cases what gets passed
   # into parse_url() will look the same here.  But by using this value, you
   # can be sure the URL meets any standards required for posting to a
   # remote server.
   "url": "http://localhost",

   # A dictionary of all key/value pairs specified in the url
   # The dictionary is empty if there were none specified.
   "qsd": {}
}
```

#### Example
Consider the following defined in your NZBScript:
```
# OPTIONS

# Web Server Path
#
# Specify a path to your web server
#WebServer=https://anonymous:testpass@example.com/api/?say=hello world
```
Your actual script might look like this:
```PYTHON
if not validate('WebServer'):
    return False

url = self.parse_url(self.get('WebServer'))
```

If used the options defined above, then the output would look as follows:
```JSON
  {
    "user": "anonymous",
    "pass": "testpass",
    "port": null,
    "host": "example.com",
    "path": "/api/",
    "query": "?say=hello%20world",
    "schema": "https",
    "fullpath": "/api/?say=hello%20world",
    "url": "https://anonymous:testpass@example.com/api/?say=hello%20world",
    "qsd": { "say": "hello%20world" }
  }
```