## push()

##### Summary
Pushes a variable to the NZBGet Server. This is an alternative to the [set()](API_set) function which passes values around outside of the server. Content that is pushed is also retrievable using the [get()](API_get) function.

##### Definition
```PYTHON
push(key, value, use_env=True)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| key | string | **Yes** | This is a (case-insensitive) key that will be used to store a **value** against which can be later retrieved by using the **get()** call.
| value | string | **Yes** | The value you wish to set (assigned to the **key** defined above).<br />**Note:** Setting this to *None* is the same as calling [unset(**key**)](API_unset) effectively removing the key and it's associated variable.
| use_env | boolean | No | Defaults to **True**<br />* When set to **True** the NZBR_KEY environment variable defined and set to the **value** defined. **Note:** For consistency, NZBGet converts a Boolean **True** to a **1** and a **False** to a **0**. This is the case for (only) the environment variable as well.

##### Returns
* **True** if the value was set (& pushed) correctly
* **False** if the value could not be set