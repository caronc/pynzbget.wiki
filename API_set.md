## set()

##### Summary
Sets a (global) variable that can be passed between NZBGet scripts.

##### Definition
```
set(key, value, use_env=True, use_db=True)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| key | string | **Yes** | This is a (case-insensitive) key that will be used to store a **value** against which can be later retrieved by using the **get()** call.
| value | string | **Yes** | The value you wish to set (assigned to the **key** defined above).<br />**Note:** Setting this to *None* is the same as calling [unset(**key**)](API_unset) effectively removing the key and it's associated variable.
| use_env | boolean | No | Defaults to **True**<br />* When set to **True** the NZBP_X__KEY environment variable defined and set to the **value** defined. **Note:** For consistency, NZBGet converts a Boolean **True** to a **1** and a **False** to a **0**. This is the case for (only) the environment variable as well.
| use_db | boolean | No | Default to **True**<br />* When set to **True** the key/value pair is also stored into an *SQLite* database so that it can be retrieved later by another calling (NZBGet) script.

##### Returns
* **True** if the value was set correctly
* **False** if the value could not be set