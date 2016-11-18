## Scheduler Scripts
Scheduler Scripts can be configured to run at regular intervals.

##### NZBGet Integration
You need to define a proper header and optionally provide options/variables to the user interacting with your script.

In the example below you'll observe a _Debug_ switch (and default it to _no_).  You should do the same in every script as _Debug_ is automatically used in pynzbget to switch on all of the debug logging in the background for you. You just need to focus on what problem you are solving with your script instead.
```
#!/usr/bin/env python
# -*- encoding: utf-8 -*-
###########################################################################
### NZBGET SCHEDULER SCRIPT

### OPTIONS
# Enable debugging mode (yes, no).
#
# Logging will be much more verbose, but if you are experiencing issues,
# developers and support staff will only be able to help you much easier
# if they have this extra bit of detail in your logging output
#Debug=no

### NZBGET SCHEDULER SCRIPT
###########################################################################
```

##### Declaration
```PYTHON
from nzbget import SchedulerScript

class MyScript(SchedulerScript):
    """Inheriting SchedulerScript grants you access to of the API defined
       throughout this wiki
    """

    def main(self, *args, **kwargs):
        """Write all your code here
        """

        # Want a specific variable from the NZBPO_.*, NZBSP_.* environment?
        taskid = self.get('TASKID') # fetches NZBSP_TASKID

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

from nzbget import SchedulerScript

class MyScript(SchedulerScript):
    """Inheriting SchedulerScript grants you access to of the API defined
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

You can configure the Scheduler Script to run indefinitely as well (well... at least for the entire duration of NZBGet's lifespan).  A function called [is_unique_instance()](API_is_unique_instance) makes this possible. Here is an example:
```PYTHON

from nzbget import SchedulerScript

class SleepScript(SchedulerScript):
    """ A Test Scheduler Script to demonstrate how the
        is_unique_instance() works.
    """
    def scheduler_main(self, *args, **kwargs):
        """Scheduler
        """
        # Ensure we're unique; if we aren't, we'll exit here and let the
        # first (original) process continue to do it's thing.
        is_unique_instance()

        # Our code will only reach here if we truly are the only process
        # of it's kind in memory. If a second instance gets spawned 
        # (presumably called from NZBGet's Scheduler when another defined
        # interval is reached), the newly spawned script will gracefully
        # exit on the is_unique_instance() call and this script will still
        # continue to run.
        while is_unique_instance(die_on_fail=False):
            # Create an Infinite Loop and process all you want.
            # is_unique_instance() will always return True unless someone
            # removes or tampers with your PID-File outside of your
            # program.  So it's a good idea to call it frequently.

            self.logger.info('Ping')
            # Sleep
            sleep(1.0)

```