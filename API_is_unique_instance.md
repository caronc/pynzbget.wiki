## is_unique_instance()

#### Summary
Determines if the (NZBGet Script) process is unique or not. Hence, is it already running in memory somewhere else on the same system? This script effectively allows you to write 'forked' NZBGet Scripts without actually forking.  We don't ever want to fork because we want to shut down when NZBGet does.  We want to reload our configuration when NZBGet does too.

**is_unique_instance()** will make the instance of your script 'unique' so that it can run indefinitely without fear of NZBGet spawning a second instance of it.

**is_unique_instance()** will create a PID-File automatically (if one doesn't already exist) and if one does; it will use that to decide what actions it should take next. The _pynzbget framework_ looks after cleaning up the PID-File when everything is shut down.

The idea behind this function stems from [this](https://github.com/nzbget/nzbget/issues/304) enhancement to NZBGet.

#### Definition
```PYTHON
is_unique_instance(pidfile=None, die_on_fail=True)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| pidfile | string | No | Defaults to **None**<br />* The PID-File to manage in order to keep the instance unique.  If one isn't specified, then it is automatically determined.  In most cases, you will never need to ever populate this value.
| die_on_fail | boolean | No | Defaults to **True**<br />* When set to **True**, and the process is determined to be running elsewhere (as another PID), then the script will exit. If set to **False**, then it will cause the function to Return afterwards (see below for return values).

#### Returns
This function will only return _if_ the _die_on_fail_ parameter is set to **False**. The function will return **True** if the process is unique and **False** if it isn't (or could not be determined).

#### Example
The following shows how you can preform a simple retrieval of files from within a Scheduler script:
```PYTHON
class SleepScript(SchedulerScript):
    """ A Test Scheduler Script to demonstrate how the
        is_unique_instance() works.
    """
    def scheduler_main(self, *args, **kwargs):
        """Scheduler
        """
        # Ensure we're unique
        is_unique_instance()

        # Our code will only reach here if we truly are the only process
        # of it's kind in memory. If a second instance gets spawned 
        # (presumably called from NZBGet's Scheduler when another defined
        # interval is reached), the newly spawned script will gracefully
        # exit on the is_unique_instance() call and this script will still
        # continue to run.

        while True:
            # Create an Infinite Loop
            self.logger.info('Ping')
            # Sleep
            sleep(1.0)
```