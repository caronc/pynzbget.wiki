## pull_dnzb()

##### Summary
Reads all of the **NZBR__DNZB_*** environment variables returns them in an easy to read key/value python dictionary. 

This script is automatically called for Post-Processing Scripts during the initialization and is not nessisary to call agian for them. The content retrieved during the Post-Processing is stored in an internal _nzbheaders_ object which can be easily manipulated using [nzb_set()](API_nzb_set), [nzb_get()](API_nzb_get) and [nzb_items()](API_nzb_items).

##### Definition
```PYTHON
pull_dnzb()
```

##### Parameters
_None_

##### Returns
This function always returns a dictionary of the key/value pairs found in the **NZBR__DNZB_*** environment variables. If none were found, then an empty dictionary is returned.
