## push_category()

##### Summary
Assigns a new category to the current content being scanned. The currently assigned category can be access through the **NZBNP_CATEGORY** environment variable or by calling **[get('CATEGORY')](API_get)**. 

##### Definition
```PYTHON
push_category(category=None)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| category | string | No | The new category you want alert the NZBGet server about. If no value is specified then the last one [set()](API_set) is used automatically.

##### Returns
* **True** if the value was pushed correctly to the server.
* **False** if the value could not be pushed due to an error.