## push_priority()

##### Summary
Assigns a new priority to the current content being scanned.  The current priority can be retrieved by accessing the **NZBNP_PRIORITY** environment variable or by calling **[get('PRIORITY')](API_get)**.

The following priorities are valid:

| Value | Description
| ----- | ------------
| -100 | Very Low
| -50 | Low
| 0 |  Normal
| 50 | High
| 100 | Very High
| 900 | Force

##### Definition
```PYTHON
push_priority(priority=None)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| priority | integer | No | The new priority to assign to this process. If no value is specified then the last one [set()](API_set) is used automatically.

##### Returns
* **True** if the value was pushed correctly to the server.
* **False** if the value could not be pushed due to an error.

#### Notes
You can import these priority levels from a class which is a more proper approach of handling the levels when assigning them.  This way in the event they change in the future, the class can accommodate these for you automatically.
```PYTHON
from nzbget import PRIORITY

print PRIORITY.VERY_LOW  # prints -100
print PRIORITY.LOW       # prints -50
print PRIORITY.NORMAL    # prints 0
print PRIORITY.HIGH      # prints 50
print PRIORITY.VERY_HIGH # prints 100
print PRIORITY.FORCE     # prints 900
```