## Multi Scripts
One of the best features the _pynzbget_ framework offers you is the ability to still support NZBGet's multi-script feature.  This means you can write a single script that can sustain more then one script time. 

Scripts can also be intgrated into SABnzbd too!

### NZBGet Integration
Multi-Script configuration is usually broken down into 2 categories. First you'll want to define all of your global options, and then for each script type you plan on supporting, you'll want to additionally include options specific for just that type.

But first, you'll need to define a proper header which tells NZBGet what script types you intend on supporting. Simply put a forward slash (/) to delimit all of your supported types:

In the example below you'll observer a Multi-Script that supports both the _Scheduler_ and _Post Process_ features of NZBGet.  You will additionally see a _Debug_ switch (and default it to _no_).  You should add this in every script as Debug you create since it is automatically used in pynzbget framework. Having it enabled will greatly increase the log output of your script, but it can be vital in trying to diagnose any issue you may or may not have.
```
#!/usr/bin/env python
# -*- coding: utf-8 -*-
###########################################################################
### NZBGET SCHEDULER/POST-PROCESSING SCRIPT

### OPTIONS
# Enable debugging mode (yes, no).
#
# Logging will be much more verbose, but if you are experiencing issues,
# developers and support staff will only be able to help you much easier
# if they have this extra bit of detail in your logging output
#Debug=no

### SCHEDULER MODE

# A very important variable only needed during Scheduler Scripts
#
# More details on this variable you want users to provide
#MySchedulerVar=Awesome

### POST-PROCESSING MODE

# A very important variable only needed during Post-Processing Scripts
#
# More details on this variable you want users to provide
#MyPostProcessingVar=Great

### NZBGET SCHEDULER/POST-PROCESSING SCRIPT
###########################################################################
```

Now, the declaration just varies slightly from before:

```PYTHON
from nzbget import PostProcessScript
from nzbget import SchedulerScript

class MyMultiScript(PostProcessScript, SchedulerScript):
    """Inherits both the PostProcessScript and the SchedulerScript
       This grants you all of the methods of the pynzbget framework
       in addition to all the functions just used by each inherited
       script. 
    """

    def postprocess_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your post-process
           script here.
        """

        # If you used the configuration identified above, then you can do this:
        myVar = self.get('MyPostProcessingVar') # returns 'Great'

        # Want a specific variable from the NZBPO_.*, NZBPP_.* environment?
        final_dir = self.get('FINAL_DIR') # fetches NZBPP_FINAL_DIR
        temp_dir = self.get('TEMPDIR') # fetches NZBPO_TEMPDIR

        # Keys are not case sensitive, so consider the 'Debug' option defined
        # above.  You can fetch it like this:
        debug = self.get('Debug') # or self.get('DEBUG') works too

        # Return True if you were successful
        # Return False if you experienced a failure
        # Return None if you just have nothing bad or good to report
        return True

    def scheduler_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your scheduler
           script here.
        """

        # Want a specific variable from the NZBPO_.*, NZBSP_.* environment?
        taskid = self.get('TASKID') # fetches NZBSP_TASKID

        # If you used the configuration identified above, then you can do this:
        myVar = self.get('MySchedulerVar') # returns 'Awesome'

        # You can also just retrieve all of the task variables assigned
        # through the command:
        task = self.get_task() # fetches a dictionary of your task content
        # You'll retrieve something like:
        # {
        #     'PARAM': 'YourScript.py',
        #     'TIME': '00:00,00:20',
        # }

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

from nzbget import PostProcessScript
from nzbget import SchedulerScript

class MyScript(PostProcessScript, SchedulerScript):
    """Inherits both the PostProcessScript and the SchedulerScript
       This grants you all of the methods of the pynzbget framework
       in addition to all the functions just used by each inherited
       script. 
    """

    def postprocess_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your post-process
           script here.
        """
        if not self.validate(keys=(
            'Debug',
            'MyPostProcessingVar')):
            # Fail if your options aren't found
            return False

        # Write your code here knowing all of your options are correctly
        # set in memory
        return True

    def scheduler_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your scheduler
           script here.
        """
        if not self.validate(keys=(
            'Debug',
            'MySchedulerVar')):
            # Fail if your options aren't found
            return False

        # Write your code here knowing all of your options are correctly
        # set in memory
        return True
```

