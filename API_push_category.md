## push_category()

##### Summary
Pushes an update to the **NZBNP_CATEGORY** environment variable to the server letting it know that it's changed. Ideally, you'll only need to invoke this function if you (yourself) changed/altered it. This additionally adjusts the _category_ assigned to this process on the NZBGet Server itself.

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