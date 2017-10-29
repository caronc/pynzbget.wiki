## Installation

#### Minimum Requirements
Before you develop any script at all, please consider that pynzbget:

* requires that you have installed a version of Python >= 2.4
* NZBGet users must be running versions of NZBGet >= 11
* SABnzbd users must be running version >= 2.3.0

If you have lxml installed, pynzbget will automatically parse NZB-Files for you extracting meta information.

#### Script Environment Setup
* You will want to create a directory of the same name as your python script (without the .py).  For example, if your script is called **MyScript.py**, then you will want to create a directory entitled **MyScript**.
* You will then just need the following to the head of your script file (_MyScript.py_):
```PYTHON
# The below example assumes your script is entitled MyScript.py
import sys
from os.path import join
from os.path import dirname
sys.path.insert(0, join(dirname(__file__), 'MyScript'))

# Include all of your nzbget content after this:
from nzbget import PostProcessScript
from nzbget import SchedulerScript
from nzbget import QueueScript
from nzbget import ScanScript
```
* create an empty file entitled **__init__.py** and place it into the **MyScript** directory.
* copy the **nzbget** directory provided here into your **MyScript** directory.
* When you're all done, your directory tree should look something like this:
```TREE
.
|-- MyScript
|   |-- __init__.py
|   `-- nzbget
|       |-- Database.py
|       |-- __init__.py
|       |-- Logger.py
|       |-- NZBGetAPI.py
|       |-- PostProcessScript.py
|       |-- QueueScript.py
|       |-- ScanScript.py
|       |-- SchedulerScript.py
|       |-- ScriptBase.py
|       `-- Utils.py
`-- MyScript.py
```

#### MyScript.py Template
Below is a simple example of what your (Post-Processing) MyScript.py template might look like:
```PYTHON
#!/usr/bin/env python
# -*- encoding: utf-8 -*-
###########################################################################
### NZBGET POST-PROCESSING SCRIPT

# Your Script Title Goes Here
#
# Describe your script here
#
# Info about MyScript.py:
# Author: Your Name (your@email.address).
# Date: Fri, Sep 6th, 2014.
# License: GPLv3 (http://www.gnu.org/licenses/gpl.html).
# Script Version: 0.0.1.

### OPTIONS
# Enable debugging mode (yes, no).
#
# Logging will be much more verbose, but if you are experiencing issues,
# developers and support staff will only be able to help you much easier
# if they have this extra bit of detail in your logging output
#Debug=no

### NZBGET POST-PROCESSING SCRIPT
###########################################################################
# The below example assumes your script is entitled MyScript.py
import sys
from os.path import join
from os.path import dirname
sys.path.insert(0, join(dirname(__file__), 'MyScript'))

from nzbget import PostProcessScript

class MyScript(PostProcessScript):
    """A template PostProcessScript
    """

    def main(self, *args, **kwargs):
        """ Declare a main() so that you can test your script from the command
        line. Development and debugging might be a lot easier. Also, by defining
        a main(), you can provide more options by letting other people call your
        script from the command line.
        """
        if not self.health_check():
            # Content was never unpacked, there is nothing to Post-Process
            # but there is also no reason to fail (return False) since
            # there isn't anything we can do anyway. Perhaps your script
            # might do something else in this case.
            return None

        if not self.validate(keys=('Debug', )):
            return False

        # #####################################
        # TODO: write all of your code here
        # #####################################

        # Return True if you were successful
        # Return False if you experienced a failure
        # Return None if you just have nothing bad or good to report
        return True

script = MyScript(
    logger=logger,
    debug=options.debug,
)

# call run() and exit() using it's returned value
exit(script.run())
```

Below is the same (Post-Processing) script as above except it allows for a Command Line Interface (CLI) for testing your script:
```PYTHON
#!/usr/bin/env python
# -*- encoding: utf-8 -*-
###########################################################################
### NZBGET POST-PROCESSING SCRIPT

