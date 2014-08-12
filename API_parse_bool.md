## parse_bool()

##### Summary
Parses a boolean in a variety of formats. It can convert the string 'on' and 'off' and match it to the appropriate _True_ and _False_ value.  This can be said to 'yes' and 'no' as well as 'True' and 'False'. The function was written to simplify parsing choices made by the user in the NZBGet GUI and easily converting it to boolean values that are much easier to parse.

##### Definition
```PYTHON
parse_bool(arg, default=False)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| arg | string, bool, integer, or float | **Yes** | This is the value you want to change to it's boolean representation.
| default | boolean | No | Defaults to **False**<br />Specify the default value you want to return if:<br />* The specified _arg_ couldn't be parsed.<br />*The specified _arg_ was _None_. This value should never be a non-boolean value or the return results could get skewed.

##### Returns
This function always returns a boolean based on the argument passed in.
**Note:** Specifying a non-boolean value for the _default_ argument could skew this return value.

##### Example 1
Consider the following defined in your NZBScript
```
# OPTIONS

# A Yes No NZBGet Variable (yes, no).
#
# Some details
#YesNoVariableName=yes

# Another Boolean Type Variable (on, off).
#
# Some more details.
#OnOffVariableName=Off
```

You can ensure these values are defined by calling validate() at the start of your script:
```PYTHON
if not validate(['YESNOVARIABLENAME', 'ONOFFVARIABLENAME']):
    # logging reasons for a failure are not nessisary since validate()
    # will take care of that for you
    return False

yn_var = self.parse_bool(self.get('YESNOVARIABLENAME'))
onoff_var = self.parse_bool(self.get('ONOFFVARIABLENAME'))
```