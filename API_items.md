## items()

##### Summary
Retrieves all hashed configuration entries ***NZBPO_*** variables) as a list of tuples. The configuration entries will vary depending on what script mode you are in. 
* If this was a Post Processing Script, then the configuration would also consist of all the **NZBPP_*** variables as well.
* If this was a Scheduler Script, then the configuration would also consist of all the **NZBSP_*** variables as well.
* If this was a Scan Script, then the configuration would also consist of all the **NZBNP_*** variables as well.
* If this was a Queue Script, then the configuration would also consist of all the **NZBNA_*** variables as well.

##### Definition
```PYTHON
items(self, check_system=True, check_shared=True, use_db=True)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| check_system | boolean | No | Defaults to **True**<br />* When set to **True** the **NZBOP_*** variables are also included in the results.
| check_shared | boolean | No | Defaults to **True**<br />* When set to **True** the **NZBR_*** variables are also included in the results.
| use_db | boolean | No | Default to **True**<br />* When set to **True** variables located in the *SQLite* database are included in the results.

##### Returns
* A list of tuples. If no entries were found then an empty list is still returned.

##### Example
Useful for iterations
```PYTHON
from nzbget import PostProcessScript

class MyScript(PostProcessScript):
    """Inheriting PostProcessScript grants you access to of the API defined
       throughout this wiki
    """

    def main(self, *args, **kwargs):
        """Write all your code here
        """

        # use the items() to print all variables found:
        for k, v in self.items():
            print '%s=%s' % (k, v)
```