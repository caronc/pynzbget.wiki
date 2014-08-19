## push_directory()

##### Summary
Pushes an update to the **NZBPP_DIRECTORY** or **NZBPP_FINAL_DIR** environment variable to the server letting it know that it's changed.  You only want to do this if you in fact altered it's value and physical location. Doing so allows other calling scripts (called after yours) to still have a working environment to work in.

##### Definition
```PYTHON
push_directory(directory=None, final=False)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| directory | string | No | The new directory you want alert the NZBGet server about. If no value is specified then the last one [set()](API_set) is used automatically.
| final | boolean | No | Defaults to **False**<br />* When set to **True** the the **NZBPP_FINAL_DIR** is pushed to the NZBGet server. If left at **False** the the **NZBPP_DIRECTORY** is pushed to the NZBGet server.

##### Returns
* **True** if the value was pushed correctly to the server.
* **False** if the value could not be pushed due to an error.