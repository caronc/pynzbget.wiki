## Post Process Scripts
Post Processing Scripts are ran _after_ NZBGet has retrieved content from your News Server via an NZB-File.

##### NZBGet Integration
You need to define a proper header and optionally provide options/variables to the user interacting with your script.

In the example below i setup a _Debug_ switch (and default it to _no_).  You should do the same in every script as Debug is automatically used in pynzbget to switch on all of the debug logging in the background for you. You just need to focus on what problem you are solving with your script instead.
```
#!/usr/bin/env python
# -*- encoding: utf-8 -*-
###########################################################################
### NZBGET POST-PROCESSING SCRIPT

### OPTIONS
# Enable debugging mode (yes, no).
#
# Logging will be much more verbose, but if you are experiencing issues,
# developers and support staff will only be able to help you much easier
# if they have this extra bit of detail in your logging output
#Debug=no

### NZBGET POST-PROCESSING SCRIPT
###########################################################################
```

##### Declaration
```PYTHON
from nzbget import PostProcessScript

class MyScript(PostProcessScript):
    """Inheriting PostProcessScript grants you access to of the API defined
       throughout this wiki
    """

    def main(self, *args, **kwargs):
        """Write all your code here
        """

        # Want a specific variable from the NZBPO_.*, NZBPP_.* environment?
        final_dir = self.get('FINAL_DIR') # fetches NZBPP_FINAL_DIR
        temp_dir = self.get('TEMPDIR') # fetches NZBPO_TEMPDIR

        # Keys are not case sensitive, so consider the 'Debug' option defined
        # above.  You can fetch it like this:
        debug = self.get('Debug') # or self.get('DEBUG') works too

        # Want an nzb/dnzb variable?
        propername = self.nzb_get('propername')

        # Return True if you were successful
        # Return False if you experienced a failure
        # Return None if you just have nothing bad or good to report
        return True
```
To make your code easy to read, it would be a good idea to get in the habit of fetching system values in _uppercase_ and script specific options you defined at the top (such as Debug) in the same case sensitivity they were defined in. That way it'll be easy to locate all locations you fetch the variable from in your code.

You can also use the [API_validate()](API_validate) function to verify the options are correctly set. You can also use the API_health_check()](API_health_check) to check that content can even be scanned:
```PYTHON

from nzbget import PostProcessScript

class MyScript(PostProcessScript):
    """Inheriting PostProcessScript grants you access to of the API defined
       throughout this wiki
    """

    def main(self, *args, **kwargs):
        """Use validation when you've defined more then one option
        """
        if not self.validate(keys=(
            'Debug',
            'MyOptionA',
            'MyOptionB')):
            # Fail if your options aren't found
            return False

        if not self.health_check()
            # Content was never unpacked, there is nothing to Post-Process
            # but there is also no reason to fail (return False) since
            # there isn't anything we can do anyway.
            return None

        # Write your code here knowing all of your options are correctly
        # set in memory
        return True
```

##### Automation
Post-Process scripts automatically do the following for you:
* Attempt to change into the directory defined by **NZBPP\_DIRECTORY**.  If that fails it attempts to change into the **NZBPP\_FINAL\_DIR**.
* Attempts to retrieve all of the NZB information passed from NZBGet within the environment variables NZBPP\_DNZB\_**KEYWORD**. These are usually set in the event content was retrieved via an RSS feed. In addition to this, if an NZB-File is found, it's contents are automatically parsed and additionally stored into the same internal NZB Hash Table.  **NZBPO\_DNZB_** environment variables will always over-ride the ones found in the nzb file. You can retrieve all of these values using the [nzb_get()](API_nzb_get) and [nzb_set()](API_nzb_set) methods.

