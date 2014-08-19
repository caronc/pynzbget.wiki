## push_nzbname()

##### Summary
Assigns a new nzbname to the current content being scanned. The currently assigned category can be access through the **NZBNP_NZBNAME** environment variable or by calling **[get('NZBNAME')](API_get)**. 

##### Definition
```PYTHON
push_nzbname(nzbname=None)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| nzbname | string | No | The new nzbname you want alert the NZBGet server about. If no value is specified then the last one [set()](API_set) is used automatically.

##### Returns
* **True** if the value was pushed correctly to the server.
* **False** if the value could not be pushed due to an error.