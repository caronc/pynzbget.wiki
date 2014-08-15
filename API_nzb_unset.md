## nzb_unset()

##### Summary
Removes a nzb meta variable previously defined.

##### Definition
```PYTHON
nzb_unset(key, use_env=True, use_db=True)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| key | string | **Yes** | The (case-insensitive) key that you want to unassociate/remove the value assigned to it.
| use_env | boolean | No | Defaults to **True**<br />* When set to **True** the NZBBR__DNZB_KEY environment variable is removed as well.
| use_db | boolean | No | Default to **True**<br />* When set to **True** the key/value pair is removed from the _SQLite_ database as well.

##### Returns
* **True** if the key/value pair was removed correctly
* **False** if the key/value pair could not be removed