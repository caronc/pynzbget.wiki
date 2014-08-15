## nzb_get()

##### Summary
Retrieves a (global) variable passed from NZBGet (environment variable), one previously set by the [nzb_set()](API_nzb_set) or [pull_dnzb()](API_pull_dnzb) function.

##### Definition
```PYTHON
nzb_get(key, default=None, use_env=True, use_db=True)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| key | string | **Yes** | The (case insensitive) key the variable was set under.
| default | _Any_ | No |  Defaults to **None**<br />In the event the key was not found, you can specify a default value to return.
| use_env | boolean | No | Defaults to **True**<br />* When set to **True** the NZBR__DNZB_KEY environment variable is queried to see if the value is found.
| use_db | boolean | No | Default to **True**<br />* When set to **True** the key is checked against the *SQLite* database in the event the key wasn't already found in memory.

##### Returns
* The _Value_ successfully looked up
* In the event the _Value_ was not found, the value identified by the **default** variable is returned.  This is **None** if you didn't otherwise specify one.