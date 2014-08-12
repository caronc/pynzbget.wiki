## validate()

##### Summary
Used to verify that the adequate number of varariables have been defined or the correct version of NZBGet has been ment.

##### Definition
```
validate(keys=None, min_version=11, *args, **kwargs)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| keys | string<br />list or tuple of strings | No | Identify one or more keys that 'must' be present for the script to function correctly. You do not need to consider environment variable prefixes during this at all.
| value | string | **Yes** | Defaults to **None**<br />The value you wish to set (assigned to the **key** defined above).<br />**Note:** Setting this to *None* is the same as calling [unset(**key**)](API_unset) effectively removing the key and it's associated variable.
| min_version | int | No | Default to **11**<br />* Specify the minimum version your script will support. The lowest value you can specify here is 11 because any earlier version won't even support this wrapper :).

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
```
if not validate(['VARIABLENAME', 'ANOTHERVARIABLENAME']):
    # logging reasons for a failure are not nessisary since validate()
    # will take care of that for you
    return False
```