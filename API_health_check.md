## health_check()

#### Summary
Used to verify the state of the download such as if it was unpacked successfully. Initially this was combined with the validate() function, but at the end of the day. It can allow for more graceful handling of your scripts and may determine the direction your script operates in.

#### Definition
```PYTHON
# Post-Process Definition
health_check(is_unpacked=True, has_archive=False)

# General Definition
health_check(is_unpacked=False, has_archive=False)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| is_unpacked | bool | No | Defaults vary based on Script Type<br />If this is set to True, health will be validated against whether or not content was successful unpacked from the download or not.
| has_archive | bool | No | Defaults vary based on Script Type<br />If this is set to True, health will be validated against whether the original archive files are still present or not.

#### Returns
* **True** content is healthy based on input parameters
* **False** content is **not** healthy based on input parameters

#### Example
Consider the following defined in your NZBScript
```

You can ensure these values are defined by calling validate() at the start of your script:
```PYTHON
from nzbget import PostProcessScript

class MyScript(PostProcessScript):
    """Inheriting PostProcessScript grants you access to of the API defined
       throughout this wiki
    """

    def main(self, *args, **kwargs):
        """Use validation when you've defined more then one option
        """

        if not self.health_check()
            # Content was never unpacked, there is nothing to Post-Process
            # but there is also no reason to fail (return False) since
            # there isn't anything we can do anyway.
            return None

        # Write your code here knowing all of your options are correctly
        # set in memory
        return True

```