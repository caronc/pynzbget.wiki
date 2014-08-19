## push_nzbname()

##### Summary
Pushes an update to the **NZBNP_NZBNAME** environment variable to the server letting it know that it's changed.  You only want to do this has if in fact it has changed. Change occurs when you make it that way.

##### Definition
```PYTHON
push_nzbname(nzbname=None)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| nzbname | string | No | The new nzbname you want alert the NZBGet server about. 

##### Returns
* **True** if the value was not pushed correctly.
* **False** if the value could not be pushed due to an error.