# Your Script Title Goes Here
#
# Describe your script here
#
# Info about MyScript.py:
# Author: Your Name (your@email.address).
# Date: Fri, Sep 6th, 2014.
# License: GPLv3 (http://www.gnu.org/licenses/gpl.html).
# Script Version: 0.0.1.

### OPTIONS
# Enable debugging mode (yes, no).
#
# Logging will be much more verbose, but if you are experiencing issues,
# developers and support staff will only be able to help you much easier
# if they have this extra bit of detail in your logging output
#Debug=no

### NZBGET POST-PROCESSING SCRIPT
###########################################################################
# The below example assumes your script is entitled MyScript.py
import sys
from os.path import join
from os.path import dirname
sys.path.insert(0, join(dirname(__file__), 'MyScript'))

from nzbget import PostProcessScript

class MyScript(PostProcessScript):
    """A template PostProcessScript
    """
    def postprocess_main(self, *args, **kwargs):
        """ This code is executed during an NZBGet post-processing event
        """
        if not self.health_check():
            # Content was never unpacked, there is nothing to Post-Process
            # but there is also no reason to fail (return False) since
            # there isn't anything we can do anyway. Perhaps your script
            # might do something else in this case.
            return None

        if not self.validate(keys=('Debug', )):
            return False

        # #####################################
        # TODO: write all of your code here
        # #####################################

        # Return True if you were successful
        # Return False if you experienced a failure
        # Return None if you just have nothing bad or good to report
        return True

    def main(self, *args, **kwargs):
        """ Declare a main() so that you can test your script from the command
        line. Development and debugging might be a lot easier. Also, by defining
        a main(), you can provide more options by letting other people call your
        script from the command line.
        """

        # #####################################
        # TODO: write all of your code here
        # #####################################

        return True

if __name__ == "__main__":
    from sys import exit # needed for python < 2.6
    from optparse import OptionParser

    # Support running from the command line
    parser = OptionParser()
    parser.add_option(
        "-L",
        "--logfile",
        dest="logfile",
        help="Send output to the specified logfile instead of stdout.",
        metavar="FILE",
    )
    parser.add_option(
        "-D",
        "--debug",
        action="store_true",
        dest="debug",
        help="Debug Mode",
    )
    options, _args = parser.parse_args()

    # Parse our options
    logger = options.logfile
    if not logger:
        # Default our logger to stdout
        # True = stdout
        # False = stderr
        # None = <no logging at all>
        logger = True

    script = MyScript(
        logger=logger,
        debug=options.debug,
    )

    # call run() and exit() using it's returned value
    exit(script.run())
```
Ideally, if your going to support more then one entry point into the script, you might want to define a common function and call it from each entry point how you see fit.

#### Logging
Logging is automatically built right into pynzbget. It just uses the standard logging facility and sets itself up under then namespace **__name__**.

The Logger is automatically formatted to conform to NZBGet requirements:
```PYTHON
# Logging works right out of the gate,
self.logger.detail('Print a DETAIL message to the NZBGet server')
self.logger.info('Print an INFO message to the NZBGet server')
self.logger.warning('Print a WARNING message to the NZBGet server')
self.logger.error('Print a ERROR message to the NZBGet server')

# Some additional logging is in place to help with development
# The following debug message will only be displayed in the users
# NZBGet message screen 'if' they enable 'Debug' in the script options
# or you force debug mode to be enabled by specifying it to true when
# initializing your Script Class.
self.logger.debug('Print a DEBUG message to the NZBGet server')

# Further debugging detail is always helpful for development but not
# always for the end user.  For that reason, the developers might
# want to take advantage of the following:

# Verbose Debug Mode
self.logger.vdebug('Print a VERBOSE DEBUG message')

# Very Verbose Debug Mode
self.logger.vdebug('Print a VERY VERBOSE DEBUG message')
```