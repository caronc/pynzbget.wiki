## push_top()

##### Summary
This is a flag indicating that the file will be added to the top of the queue or not. You can view it's current value from the environment variable **NZBNP_TOP** (or by just calling [get('TOP')](API_get)).

##### Definition
```PYTHON
push_top(top=None)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| top | boolean | No | pushes the new flag you want to pass along to the server.  If no value is specified then the last one [set()](API_set) is used automatically.

##### Returns
* **True** if the value was pushed correctly to the server.
* **False** if the value could not be pushed due to an error.