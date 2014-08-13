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

        # Want an nzb/dnzb variable?
        propername = self.nzb_get('propername')

        # Return True if you were successful
        # Return False if you experienced a failure
        # Return None if you just have nothing bad or good to report
        return True
```