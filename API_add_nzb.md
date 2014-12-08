## add_nzb()

#### Summary
Allows you to enque an NZB File into NZBGet.

#### Definition
```PYTHON
add_nzb(filename)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| filename | string | **Yes** | A path to a valid NZB File.

#### Returns
This function returns **None** if it could not connect to the API Server. It returns **False** if it could not add the file and **True** if the file was added successfully.