You can inherit all of the types if you want:
```PYTHON

from nzbget import PostProcessScript
from nzbget import QueueScript
from nzbget import ScanScript
from nzbget import SchedulerScript

class MyScript(PostProcessScript, QueueScript, ScanScript, SchedulerScript):
    """Inherits all of the script types
    """

    def postprocess_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your post-process
           script here.
        """

    def queue_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your queue
           script here.
        """

    def scan_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your scan
           script here.
        """

    def scheduler_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your scheduler
           script here.
        """
```

You can still use and define *main()* if you wish, It is always called in the event the script type version of the main isn't found.  It's also called when your calling your script from the command line:

```PYTHON

from nzbget import PostProcessScript
from nzbget import SchedulerScript

class MyScript(PostProcessScript, SchedulerScript):
    """Inherits both the PostProcessScript and the SchedulerScript
       This grants you all of the methods of the pynzbget framework
       in addition to all the functions just used by each inherited
       script. 
    """

    def postprocess_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your post-process
           script here.
        """

        # Write your code here knowing all of your options are correctly
        # set in memory
        return True

    def scheduler_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your scheduler
           script here.
        """
        # Write your code here knowing all of your options are correctly
        # set in memory
        return True

    def main(self, *args, **kwargs):
        """ Used when calling manually (great for debugging, or providing a
        interface for people.
        """"

if __name__ == "__main__":
    from sys import exit # needed for python < 2.6
    from optparse import OptionParser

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

    script = SubliminalScript(
        logger=logger,
        debug=options.debug,
    )

    # call run() and exit() using it's returned value
    exit(script.run())
```
### SABnzbd Integration
Multi-Scripts also support SABnzbd Post Processing. You can merge (for example) support for Post-Processing in NZBGet and SABnzbd! Here is an example:

First NZBGet Users might want to define their file header; SABnzbd will gracefully ignore this:
```
#!/usr/bin/env python
# -*- coding: utf-8 -*-
###########################################################################
### NZBGET POST-PROCESSING SCRIPT

### OPTIONS
# Enable debugging mode (yes, no).
#
# Logging will be much more verbose, but if you are experiencing issues,
# developers and support staff will only be able to help you much easier
# if they have this extra bit of detail in your logging output
#Debug=no

# A very important variable only needed during Post-Processing Scripts
#
# More details on this variable you want users to provide
#MyPostProcessingVar=Great

### NZBGET POST-PROCESSING SCRIPT
###########################################################################
```

Here is where the magic happens:

```PYTHON
from nzbget import PostProcessScript
from nzbget import SABPostProcessScript

class MyMultiScript(PostProcessScript, SABPostProcessScript):
    """Inherits both the PostProcessScript and the SABPostProcessScript
       This grants you all of the methods of the pynzbget framework
       in addition to all the functions just used by each inherited
       script. 
    """

    def postprocess_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your post-process
           script here.
        """

        # If you used the configuration identified above, then you can do this:
        myVar = self.get('MyPostProcessingVar') # returns 'Great'

        # Want a specific variable from the NZBPO_.*, NZBPP_.* environment?
        final_dir = self.get('FINAL_DIR') # fetches NZBPP_FINAL_DIR
        temp_dir = self.get('TEMPDIR') # fetches NZBPO_TEMPDIR

        # Keys are not case sensitive, so consider the 'Debug' option defined
        # above.  You can fetch it like this:
        debug = self.get('Debug') # or self.get('DEBUG') works too

        # Return True if you were successful
        # Return False if you experienced a failure
        # Return None if you just have nothing bad or good to report
        return True

    def sabnzbd_postprocess_main(self, *args, **kwargs):
        """Write everything you'd have otherwise written for your SABnzbd
           script here.
        """

        # Want a specific variable from the SAB_.* environment?
        taskid = self.get('nzo_id') # fetches SAB_NZO_ID
        final_dir = self.get('complete_dir') # fetches SAB_COMPLETE_DIR

        # Write your custom code here

        # Return True if you were successful
        # Return False if you experienced a failure
        # Return None if you just have nothing bad or good to report
        return True
```