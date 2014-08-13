## validate()

##### Summary
Used to verify that the adequate number of variables have been defined or the correct version of NZBGet has been met.

##### Definition
```PYTHON
validate(keys=None, min_version=11, *args, **kwargs)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| keys | string,<br />_list_ or _tuple_ of strings | No | Defaults to **None**<br />Identify one or more keys that 'must' be present for the script to function correctly. You do not need to consider environment variable prefixes (such as NZBPO_, NZBOP_, NZBPP_, etc) when passing keys into this function.<br />**Note**:The keys specified are 'not' case-sensitive. The key _tempdir_ will yield the same results as the keys _TempDir_ and _TEMPDIR_.
| min_version | int | No | Defaults to **11**<br />Specify the minimum version your script will support. The lowest value you can specify here is 11 because any earlier version won't even support this wrapper :).

##### Returns
* **True** if validation passed successfully
* **False** if validation failed

##### Example 1
Consider the following defined in your NZBScript
```
# OPTIONS

# A Defined NZBGet Variable.
#
# Some details
#VariableName=DefaultValue

# Another Variable.
#
# Some more details.

#AnotherVariable=AnotherDefaultValue
```

You can ensure these values are defined by calling validate() at the start of your script:
```PYTHON
if not validate(['VARIABLENAME', 'ANOTHERVARIABLENAME']):
    # logging reasons for a failure are not nessisary since validate()
    # will take care of that for you
    return False
```