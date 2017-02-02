## add_nzb()

#### Summary
Allows you to enque an NZB File into NZBGet.

#### Definition
```PYTHON
add_nzb(filename, content=None, category=None, priority=PRIORITY.NORMAL)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| filename | string | **Yes** | A path to a valid NZB File.
| content  | string | No | Defaults to **None** and obtains the content from the specified filename. If you specify the content, then it must conform to the valid XML Schema that makes up an NZB-Files.
| category | string | No | Defaults to **None** and lets NZBGet handle the category based on the NZB-File that was parsed or the content you passed in.  If you want to explicitly associate a specific category with the NZB-File being loaded though; here is where you do it from.
| priority | integer | No | Defaults to **PRIORITY.NORMAL** (50).  This is the (NZBGet) priority to queue the new NZB-File as.

#### Returns
This function returns **None** if it could not connect to the API Server. It returns **False** if it could not add the file and **True** if the file was added successfully.