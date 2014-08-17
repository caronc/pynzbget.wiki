## deobfuscate()

##### Summary
This function attempts to handle deobfuscated filesnames by using the NZB and DNZB environment variables set by NZBGet (or automatically parsed from NZB-Files).

##### Definition
```PYTHON
deobfuscate(filename)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| filename | string | **Yes** | A path to a filename that may or may not be obfuscated.

##### Returns
This function always returns a filename to work with; if it was unable to deobfuscate it, or if the file simply wasn't obfuscated in the first place, the original filename may be returned.

##### What Are Obfuscated Files?
These are files that when downloaded look like this:
```
# Obfuscated File
2ajak3fjd34/3afdjka/aalkjfkdk3.mkv
```

With respect to the above file, had we called deobfuscate() first, the environment variables may have told us that we can actually interpret that as:
```PYTHON
new_filename = self.deobfuscate('2ajak3fjd34/3afdjka/aalkjfkdk3.mkv')

# a fantastic short-film: http://www.sintel.org/
print new_filename # might print 'Sintel.2010.mkv'

# at which point you might consider:
from os import rename
rename('2ajak3fjd34/3afdjka/aalkjfkdk3.mkv', new_filename)
````



