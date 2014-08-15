## Scan Scripts
Scan scripts are called when a new file is found in the incoming NZB directory (option NzbDir). If a file is being added via web-interface or via RPC-API from a third-party app the file is saved into NZB directory and then processed. NZBGet loads only files with NZB-extension but it calls the scan scripts for every file found in the NZB directory. This allows for example for scan scripts which unpack zip-files containing NZB-Files. 

##### NZBGet Integration
You need to define a proper header and optionally provide options/variables to the user interacting with your script.

In the example below you'll observe a _Debug_ switch (and default it to _no_).  You should do the same in every script as _Debug_ is automatically used in pynzbget to switch on all of the debug logging in the background for you. You just need to focus on what problem you are solving with your script instead.
```
#!/usr/bin/env python
# -*- encoding: utf-8 -*-
###########################################################################
### NZBGET SCAN SCRIPT

### OPTIONS
# Enable debugging mode (yes, no).
#
# Logging will be much more verbose, but if you are experiencing issues,
# developers and support staff will only be able to help you much easier
# if they have this extra bit of detail in your logging output
#Debug=no

### NZBGET SCAN SCRIPT
###########################################################################
```

##### Declaration
```PYTHON
from nzbget import ScanScript

class MyScript(ScanScript):
    """Inheriting ScanScript grants you access to of the API defined
       throughout this wiki
    """

    def main(self, *args, **kwargs):
        """Write all your code here
        """

        # Keys are not case sensitive, so consider the 'Debug' option defined
        # above.  You can fetch it like this:
        debug = self.get('Debug') # or self.get('DEBUG') works too

        # Additionally wrapping stuff with expectations like 'on/off', 'true/false'
        # 'yes/no' can be immediately flipped to it's boolean form using parse_bool()
        # the second parameter is a 'default' value to assign if the value is not
        # parse-able or not defined.
        debug = self.parse_bool(debug, False)

        # Return True if you were successful
        # Return False if you experienced a failure
        # Return None if you just have nothing bad or good to report
        return True
```
To make your code easy to read, it would be a good idea to get in the habit of fetching system values in _uppercase_ and script specific options you defined at the top (such as Debug) in the same case sensitivity they were defined in. That way it'll be easy to locate all locations you fetch the variable from in your code.

You can also use the [API_validate()](API_validate) function to verify the key are even set:
```PYTHON

from nzbget import ScanScript

class MyScript(ScanScript):
    """Inheriting ScanScript grants you access to of the API defined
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

        # Write your code here knowing all of your options are correctly
        # set in memory
        return True
```