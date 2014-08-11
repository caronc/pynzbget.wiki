## unset()

##### Summary
Removes a (global) variable referenced by NZBGet scripts.

##### Definition
```
unset(key, use_env=True, use_db=True)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| key | string | **Yes** | This is effectively a hash tag the key can be later retrieved by using the **get()** call.
| use_env | boolean | No | Defaults to **True**<br />* When set to **True** the NZBP_X__KEY environment variable is removed as well.
| use_db | boolean | No | Default to **True**<br />* When set to **True** the key/value pair is removed from the _SQLite_ database as well.

##### Returns
* **True** if the key/value pair was removed correctly
* **False** if the key/value pair could not be removed