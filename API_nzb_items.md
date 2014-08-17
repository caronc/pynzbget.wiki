## nzb_items()

##### Summary
Retrieves all NZB meta variables set in both the parsed NZB-File (if it was found) plus the any defined **NZBR__DNZB_*** variables.

##### Definition
```PYTHON
nzb_items(use_db=True)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| use_db | boolean | No | Default to **True**<br />* When set to **True**, NZB-File/DNZB meta variables located in the *SQLite* database are included in the results.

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
        for k, v in self.nzb_items():
            print '%s=%s' % (k, v)
```