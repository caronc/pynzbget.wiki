## get_logs()

#### Summary
Queries the NZBGet API server for a list of the latest log entries.

#### Definition
```PYTHON
get_logs(self, max_lines=1000, oldest_first=True)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| max_lines | int | No | Defaults to **1000**<br /> Specify the max number of lines you want to include in the results.
| oldest_first | boolean | No | Defaults to **True**<br /> The logs returned should be listed in such an order where the oldest entry is at the top.

#### Returns
This function returns ***None*** if it could not establish a connection with the API server. Otherwise a list of strings containing the log entries.