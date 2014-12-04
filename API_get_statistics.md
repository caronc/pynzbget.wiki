## get_statistics()

#### Summary
Retrieves statistics about a download such as the transfer speed, file size, etc.
This function _only_ works when called from the Post-Processing part of the NZBGet script.

#### Definition
```PYTHON
get_statistics(nzbid=None)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| nzbid | int | No | Optionally override the default NZB ID assigned to the Post-Process running.  Leaving this value to None uses the current one. Unless you know what your doing, it's much better to not set this value and leave it set to _None_.

#### Returns
This function returns a dictionary if statistics were found.  Otherwise _None_ is returned.. The result structure looks as follows (if successful):
```PYTHON
{
    # File Download Size (in MB)
    "download_size_mb": 10.00,
    # File Download Total Time (in seconds)
    "download_time_sec": 40.0,
    # File Download Average Transfer Speed
    "download_avg": 2.0,
    # File Download Average Transfer Speed Unit
    "download_avg_unit": "GB/s",

    # Time Taken to check integrity of file (in seconds)
    "par_prepare_time_sec": 10.00,
    # Time Taken to repair file if it was damaged (in seconds)
    "par_repair_time_sec": 20.00,
    # Time Taken to unpack file from it's compressed archive(s)
    # (in seconds)
    "unpack_time_sec": 30.00,

    # General time spent post processing download (in seconds)
    "postprocess_time": 120.00,
    # General time spent verifying and repairing download (in seconds)
    "par_total_time_sec": 30.00,
    # Total estimated system time spent handling this download
    "total_time_sec": 160.00,
}
```

#### Example
The following shows how you can preform a simple retrieval of files from within a Post-Process script:
```PYTHON
statistics = self.get_statistics()

if statistics:
    # We successfully grabbed statistics; the below simply prints
    # the table
    print '\n'.join(['%s=%s' % (k, v) \
         for (k, v) in statistics.items()])
```